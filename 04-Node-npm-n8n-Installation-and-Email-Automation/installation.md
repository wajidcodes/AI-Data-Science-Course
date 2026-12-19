# Class 4 — Installation Commands (Windows PowerShell)

```powershell
# Install Node.js 24.x and npm
winget install --id OpenJS.NodeJS.24 --exact

# Close and reopen PowerShell after installation, then run:
node -v
npm -v

# npm installation supports Node.js 20.19–24.x and installs n8n 2.x.
# n8n 3.x uses Docker: https://docs.n8n.io/deploy/host-n8n/install-options/install-with-npm/
npm install -g n8n
n8n -v
n8n start
```
