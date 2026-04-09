# How I Got 0.9941 AUC on Melanoma Detection

> **TL;DR** — I fused RGB pixels, offline-computed CTE maps, and patient metadata through a dual-stream EfficientNet-B7 ensemble. Stratified testing by anatomy site was the key insight nobody talks about.

---

## The Problem With Standard Approaches

Most melanoma detection pipelines treat the task as a straightforward binary classification: pass a dermoscopy image through a pretrained CNN, fine-tune the final layer, achieve ~93–95% AUC, publish.

That is not good enough for clinical deployment.

The real challenge is **artifact contamination** — hair occlusion, specular reflections, gel bubbles, ruler markings. Standard augmentation does not remove these; it teaches the model to be robust to them, which is different from actually solving them.

---

## The Dual-Stream Architecture

The core insight behind Derma-Vision is that **pixels and structure are different signals** and should be processed separately before fusion.

**Stream 1: RGB Pathway**
- Input: Raw 512×512 dermoscopy image after Wiener filtering artifact removal
- Backbone: EfficientNet-B7 pretrained on ImageNet
- Output: 2560-dimensional feature vector

**Stream 2: CTE Pathway**
- Input: Offline-computed Color-Texture-Edge maps (3-channel composite)
- Same EfficientNet-B7 backbone (shared weights initially, then fine-tuned independently)
- Output: 2560-dimensional feature vector

**Fusion Layer**
- Concatenate both vectors → 5120-dim
- Custom MLP: 5120 → 1024 → 256 → 2 (with BatchNorm + Dropout 0.4)
- Tabular metadata (age, anatomical site, sex) injected at the 1024-dim layer

```python
class DualStreamNet(nn.Module):
    def __init__(self):
        super().__init__()
        self.rgb_backbone = EfficientNet.from_pretrained('efficientnet-b7')
        self.cte_backbone = EfficientNet.from_pretrained('efficientnet-b7')
        
        self.fusion_mlp = nn.Sequential(
            nn.Linear(5120 + 3, 1024),  # +3 for tabular metadata
            nn.BatchNorm1d(1024),
            nn.ReLU(),
            nn.Dropout(0.4),
            nn.Linear(1024, 256),
            nn.ReLU(),
            nn.Linear(256, 2)
        )
    
    def forward(self, rgb, cte, meta):
        f1 = self.rgb_backbone.extract_features(rgb)
        f2 = self.cte_backbone.extract_features(cte)
        f1 = self.rgb_backbone._avg_pooling(f1).flatten(1)
        f2 = self.cte_backbone._avg_pooling(f2).flatten(1)
        fused = torch.cat([f1, f2, meta], dim=1)
        return self.fusion_mlp(fused)
```

---

## CTE Map Computation

The CTE map encodes three diagnostic signals into a single 3-channel image:

- **C (Color)**: HSV saturation channel, normalized. Highlights atypical pigment patterns.
- **T (Texture)**: Local Binary Pattern descriptor mapped back to image space. Captures structural irregularity.
- **E (Edge)**: Canny edge map smoothed with Gaussian blur (σ=1.5). Preserves lesion boundary sharpness.

```python
def compute_cte(img_bgr):
    hsv = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2HSV)
    C = hsv[:,:,1] / 255.0  # Saturation channel
    
    gray = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2GRAY)
    lbp = local_binary_pattern(gray, P=8, R=1, method='uniform')
    T = (lbp / lbp.max())
    
    edges = cv2.Canny(gray, 50, 150)
    E = cv2.GaussianBlur(edges, (5,5), 1.5) / 255.0
    
    return np.stack([C, T, E], axis=-1)
```

Computing this offline for the entire ISIC dataset took ~4 hours on CPU. Worth every second.

---

## Anatomically Stratified Testing — The Key Insight

Standard train/val splits are **random**, which means your validation set has the same anatomical distribution as your training set. This masks a critical weakness: models trained this way perform poorly on underrepresented body sites.

I split the test set by **anatomical site** (back, upper extremity, lower extremity, head/neck, torso, palms/soles) and evaluated each subset independently.

| Site | AUC | F1 |
|------|-----|-----|
| Back | 0.9971 | 0.9812 |
| Upper Extremity | 0.9944 | 0.9703 |
| Lower Extremity | 0.9921 | 0.9621 |
| Head/Neck | 0.9908 | 0.9544 |
| Palms/Soles | 0.9887 | 0.9401 |
| **Overall** | **0.9941** | **0.9659** |

The palms/soles subset is the hardest — dermoscopy patterns differ significantly. Most published models collapse here. The tabular metadata injection (which includes anatomical site as a one-hot encoding) was specifically designed to handle this.

---

## Wiener Filtering for Artifact Removal

Before any of this, every image goes through a Wiener filter pass to reduce hair and ruler artifact noise:

```python
from scipy.signal import wiener

def preprocess_image(img):
    img_float = img.astype(np.float32) / 255.0
    filtered = np.stack([
        wiener(img_float[:,:,c], mysize=5) 
        for c in range(3)
    ], axis=-1)
    return np.clip(filtered, 0, 1)
```

This is the most underrated preprocessing step in the literature. A 5×5 Wiener kernel removes high-frequency artifact noise while preserving diagnostic edge information far better than Gaussian blur.

---

## What Did Not Work

- **Single-stream with attention maps**: Got to 0.982 AUC but failed badly on palms/soles
- **ViT-B/16 backbone**: Lower performance at equivalent compute, probably insufficient training data
- **Test-time augmentation only**: Added ~0.003 AUC but not a substitute for architectural improvements
- **Removing the tabular metadata**: AUC dropped to 0.9887 — the anatomical site feature alone is worth 0.005+ AUC

---

## Deployment

The model is deployed on Hugging Face Spaces with a Gradio interface. The full-stack clinical dashboard (Next.js + Flask API) is live at [diagnomass-derma-vision.vercel.app](https://diagnomass-derma-vision.vercel.app/).

Inference time: ~340ms per image on CPU (Hugging Face free tier). Acceptable for a clinical screening tool.

---

## What's Next

This model is the first module of the **Diagnomass ecosystem**. The next module is a multi-lesion tracking system that monitors lesion change over time — the temporal dimension is where early detection really lives.

If you want to discuss the architecture or the dataset preprocessing pipeline, reach out on [LinkedIn](https://www.linkedin.com/in/soumyaranjan--sahoo) or check the [GitHub repo](https://github.com/SOUMYA-soumya/Derma_Vision).
