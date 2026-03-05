---
name: openclaw-railway-deployer
description: 'Deploy OpenClaw on Railway, including setup, configuration, and troubleshooting common issues like 401 API key errors and permission problems.'
---

# OpenClaw Railway Deployer

This skill provides a complete workflow for deploying OpenClaw to **Railway**, a cloud platform known for its ease of use. It is based on a real-world deployment process and includes solutions to common pitfalls.

## When to Use

- For quick, hassle-free initial deployments of OpenClaw for testing or development.
- When you prefer a UI-driven deployment process over manual server configuration.

**Warning**: Railway's free/hobby tiers have memory limitations (often 1GB RAM or less). For production or heavy use, consider a more robust platform as recommended in the `openclaw-deployer` skill. This skill is optimized for the **getting-started** experience.

## Deployment Workflow

### 1. Initial Deployment on Railway

1.  **Create a Railway Project**: Log in to your Railway account and start a new project.
2.  **Deploy from GitHub**: Choose to deploy from a GitHub repository and enter the official OpenClaw repository URL: `https://github.com/openclaw/openclaw`.
3.  **Add a Persistent Volume**: After the service is created, go to the service **Settings** tab. Under the "Volumes" section, add a new volume with the following mount path: `/home/openclaw/.openclaw`. This is **critical** for ensuring your skills, agents, and memory persist across restarts.
4.  **Wait for Deployment**: Railway will automatically build and deploy the OpenClaw container. You can monitor the progress in the "Deployments" tab.

### 2. Post-Deployment Configuration

Once deployed, you will get a public URL (e.g., `https://openclaw-prod.up.railway.app`). Open it.

**CRITICAL: Configure Your LLM API Key**

Your new OpenClaw instance will not work until you provide an API key for a Large Language Model (LLM).

1.  On the OpenClaw dashboard, navigate to the **Settings** page (usually a gear icon in the bottom-left).
2.  Find the **Models** or **Model Providers** section.
3.  Enter your API key from a provider like OpenAI, Anthropic, Google Gemini, etc.
4.  Save the settings. The `401 API密钥格式不正确` error should now be resolved.

## Troubleshooting

**Symptom: `401 API密钥格式不正确` (401 API Key Incorrect Format)**

-   **Cause**: You have not configured an LLM API key after the initial deployment.
-   **Fix**: Follow the steps in the "Post-Deployment Configuration" section above to add your API key.

**Symptom: Cannot install global tools (like `clawhub`) via `npm install -g` in the web chat**

-   **Cause**: The web chat runtime in the Railway deployment has restricted permissions and cannot execute `sudo` or global installation commands.
-   **Fix**: If a tool needs to be installed, you must open a **remote terminal** into the Railway container. You can do this from the Railway dashboard or by using the `railway connect` command if you have the Railway CLI installed locally. Once in the terminal, you can run commands with the necessary permissions.

**Symptom: Data (skills, memory) is lost after a restart**

-   **Cause**: You did not configure the persistent volume correctly.
-   **Fix**: Go to your service's **Settings** in Railway and ensure you have a volume mounted at `/home/openclaw/.openclaw`.

## Recommended Best Practices

- **Set Up Backups**: Even with a persistent volume, it's wise to back up your workspace. Use a skill or a cron job inside OpenClaw to periodically `zip` the `/home/openclaw/.openclaw` directory and upload it to external storage (like Google Drive or an S3 bucket).
