# Caddy OAuth2 Proxy Authentication Template with Group Checks

This repository provides a complete, working example for implementing OAuth2 authentication using [OAuth2 Proxy](https://oauth2-proxy.github.io/oauth2-proxy/) as middleware with Caddy reverse proxy. It includes group-based access control for role-based permissions.

Built after trial-and-error because good examples were scarce. Fork, adapt, and contribute!

## Quick Start

### 1. Clone and Configure

```bash
git clone https://github.com/yourusername/caddy-oauth2-proxy-auth-template.git
cd caddy-oauth2-proxy-auth-template

# Copy environment template
cp .env.example .env

# Generate a cookie secret
openssl rand -base64 32 | tr -- '+/' '-_'
# Add the output to COOKIE_SECRET in .env
```

### 2. Configure Your OIDC Provider

This template includes [Pocket ID](https://github.com/stonith404/pocket-id) as a self-hosted OIDC provider. You can also use Authentik, Keycloak, Auth0, or any OIDC-compliant provider.

**Using included Pocket ID:**
1. Start the stack: `docker compose up -d pocket-id`
2. Visit `https://auth.yourdomain.com` and complete initial setup
3. Create an OAuth2 client with:
   - **Redirect URI:** `https://oauth.yourdomain.com/oauth2/callback`
   - **Scopes:** `openid email profile groups`
4. Copy the Client ID and Secret to your `.env` file

**Using external OIDC provider:**
1. Update environment variables in `docker-compose.yml` to point to your provider
2. Remove the `pocket-id` service from `docker-compose.yml`
3. Remove the `auth.{$DOMAIN}` block from `Caddyfile`

### 3. Update Your Domain

Edit `.env` and set your domain:
```bash
DOMAIN=yourdomain.com
OIDC_CLIENT_ID=your-client-id-from-step-2
OIDC_CLIENT_SECRET=your-client-secret-from-step-2
COOKIE_SECRET=your-generated-secret
```

### 4. Start the Stack

```bash
docker compose up -d
```

### 5. Test Authentication

1. Visit `https://app.yourdomain.com`
2. You'll be redirected to sign in
3. After authentication, you'll see the whoami service (shows request headers including your groups)

## Features

- **Complete Docker Compose stack** - Caddy, OAuth2 Proxy, Pocket ID, and example app
- **Redirects unauthenticated users** to OAuth2 Proxy sign-in
- **Forward auth** to validate sessions and enrich with group headers
- **Case-insensitive regex group checks** for role-based access control
- **Custom error handling** and deny responses
- **Examples for protected sites**, including mixed public/protected paths

## File Structure

```
caddy-oauth2-proxy-auth-template/
├── README.md            # This file
├── Caddyfile            # Caddy configuration with auth snippets
├── docker-compose.yml   # Complete stack definition
├── oauth2-proxy.cfg     # OAuth2 Proxy configuration
├── .env.example         # Environment variables template
└── LICENSE
```

## Configuration Reference

### Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `DOMAIN` | Base domain for all services | `example.com` |
| `OIDC_CLIENT_ID` | OAuth2 client ID from your OIDC provider | `my-app-client` |
| `OIDC_CLIENT_SECRET` | OAuth2 client secret | `secret-from-provider` |
| `COOKIE_SECRET` | 32-byte base64 secret for cookies | `openssl rand -base64 32` |

### Services and URLs

With `DOMAIN=example.com`, the stack creates:

| URL | Service | Purpose |
|-----|---------|---------|
| `https://oauth.example.com` | OAuth2 Proxy | Authentication endpoint |
| `https://auth.example.com` | Pocket ID | OIDC provider (if using included) |
| `https://app.example.com` | Whoami | Example protected app (requires "users" group) |
| `https://admin.example.com` | Whoami | Example admin app (requires "admin" group) |
| `https://api.example.com` | Whoami | Example with public + protected paths |

## How It Works

### Auth Flow Overview

1. User requests a protected site (e.g., `https://app.example.com`)
2. Caddy checks for OAuth2 cookie - if missing, redirect to sign-in
3. Forward auth subrequest to OAuth2 Proxy for validation and group headers
4. Verify groups with regex - if matched, proxy to upstream; else, deny with 403
5. Handle errors gracefully (e.g., 401 redirects back to sign-in)

### Caddyfile Snippets Explained

```caddy
# 1. Error Handler - redirects 401s to sign-in, shows 503 for other errors
import auth_error_handler

# 2. Cookie Check - redirects if no _oauth2_proxy cookie present
import auth_cookie_check

# 3. Forward Auth - validates session, copies group headers from OAuth2 Proxy
import auth_forward

# 4. Group Check - creates @allowed matcher if user is in specified group
import auth_group_check users

# 5. Handle allowed users - proxy to upstream service
handle @allowed {
    reverse_proxy your-service:80
}

# 6. Deny Response - shows 403 with message if not in required group
import auth_deny_response users
```

### Adding a New Protected Service

1. Add the service to `docker-compose.yml`:
```yaml
services:
  my-service:
    image: my-image:latest
    networks:
      - auth_network
    expose:
      - "8080"
```

2. Add a site block to `Caddyfile`:
```caddy
my-service.{$DOMAIN} {
    import auth_error_handler
    import auth_cookie_check
    import auth_forward
    import auth_group_check my_group
    handle @allowed {
        reverse_proxy my-service:8080
    }
    import auth_deny_response my_group
    import simple_error_handler
}
```

3. Create the group in your OIDC provider and assign users to it.

## Diagrams

### High-Level Authentication Flow
```mermaid
flowchart TD
    A[User Requests Protected Site] --> B{Has Valid OAuth2 Cookie?}
    B -- No --> C[Redirect to OAuth2 Proxy Sign-In]
    C --> D[User Authenticates with OIDC Provider]
    D --> E[OAuth2 Proxy Sets Cookie & Groups Header]
    E --> F[Caddy Forwards Auth to OAuth2 Proxy]
    B -- Yes --> F
    F --> G{Valid Groups in Header?}
    G -- Yes --> H[Reverse Proxy to Protected Service]
    G -- No --> I[Deny Access 403]
    subgraph "Error Handling"
        J[Auth Errors e.g., 401] --> K[Redirect to Sign-In or 503]
    end
```

### Sequence Diagram for Forward Auth
```mermaid
sequenceDiagram
    participant User
    participant Caddy
    participant OAuth2Proxy as OAuth2 Proxy
    participant OIDC as OIDC Provider
    participant Service as Protected Service

    User->>Caddy: GET /protected
    Caddy->>Caddy: Check Cookie
    alt No Cookie
        Caddy->>User: Redirect to /oauth2/sign_in
        User->>OAuth2Proxy: Authenticate
        OAuth2Proxy->>OIDC: OIDC Flow
        OIDC-->>OAuth2Proxy: ID Token with Groups
        OAuth2Proxy-->>User: Set Cookie, Redirect Back
        User->>Caddy: Retry GET /protected (with Cookie)
    end
    Caddy->>OAuth2Proxy: forward_auth /oauth2/auth
    OAuth2Proxy-->>Caddy: 200 OK + X-Auth-Request-Groups Header
    Caddy->>Caddy: Regex Check Groups
    alt Allowed
        Caddy->>Service: Reverse Proxy Request
        Service-->>Caddy: Response
        Caddy-->>User: Forward Response
    else Denied
        Caddy-->>User: 403 Access Denied
    end
```

## Customization Tips

- **For self-signed upstream certs:** Add `transport http { tls_insecure_skip_verify }` in `reverse_proxy`
- **OAuth2 Proxy Config:** The included `oauth2-proxy.cfg` is pre-configured for Pocket ID. Adjust for other providers.
- **Testing:** Use `docker compose logs -f` to watch all services, or `docker compose logs caddy` for Caddy specifically.

## Common Pitfalls

| Problem | Solution |
|---------|----------|
| Redirect loops | Ensure cookie domain matches (`.yourdomain.com`) |
| Group headers missing | Check OIDC claims config and OAuth2 Proxy logs |
| Regex not matching | Test `(?i)\b{group}\b` pattern with your group names |
| 502 Bad Gateway | Ensure services are on the same Docker network |
| Cookies not set | Check `cookie_secure` matches your HTTPS setup |

## Validating Configuration

```bash
# Validate Caddyfile syntax
docker compose run --rm caddy caddy validate --config /etc/caddy/Caddyfile

# Check OAuth2 Proxy config
docker compose logs oauth2-proxy

# Test authentication flow
curl -I https://app.yourdomain.com
```

## Prerequisites

- Docker and Docker Compose
- A domain with DNS configured (or use `/etc/hosts` for local testing)
- Caddy v2.10+ (included in Docker image)
- OAuth2 Proxy v7.6+ (included in Docker image)

## License

MIT License - see [LICENSE](./LICENSE) for details.

## Contributing

Pull requests welcome! If this helped, star the repo or share your adaptations.
