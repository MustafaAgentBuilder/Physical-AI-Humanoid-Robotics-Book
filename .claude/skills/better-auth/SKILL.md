---
name: better-auth
description: |
  Production-ready OAuth and authentication for FastAPI using Better Auth patterns.
  Implements secure JWT/session authentication, OAuth 2.0 flows (Google, GitHub, Discord),
  role-based access control (RBAC), password hashing with bcrypt, refresh tokens,
  and email verification. Use this skill when implementing user authentication,
  social login, protected API endpoints, or multi-tenant authorization systems.
  Optimized for hackathons with FREE tiers (Supabase Auth, Firebase Auth).
version: "1.0.0"
constitution_alignment: "v4.0.1"
---

# Skill: Better Auth - Production Authentication for FastAPI

**Purpose**: Implement secure, production-ready OAuth and authentication patterns for FastAPI backends using modern "Better Auth" architecture.

**Constitution Alignment**: v4.0.1 emphasizing:
- **Principle 3**: Security First (never hardcode secrets, use .env)
- **Principle 5**: Minimal Viable Change (smallest auth implementation)
- **Nine Pillars** (Section I): Cloud-Native (free tier OAuth providers)

**Status**: Reusable skill for all hackathon projects requiring authentication
**Application**: Any FastAPI backend with user authentication, OAuth, or RBAC

---

## Core Principles

### 1. Security-First Architecture
❌ **DON'T**: Store passwords in plain text, hardcode secrets, skip input validation, use weak JWT secrets
✅ **DO**: Use bcrypt for password hashing, environment variables for secrets, validate all inputs, generate strong random JWT secrets

**Why**: Security vulnerabilities in auth = catastrophic system failure. Better Auth patterns prevent 90% of auth vulnerabilities.

### 2. OAuth 2.0 Standard Compliance
❌ **DON'T**: Roll custom OAuth flows, skip PKCE for public clients, ignore refresh tokens
✅ **DO**: Use standard OAuth 2.0 flows, implement PKCE for SPAs, support refresh token rotation

**Why**: Standards-compliant auth works with all providers and reduces security risks.

### 3. Free Tier Optimization (Hackathon Ready)
❌ **DON'T**: Use paid auth services, implement complex self-hosted solutions
✅ **DO**: Use Supabase Auth (free tier), Firebase Auth (free tier), or simple JWT with FastAPI

**Why**: $0/month hosting is critical for hackathons. Free tiers are production-ready.

---

## Supported Auth Patterns

### Pattern 1: JWT Authentication (Simple, Self-Hosted)
**Best for**: Simple APIs, hackathons, internal tools
**FREE Tier**: ✅ 100% self-hosted
**Complexity**: Low

```python
# .env
JWT_SECRET=your-super-secret-key-min-32-chars
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
```

**Features**:
- Password hashing with bcrypt
- JWT access tokens (short-lived: 30 min)
- Refresh tokens (long-lived: 7 days)
- Token rotation on refresh
- Protected route decorators

### Pattern 2: OAuth 2.0 Social Login (Google, GitHub, Discord)
**Best for**: User-facing apps, social features, public APIs
**FREE Tier**: ✅ All providers have free tier
**Complexity**: Medium

**Supported Providers**:
- **Google OAuth**: 100% free, unlimited users
- **GitHub OAuth**: 100% free, developer-friendly
- **Discord OAuth**: 100% free, gaming/community apps

**Features**:
- Authorization Code flow with PKCE
- Automatic user creation on first login
- Profile data sync (name, email, avatar)
- State parameter for CSRF protection

### Pattern 3: Supabase Auth Integration (Managed Service)
**Best for**: Full-stack apps, rapid prototyping, production hackathons
**FREE Tier**: ✅ 50,000 monthly active users
**Complexity**: Low (managed)

**Features**:
- Email/password authentication
- Magic link (passwordless) login
- Social OAuth (all providers)
- Row-level security (RLS)
- Built-in email verification

### Pattern 4: Firebase Auth Integration (Google Managed)
**Best for**: Mobile apps, Firebase ecosystem, real-time apps
**FREE Tier**: ✅ Unlimited users, 10K verifications/month
**Complexity**: Low (managed)

**Features**:
- Email/password + phone auth
- Anonymous auth for guest users
- Social OAuth (all providers)
- Custom token minting
- Built-in security rules

---

## FastAPI Implementation Patterns

### 1. JWT Authentication Endpoints

**Core Routes**:
```python
POST /api/auth/register        # Create new user
POST /api/auth/login           # Login with email/password
POST /api/auth/refresh         # Refresh access token
POST /api/auth/logout          # Invalidate refresh token
GET  /api/auth/me              # Get current user (protected)
```

**Database Schema** (PostgreSQL with SQLAlchemy):
```python
class User(Base):
    __tablename__ = "users"

    id = Column(UUID, primary_key=True, default=uuid4)
    email = Column(String, unique=True, nullable=False, index=True)
    username = Column(String, unique=True, nullable=False, index=True)
    hashed_password = Column(String, nullable=False)
    is_active = Column(Boolean, default=True)
    is_verified = Column(Boolean, default=False)
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, onupdate=datetime.utcnow)

class RefreshToken(Base):
    __tablename__ = "refresh_tokens"

    id = Column(UUID, primary_key=True, default=uuid4)
    user_id = Column(UUID, ForeignKey("users.id"), nullable=False)
    token = Column(String, unique=True, nullable=False, index=True)
    expires_at = Column(DateTime, nullable=False)
    created_at = Column(DateTime, default=datetime.utcnow)
```

**Password Hashing**:
```python
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)
```

**JWT Token Creation**:
```python
from jose import jwt
from datetime import datetime, timedelta

def create_access_token(data: dict, expires_delta: timedelta = None):
    to_encode = data.copy()
    expire = datetime.utcnow() + (expires_delta or timedelta(minutes=30))
    to_encode.update({"exp": expire, "type": "access"})
    return jwt.encode(to_encode, settings.JWT_SECRET, algorithm=settings.JWT_ALGORITHM)

def create_refresh_token(user_id: str):
    expire = datetime.utcnow() + timedelta(days=7)
    to_encode = {"sub": user_id, "exp": expire, "type": "refresh"}
    return jwt.encode(to_encode, settings.JWT_SECRET, algorithm=settings.JWT_ALGORITHM)
```

**Protected Route Decorator**:
```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

security = HTTPBearer()

async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: Session = Depends(get_db)
) -> User:
    try:
        payload = jwt.decode(
            credentials.credentials,
            settings.JWT_SECRET,
            algorithms=[settings.JWT_ALGORITHM]
        )
        if payload.get("type") != "access":
            raise HTTPException(status_code=401, detail="Invalid token type")
        user_id = payload.get("sub")
        if not user_id:
            raise HTTPException(status_code=401, detail="Invalid token")
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")

    user = db.query(User).filter(User.id == user_id).first()
    if not user:
        raise HTTPException(status_code=401, detail="User not found")
    return user

# Usage in routes
@router.get("/me")
async def get_me(current_user: User = Depends(get_current_user)):
    return current_user
```

### 2. OAuth 2.0 Social Login (Google Example)

**Environment Variables**:
```bash
# .env
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-client-secret
GOOGLE_REDIRECT_URI=http://localhost:3000/auth/google/callback
```

**OAuth Flow Routes**:
```python
from authlib.integrations.starlette_client import OAuth

oauth = OAuth()
oauth.register(
    name='google',
    client_id=settings.GOOGLE_CLIENT_ID,
    client_secret=settings.GOOGLE_CLIENT_SECRET,
    server_metadata_url='https://accounts.google.com/.well-known/openid-configuration',
    client_kwargs={'scope': 'openid email profile'}
)

@router.get("/auth/google/login")
async def google_login(request: Request):
    redirect_uri = settings.GOOGLE_REDIRECT_URI
    return await oauth.google.authorize_redirect(request, redirect_uri)

@router.get("/auth/google/callback")
async def google_callback(request: Request, db: Session = Depends(get_db)):
    token = await oauth.google.authorize_access_token(request)
    user_info = token.get('userinfo')

    # Find or create user
    user = db.query(User).filter(User.email == user_info['email']).first()
    if not user:
        user = User(
            email=user_info['email'],
            username=user_info['email'].split('@')[0],
            hashed_password="",  # OAuth users don't have passwords
            is_verified=True  # Google verifies emails
        )
        db.add(user)
        db.commit()

    # Create tokens
    access_token = create_access_token({"sub": str(user.id)})
    refresh_token = create_refresh_token(str(user.id))

    return {
        "access_token": access_token,
        "refresh_token": refresh_token,
        "token_type": "bearer"
    }
```

### 3. Role-Based Access Control (RBAC)

**Database Schema**:
```python
class Role(Base):
    __tablename__ = "roles"
    id = Column(UUID, primary_key=True, default=uuid4)
    name = Column(String, unique=True, nullable=False)  # admin, user, moderator
    permissions = Column(ARRAY(String))  # ["read:posts", "write:posts"]

class UserRole(Base):
    __tablename__ = "user_roles"
    user_id = Column(UUID, ForeignKey("users.id"), primary_key=True)
    role_id = Column(UUID, ForeignKey("roles.id"), primary_key=True)
```

**Permission Checker**:
```python
from functools import wraps

def require_permission(permission: str):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, current_user: User = Depends(get_current_user), **kwargs):
            user_permissions = get_user_permissions(current_user)
            if permission not in user_permissions:
                raise HTTPException(status_code=403, detail="Insufficient permissions")
            return await func(*args, current_user=current_user, **kwargs)
        return wrapper
    return decorator

# Usage
@router.delete("/posts/{post_id}")
@require_permission("delete:posts")
async def delete_post(post_id: str, current_user: User = Depends(get_current_user)):
    # Only users with "delete:posts" permission can access
    pass
```

---

## Security Best Practices

### 1. Environment Variables (NEVER commit secrets)
```bash
# .env (add to .gitignore!)
JWT_SECRET=$(openssl rand -hex 32)  # Generate strong secret
DATABASE_URL=postgresql://user:pass@localhost/dbname
GOOGLE_CLIENT_SECRET=keep-this-secret
```

### 2. Password Requirements
```python
import re

def validate_password(password: str) -> bool:
    """
    Enforce strong passwords:
    - At least 8 characters
    - At least one uppercase letter
    - At least one lowercase letter
    - At least one number
    - At least one special character
    """
    if len(password) < 8:
        raise ValueError("Password must be at least 8 characters")
    if not re.search(r"[A-Z]", password):
        raise ValueError("Password must contain uppercase letter")
    if not re.search(r"[a-z]", password):
        raise ValueError("Password must contain lowercase letter")
    if not re.search(r"\d", password):
        raise ValueError("Password must contain number")
    if not re.search(r"[!@#$%^&*(),.?\":{}|<>]", password):
        raise ValueError("Password must contain special character")
    return True
```

### 3. Rate Limiting (Prevent Brute Force)
```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@router.post("/auth/login")
@limiter.limit("5/minute")  # Max 5 login attempts per minute
async def login(request: Request, credentials: LoginRequest):
    # Login logic
    pass
```

### 4. CORS Configuration
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # Specific origins only
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)
```

---

## Dependencies (UV Package Manager)

```toml
# pyproject.toml
[project]
dependencies = [
    "fastapi>=0.110.0",
    "uvicorn[standard]>=0.27.0",
    "python-jose[cryptography]>=3.3.0",  # JWT
    "passlib[bcrypt]>=1.7.4",            # Password hashing
    "python-multipart>=0.0.9",           # Form data
    "sqlalchemy>=2.0.0",                 # ORM
    "asyncpg>=0.29.0",                   # PostgreSQL async driver
    "authlib>=1.3.0",                    # OAuth clients
    "slowapi>=0.1.9",                    # Rate limiting
    "pydantic[email]>=2.6.0",            # Email validation
]
```

**Installation**:
```bash
uv pip install -r requirements.txt
```

---

## Free Tier Deployment Options

### Option 1: Self-Hosted JWT (100% FREE)
- **Backend**: Railway.app (Free tier: 500 hrs/month)
- **Database**: Supabase PostgreSQL (Free tier: 500MB)
- **Cost**: $0/month

### Option 2: Supabase Auth (Managed, FREE)
- **Auth**: Supabase Auth (Free tier: 50K MAU)
- **Database**: Supabase PostgreSQL (included)
- **Cost**: $0/month

### Option 3: Firebase Auth (Managed, FREE)
- **Auth**: Firebase Auth (Free tier: unlimited users)
- **Database**: Firestore (1GB storage)
- **Cost**: $0/month

---

## Testing Authentication

### Unit Tests (pytest)
```python
import pytest
from app.auth import hash_password, verify_password, create_access_token

def test_password_hashing():
    password = "SecurePass123!"
    hashed = hash_password(password)
    assert verify_password(password, hashed)
    assert not verify_password("WrongPass", hashed)

def test_access_token_creation():
    token = create_access_token({"sub": "user-123"})
    assert token is not None
    assert len(token) > 0

@pytest.mark.asyncio
async def test_protected_route(client):
    # Login first
    response = await client.post("/auth/login", json={
        "email": "test@example.com",
        "password": "TestPass123!"
    })
    token = response.json()["access_token"]

    # Access protected route
    response = await client.get(
        "/auth/me",
        headers={"Authorization": f"Bearer {token}"}
    )
    assert response.status_code == 200
```

---

## Common Patterns & Anti-Patterns

### ✅ DO: Token Refresh Flow
```python
@router.post("/auth/refresh")
async def refresh_access_token(refresh_token: str, db: Session = Depends(get_db)):
    # Verify refresh token
    payload = jwt.decode(refresh_token, settings.JWT_SECRET)
    if payload.get("type") != "refresh":
        raise HTTPException(status_code=401, detail="Invalid token type")

    # Check if refresh token is revoked
    token_record = db.query(RefreshToken).filter(
        RefreshToken.token == refresh_token
    ).first()
    if not token_record or token_record.expires_at < datetime.utcnow():
        raise HTTPException(status_code=401, detail="Token expired or revoked")

    # Create new access token
    access_token = create_access_token({"sub": payload["sub"]})
    return {"access_token": access_token, "token_type": "bearer"}
```

### ❌ DON'T: Store JWT in localStorage (XSS vulnerability)
```javascript
// ❌ BAD: Vulnerable to XSS attacks
localStorage.setItem('token', accessToken)

// ✅ GOOD: Use httpOnly cookies
// Set cookie from FastAPI response
response.set_cookie(
    key="access_token",
    value=access_token,
    httponly=True,  # Not accessible via JavaScript
    secure=True,    # HTTPS only
    samesite="lax"  # CSRF protection
)
```

### ✅ DO: Implement Logout (Token Revocation)
```python
@router.post("/auth/logout")
async def logout(
    refresh_token: str,
    current_user: User = Depends(get_current_user),
    db: Session = Depends(get_db)
):
    # Revoke refresh token
    token_record = db.query(RefreshToken).filter(
        RefreshToken.token == refresh_token,
        RefreshToken.user_id == current_user.id
    ).first()
    if token_record:
        db.delete(token_record)
        db.commit()
    return {"message": "Logged out successfully"}
```

---

## Quick Start Checklist

**For JWT Auth (Simple)**:
- [ ] Generate strong JWT_SECRET (min 32 chars)
- [ ] Set up User model with hashed_password
- [ ] Install passlib[bcrypt] and python-jose
- [ ] Implement register, login, refresh, logout endpoints
- [ ] Add get_current_user dependency for protected routes
- [ ] Set up CORS for frontend integration
- [ ] Add rate limiting to login endpoint
- [ ] Write tests for auth flows

**For OAuth (Social Login)**:
- [ ] Register app with OAuth provider (Google/GitHub/Discord)
- [ ] Get client_id and client_secret
- [ ] Set up redirect URI in provider dashboard
- [ ] Install authlib
- [ ] Implement /auth/{provider}/login and /auth/{provider}/callback
- [ ] Handle user creation on first OAuth login
- [ ] Sync profile data (name, email, avatar)
- [ ] Test OAuth flow end-to-end

**For Supabase Auth (Managed)**:
- [ ] Create Supabase project (free tier)
- [ ] Enable desired auth providers in dashboard
- [ ] Install supabase-py client
- [ ] Use Supabase client for auth operations
- [ ] Set up Row Level Security (RLS) policies
- [ ] Configure email templates for verification

---

## Error Handling

```python
class AuthError(Exception):
    """Base auth exception"""
    pass

class InvalidCredentialsError(AuthError):
    """Invalid email or password"""
    pass

class TokenExpiredError(AuthError):
    """Token has expired"""
    pass

class InsufficientPermissionsError(AuthError):
    """User lacks required permissions"""
    pass

# Global exception handler
@app.exception_handler(AuthError)
async def auth_error_handler(request: Request, exc: AuthError):
    return JSONResponse(
        status_code=401,
        content={"detail": str(exc)}
    )
```

---

## Summary

This skill provides production-ready authentication patterns for FastAPI:
- **JWT Auth**: Self-hosted, 100% free, full control
- **OAuth 2.0**: Social login (Google, GitHub, Discord)
- **Managed Auth**: Supabase/Firebase (free tiers, zero config)
- **RBAC**: Role-based permissions for multi-tenant apps
- **Security**: Password hashing, token rotation, rate limiting, CORS

**Use this skill when**: Building any FastAPI app with user authentication, protected routes, or social login.

**Success criteria**: Users can register, login, access protected routes, and you have zero security vulnerabilities from OWASP top 10.
