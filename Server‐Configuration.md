# ⚙️ Server Configuration

The Fish\! Appraiser Engine is configured via a .env file located
at the project root. It supports both local
development and production environments with optional SSL/TLS
toggling.

-----

## 🧭 Default Configuration (Local Development)

By default, the engine is tuned for a zero-config local experience.
If no .env file is present, the server
defaults to the following:

PORT=8080
HOST=localhost
USE\_SSL=false

Access the engine locally at: http://localhost:8080

-----

## 🔧 Core Environment Variables

### Network & Hosting

  * PORT: Defines the listening port for the server.
  * HOST: The domain or IP address binding.

### Engine Configuration

  * DEFAULT\_LANG: The fallback language for the UI if no user
    preference is found in LocalStorage (e.g., en, jp).
  * CACHE\_MAX\_AGE: Controls the max-age header (in seconds) for
    static assets like images and JS.

### Security (SSL / HTTPS)

  * USE\_SSL: Set to true to boot the server using the native
    Node.js https module.

  * SSL\_KEY: The relative path to your private key (.pem).

  * SSL\_CERT: The relative path to your fullchain certificate
    (.pem).

-----

## 🚀 Production Configuration Example

For production deployments using a custom domain and SSL, your
.env should resemble the following:

PORT=443
HOST=[suspicious link removed]
CACHE\_MAX\_AGE=86400
USE\_SSL=true
SSL\_KEY=./certs/privkey.pem
SSL\_CERT=./certs/fullchain.pem

-----

## 🔀 Runtime Behavior

  * Dynamic Toggling: SSL is evaluated strictly at startup; no
    code changes are required to switch between HTTP and HTTPS.

  * Consistent Routing: Both / and /tools routes remain
    available regardless of environment.

  * Cache Control: Static assets respect the CACHE\_MAX\_AGE
    header, while HTML files use automated cache-busting version
    strings.

-----

## ⚠️ Deployment Notes

  * Privileged Ports: Binding to port 443 may require root or
    administrator privileges depending on your host OS.
  * Certificate Paths: Ensure certificate files are readable
    by the Node process before setting USE\_SSL=true.
  * SSL & Localhost: Avoid using SSL with localhost unless
    you have specifically configured locally-trusted development
    certificates.

-----

## 🧪 Dev vs Prod Snapshot

MODE: Local Dev
PORT: 8080
HOST: localhost
SSL: OFF

MODE: Production
PORT: 443
HOST: domain.com
SSL: ON