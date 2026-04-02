# ⚙️ Server Configuration

The Fish\! Appraiser Engine is configured via a .env file located at
the project root. It supports both local
development and production environments with optional SSL/TLS
toggling.

-----

## 🧭 Default Configuration (Local Development)

By default, the engine is tuned for a zero-config local experience.
If no .env file is present, the server defaults
to the following:

  * PORT=8080
  * HOST=localhost
  * USE\_SSL=false

Access the engine locally at: http://localhost:8080

-----

## 🔧 Core Environment Variables

### Environment Mode

  * **ENV**: Set to 'development' to disable caching and enable
    hot-swapping for all files. Set to
    'production' to enable caching for static assets.

### Network & Hosting

  * **PORT**: Defines the listening port (e.g., 80, 443, 8080).

  * **HOST**: The domain or IP address binding.

### Engine Settings

  * **DEFAULT\_LANG**: The fallback language (en or jp) injected if
    no user preference is saved.
  * **CACHE\_MAX\_AGE**: Controls the max-age header (in seconds)
    for static assets in production mode.

### Security (SSL / HTTPS)

  * **USE\_SSL**: Set to 'true' to boot the server in HTTPS mode
    using the provided certificates.

  * **SSL\_KEY**: Relative path to your SSL private key (.pem).

  * **SSL\_CERT**: Relative path to your SSL fullchain certificate
    (.pem).

-----

## 🚀 Production Configuration Example

For production deployments using a custom domain and SSL, your
.env should resemble the following:

  * ENV=production
  * PORT=443
  * HOST=https://localhost.example
  * CACHE\_MAX\_AGE=86400
  * USE\_SSL=true
  * SSL\_KEY=./certs/privkey.pem
  * SSL\_CERT=./certs/fullchain.pem

-----

## 🔀 Runtime Behavior

  * **Dynamic SSL Toggling**: The server evaluates SSL settings
    strictly at startup; no code changes are needed to switch
    between HTTP and HTTPS.

  * **Cache Management**: In development mode, the server forces
    no-cache headers for every request. In
    production, dynamic files (CSS, JSON, Lang) automatically
    bypass the cache while static assets use standard headers.

  * **Routing Stability**: Core page routes (/ and /tools) and data
    paths remain identical across all environments.

-----

## ⚠️ Deployment Notes

  * **Privileged Ports**: Binding to port 80 or 443 may require
    sudo or administrator privileges.
  * **Certificate Paths**: Ensure your certificate files exist at
    the specified paths before enabling USE\_SSL.
  * **Cache-Busting**: The server automatically appends version
    strings to JavaScript includes in HTML files to manage browser
    updates.