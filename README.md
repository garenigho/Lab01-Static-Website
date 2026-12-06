[![Watch the Architecture Walkthrough on Loom](https://img.shields.io/badge/Watch%20Walkthrough-Loom-2496ED?style=for-the-badge&logo=loom&logoColor=white)](https://www.loom.com/share/8f870b0ab3464db19c2be51089990fa4)
# Lab 01 — Hosting Your First Static Website in Azure
 
**Azure Blob Storage · Static Website Hosting · PaaS / Serverless · Azure Portal**
 
Deploys a public-facing website using Azure Blob Storage's static website feature. Instead of building and maintaining a web server for a simple site, you upload HTML to a storage container and Azure handles the infrastructure — your first hands-on look at **PaaS (Platform as a Service)** and **serverless hosting**.
 
| | |
|---|---|
| **Author** | Jhante Charles |
| **Difficulty** | Beginner |
| **Estimated time** | 30 minutes |
| **Region** | East US |
| **Cost** | Free-tier friendly — Standard LRS storage is the cheapest redundancy option |
| **Tooling** | Azure Portal, a text editor (Notepad, TextEdit, or VS Code) |
 
---
 
## Table of Contents
 
- [Objective](#objective)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Lab Variables](#lab-variables)
- [Step-by-Step Instructions](#step-by-step-instructions)
- [Validation](#validation)
- [Troubleshooting](#troubleshooting)
- [Clean Up Resources](#clean-up-resources)
- [Key Takeaways](#key-takeaways)
 
---
 
## Objective
 
Deploy your first public-facing Azure resource. A simple website doesn't need a VM, an OS to patch, or a web server to configure. Azure Blob Storage can serve static files (HTML, CSS, JavaScript, images) directly over HTTPS, so you focus on the content and Azure handles everything underneath.
 
**What you'll practice:**
 
- Creating a resource group and storage account in the Azure Portal
- Enabling static website hosting and understanding the `$web` container
- Uploading content and validating a live public endpoint
- Cleaning up resources by deleting the resource group
 
---
 
## Architecture
 
```mermaid
flowchart LR
    User["User<br/>(Internet)"]
    URL["Public Endpoint URL<br/>https://stlab01&lt;name&gt;.z13.web.core.windows.net"]
 
    subgraph Azure["Azure Subscription — rg-lab01-&lt;yourname&gt; (East US)"]
        subgraph SA["Storage Account<br/>stlab01&lt;yourname&gt;<br/>Standard · LRS"]
            WEB["$web container<br/>(created automatically when<br/>static website is enabled)"]
            IDX["index.html"]
            ERR["404.html<br/>(optional error page)"]
        end
    end
 
    User -- "HTTPS GET" --> URL
    URL --> SA
    SA --> WEB
    WEB --> IDX
    WEB -. "on missing page" .-> ERR
 
    style User fill:#e8eefc,stroke:#3a5fcd,color:#000
    style URL fill:#fff4e0,stroke:#e8590c,color:#000
    style WEB fill:#e8fcef,stroke:#2f9e44,color:#000
    style IDX fill:#e8fcef,stroke:#2f9e44,color:#000
    style ERR fill:#f1f3f5,stroke:#868e96,color:#000
```
 
**How it works:** when you enable static website hosting, Azure creates a special container named `$web` and exposes its contents at a public **primary endpoint** URL. A browser requests that URL, and Azure serves `index.html` from `$web`. There is no server to manage — this is the serverless model.
 
---
 
## Prerequisites
 
- [ ] Active Azure subscription (Free Tier is fine)
- [ ] Completed Week 1 video modules
- [ ] A basic text editor (Notepad, TextEdit, or VS Code)
 
---
 
## Lab Variables
 
Use these names to keep the lab consistent. Replace `[yourname]` with your own name.
 
| Item | Value |
|---|---|
| Resource group | `rg-lab01-[yourname]` |
| Location | East US |
| Storage account | `stlab01[yourname]` (e.g., `stlab01jhante`) |
 
> **Storage account naming rules:** globally unique across all of Azure, **lowercase letters and numbers only**, no special characters, 3–24 characters.
 
---
 
## Step-by-Step Instructions
 
### Phase 1 — Create the Resource Group
 
1. Sign in to the [Azure Portal](https://portal.azure.com).
2. Search for **Resource groups** in the top search bar.
3. Click **+ Create**.
4. On the **Basics** tab:
   - **Subscription:** select your subscription
   - **Resource group:** `rg-lab01-[yourname]`
   - **Region:** (US) East US
5. Click **Review + create**, then **Create**.
 
### Phase 2 — Create the Storage Account
 
1. Search for **Storage accounts** and click **+ Create**.
2. On the **Basics** tab:
   - **Resource group:** `rg-lab01-[yourname]`
   - **Storage account name:** `stlab01[yourname]`
   - **Region:** (US) East US
   - **Performance:** Standard
   - **Redundancy:** Locally-redundant storage (LRS) — the cheapest option for labs
3. Click **Review + create**, wait for validation to pass, then click **Create**.
4. When deployment finishes (about 30 seconds), click **Go to resource**.
 
### Phase 3 — Enable Static Website Hosting
 
1. In the storage account's left menu, under **Data management**, click **Static website**.
2. Set **Static website** from *Disabled* to **Enabled**.
3. **Index document name:** `index.html`
4. **Error document path:** `404.html` (optional, but good practice)
5. Click **Save**.
 
> **Critical:** after saving, a **Primary endpoint** URL appears (e.g., `https://stlab01jhante.z13.web.core.windows.net/`). **Copy it** — this is your website's address.
 
### Phase 4 — Create Your Website File
 
1. Open your text editor.
2. Paste the following HTML:
 
```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Cloud Site</title>
    <style>
        body { font-family: sans-serif; text-align: center; margin-top: 50px; background-color: #f0f0f0; }
        h1 { color: #0078d4; }
    </style>
</head>
<body>
    <h1>Hello from the Cloud!</h1>
    <p>This site is hosted on Azure Blob Storage.</p>
    <p>Deployed by: [Your Name]</p>
</body>
</html>
```
 
3. Save it to your desktop as **`index.html`** (exact name, all lowercase).
 
### Phase 5 — Upload Content
 
1. Return to the Azure Portal and open your storage account.
2. In the left menu, under **Data storage**, click **Containers**.
3. Open the **`$web`** container — Azure created it automatically in Phase 3.
4. Click **Upload**, browse to `index.html` on your desktop, and click **Upload**.
 
---
 
## Validation
 
1. Open a new browser tab.
2. Paste the **Primary endpoint** URL you copied in Phase 3.
3. Press Enter.
 
**Expected result:** a page reading **"Hello from the Cloud!"** with the message *"This site is hosted on Azure Blob Storage."*
 
You've deployed a serverless website.
 
<!-- Add your screenshots here, e.g.:
![Static website enabled](images/static-website-enabled.png)
![Live site](images/live-site.png)
-->
 
---
 
## Troubleshooting
 
| Issue | Cause | Fix |
|---|---|---|
| **404 — "The requested content does not exist"** | File name is wrong | Name it exactly `index.html`. Azure is case-sensitive — `Index.html` or `index.txt` will not work |
| **404 — same error** | File is in the wrong container | Upload to the **`$web`** container. Any other container won't be served |
| **"Storage account name is already taken"** | Names must be unique across all of Azure, not just your account | Add numbers to the end (e.g., `stlab01jhante99`) |
| **Custom error page doesn't appear** | You set `404.html` as the error document but never created it | Create a simple `404.html` and upload it to `$web` alongside `index.html` |
 
---
 
## Clean Up Resources
 
Always clean up to keep your cloud environment tidy and avoid unnecessary charges. Deleting the resource group removes everything inside it.
 
1. Go to **Resource groups**.
2. Click `rg-lab01-[yourname]`.
3. Click **Delete resource group**.
4. Type the resource group name to confirm.
5. Click **Delete**.
 
---
 
## Key Takeaways
 
| Concept | What it means |
|---|---|
| **PaaS / Serverless** | You manage content; Azure manages servers, patching, and scaling |
| **`$web` container** | The special container Azure creates to hold your static site's files |
| **Primary endpoint** | The public URL Azure generates once static website hosting is enabled |
| **LRS redundancy** | Locally-redundant storage — cheapest tier, appropriate for labs |
| **Resource group cleanup** | One delete removes every resource in the lab |
 
---
 
**Stack:** Azure Blob Storage · Static Website Hosting · Azure Portal · HTML
 
