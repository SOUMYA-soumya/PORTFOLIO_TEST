# JWT Auth in Flask for FinTech Apps — The Right Way

> **TL;DR** — Standard JWT tutorials show you how to authenticate. FinTech apps need you to authenticate, refresh, revoke, rate-limit, and audit — all without killing API performance. Here is the architecture we used at Odivissa.

---

## The Problem With Tutorial JWT

Every Flask JWT tutorial looks like this:

```python
from flask_jwt_extended import create_access_token

@app.route('/login', methods=['POST'])
def login():
    token = create_access_token(identity=user_id)
    return jsonify(access_token=token)
```

This is fine for a to-do app. For a FinTech logistics platform tracking payment flows, this is a security liability.

Here is what the tutorial skips:
- Token refresh without re-login
- Token revocation (logout on all devices)
- Rate limiting on sensitive endpoints
- Audit logging for compliance
- Handling concurrent requests with the same token

---

## The Architecture We Actually Used

### Token Pair Strategy

Every successful login issues two tokens:

```python
def create_token_pair(user_id: str) -> dict:
    access_token = create_access_token(
        identity=user_id,
        expires_delta=timedelta(minutes=15)  # Short-lived
    )
    refresh_token = create_refresh_token(
        identity=user_id,
        expires_delta=timedelta(days=30)    # Long-lived
    )
    return {
        "access_token": access_token,
        "refresh_token": refresh_token
    }
```

Access tokens expire in 15 minutes. This limits the damage if one is intercepted. The refresh token lives for 30 days and is used only to issue new access tokens — it never touches business endpoints.

### Token Revocation with Redis

The standard JWT is stateless — you cannot invalidate it before expiry. For a logout feature that actually works, you need a blocklist.

```python
import redis

redis_client = redis.Redis(host='localhost', port=6379, db=0)

def revoke_token(jti: str, expiry_seconds: int):
    redis_client.setex(f"revoked:{jti}", expiry_seconds, "true")

def is_revoked(jti: str) -> bool:
    return redis_client.exists(f"revoked:{jti}") > 0

@jwt.token_in_blocklist_loader
def check_if_token_revoked(jwt_header, jwt_payload):
    return is_revoked(jwt_payload["jti"])
```

The `jti` (JWT ID) is a unique identifier in every token. We store revoked JTIs in Redis with a TTL matching the token's remaining lifetime — so the Redis entry auto-expires when the token would have anyway.

### The 40% Performance Gain

When I joined Odivissa, every authenticated request was hitting PostgreSQL to validate user state. 

The fix was a two-layer cache:
1. **L1 (in-memory)**: 30-second TTL user state cache using Python's `functools.lru_cache`
2. **L2 (Redis)**: 5-minute TTL for user permissions

```python
from functools import lru_cache
import time

_user_cache = {}

def get_user_cached(user_id: str) -> dict:
    cached = _user_cache.get(user_id)
    if cached and time.time() - cached['ts'] < 30:
        return cached['data']
    
    user = db.query(User).filter_by(id=user_id).first()
    _user_cache[user_id] = {'data': user.to_dict(), 'ts': time.time()}
    return _user_cache[user_id]['data']
```

This dropped average authenticated request time from ~240ms to ~140ms — a 42% reduction without touching the database schema.

---

## Rate Limiting Sensitive Endpoints

Payment and authentication endpoints need rate limiting at the application layer, not just at the reverse proxy.

```python
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

limiter = Limiter(
    get_remote_address,
    app=app,
    default_limits=["1000 per hour"]
)

@app.route('/api/payment/initiate', methods=['POST'])
@jwt_required()
@limiter.limit("10 per minute")  # Per-IP per endpoint
def initiate_payment():
    ...
```

For authenticated endpoints, rate limit by user ID, not just IP:

```python
def get_user_id_or_ip():
    try:
        return get_jwt_identity()
    except:
        return get_remote_address()

limiter = Limiter(get_user_id_or_ip, app=app)
```

---

## Audit Logging

Every sensitive action needs an immutable log entry. We used a simple append-only pattern:

```python
def audit_log(user_id: str, action: str, resource: str, metadata: dict = None):
    entry = AuditLog(
        user_id=user_id,
        action=action,
        resource=resource,
        ip_address=request.remote_addr,
        user_agent=request.user_agent.string,
        metadata=metadata or {},
        timestamp=datetime.utcnow()
    )
    db.add(entry)
    db.commit()  # Immediate commit — never batch audit logs
```

Never batch audit log commits. If the main transaction fails and rolls back, you still want the audit record of the attempt.

---

## The Complete Endpoint Pattern

Putting it all together, a secure authenticated payment endpoint looks like this:

```python
@app.route('/api/payment/initiate', methods=['POST'])
@jwt_required()
@limiter.limit("10 per minute")
def initiate_payment():
    user_id = get_jwt_identity()
    user = get_user_cached(user_id)
    
    if not user.get('is_verified'):
        audit_log(user_id, 'PAYMENT_BLOCKED', 'payment', {'reason': 'unverified'})
        return jsonify(error='Account not verified'), 403
    
    data = request.get_json()
    # ... validate and process payment ...
    
    audit_log(user_id, 'PAYMENT_INITIATED', f"payment:{payment_id}", 
              {'amount': data['amount'], 'recipient': data['recipient_id']})
    
    return jsonify(payment_id=payment_id, status='pending'), 202
```

---

## What We Did Not Do (And Regret)

- **No request signing**: API consumers should sign requests with HMAC. Without this, tokens can be replayed if intercepted.
- **No anomaly detection**: A user initiating 50 payments in 10 seconds should trigger a review, not just hit a rate limit.
- **No token binding**: Binding tokens to device fingerprints would prevent token theft scenarios.

These are the next iterations. FinTech security is never "done."

---

*Questions about the implementation? Reach out on [LinkedIn](https://www.linkedin.com/in/soumyaranjan--sahoo) — happy to discuss the specifics.*
