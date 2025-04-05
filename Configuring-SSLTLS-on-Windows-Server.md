# Configuring SSL/TLS on Windows Server (IIS)

## 🧰 Prerequisites

- **Install IIS:**
  - Use **Add Roles** from Server Manager.
  - Select **Web Server (IIS)** role.

- **Access IIS Manager:**
  - Start Menu → Administrative Tools → **Internet Information Services (IIS) Manager**

---

## 🌐 Website Setup in IIS

### Use Default Website or Create New

- Use existing **Default Website** or create a new one.
- To browse the default site:
  - Right-click on "Default Web Site" → **Browse**
  - Opens with HTTP on **port 80**

### Configure Website Bindings

- Right-click site → **Edit Bindings**
- To change port:
  - Modify port 80 to another (e.g., **83**)
  - Restart the site for changes to take effect
- Custom ports (like 83) must be specified in the URL
- Standard SSL port is **443**

---

## 🌍 DNS Configuration

- Open **DNS Manager**
- Navigate to **Forward Lookup Zones**
- Create a new A record:
  - **Name:** `web`
  - **IP:** `192.168.127.145`
  - FQDN becomes: `web.training.int`

---

## 🔐 SSL/TLS Certificate Configuration

### Method 1: Using MMC

1. Run `mmc`
2. Add **Certificates Snap-in**:
   - Choose **Computer account**
3. Navigate to:
   - `Certificates (Local Computer)` → **Personal** → **Certificates**
   - Right-click → **All Tasks** → **Request New Certificate**
   - Follow the certificate request wizard

### Method 2: Using IIS Server Certificates

1. In IIS Manager → Select the server (not a site)
2. Open **Server Certificates**
3. Choose **Create Certificate Request**
   - **Common Name:** `web.training.int`
   - **Organization:** Training
   - **Organizational Unit:** IT
   - **City/Locality:** Chicago
   - **State/Province:** Illinois
   - **Bit Length:** 8192
   - Save as `.txt` (CSR) for public CA use

4. Alternatively, choose **Create Domain Certificate**
   - Same common name and org info
   - Use internal **Root Certificate Authority**
   - Name the cert (e.g., `web`)

---

## 📥 Installing the Certificate

- Return to MMC:
  - Confirm new certificate under:
    - `Certificates (Local Computer)` → **Personal** → **Certificates**
    - Should list `web.training.int`

---

## 🔗 Bind Certificate to HTTPS

1. In IIS Manager → Site → **Edit Bindings**
2. Add a new binding:
   - **Type:** HTTPS
   - **Port:** 443
   - **Hostname:** `web.training.int`
   - **SSL Certificate:** Select the created certificate
   - Enable **Server Name Indication (SNI)** if multiple certs/sites
3. Restart the site

---

## 🌐 Verify HTTPS Access

- Visit: `https://web.training.int`
- If browser says "Not Secure":
  - Likely due to self-signed or untrusted certificate
  - Continue anyway to test SSL response
- View certificate details:
  - Common name
  - Expiration
  - Certificate path

---

## 🧾 Troubleshooting Certificate Trust Issues

- **Problem:** Browser does not trust certificate
- **Solution:**
  - Export certificate from **Personal store**
  - Import into:
    - **Trusted Root Certification Authorities**
    - (Optional) **Enterprise Trust**
  - Restart browser and retry
- Verify:
  - Certificate chain is complete
  - Root CA is trusted
  - Cert is not expired or mismatched

---

## ⚙️ Advanced Configuration Options

- **SSL Settings** (in IIS site pane):
  - Require SSL
  - Optionally ignore client certs

- **Protocols:**
  - Use **Advanced Settings** to enable `https`

- **Authentication:**
  - Edit **Anonymous Authentication**
  - Set to use **Application Pool Identity**

- **Multiple Sites & Certs:**
  - IIS supports multiple SSL certificates
  - Use SNI for multiple SSL-bound sites
  - Certificates can be renewed and rebound easily

---

## ✅ Summary

- Configured SSL/TLS for a site on **Windows Server IIS**
- Covered:
  - IIS setup
  - DNS records
  - Certificate generation (MMC & IIS)
  - HTTPS bindings
  - Troubleshooting trust issues
- Ready to securely serve content over **HTTPS**

