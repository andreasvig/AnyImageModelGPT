# AnyImageModelGPT

> 🎥 **Demo video**: [Watch on YouTube](https://youtu.be/7XMSMOLK3j0)

[![Watch the demo](https://img.youtube.com/vi/7XMSMOLK3j0/maxresdefault.jpg)](https://youtu.be/7XMSMOLK3j0)

This repository provides the necessary assets to set up a powerful Custom GPT that can communicate with any image generation model on Replicate via an n8n webhook. This allows you to generate and edit images directly within ChatGPT using advanced models.

## Repository Contents

*   **`N8N GPT TOOL.json`**: An n8n workflow JSON file that handles the logic between ChatGPT and Replicate.
*   **`OpenAPI Scheme.txt`**: The OpenAPI specification required to define the Action in your Custom GPT.
*   **`system prmpt for GPT.md`**: The system instructions (prompt) to guide the Custom GPT's behavior.

## Prerequisites

Before setting up the workflow, you will need:

1.  **A Replicate Account**: To access image generation models.
2.  **An n8n Instance**: To host the webhook workflow (n8n Cloud or self-hosted).

---

## Setup Guide

### Step 1: Replicate Setup

1.  Go to [Replicate.com](https://replicate.com/) and sign up for an account.
2.  Once logged in, navigate to your [API Tokens page](https://replicate.com/account/api-tokens).
3.  Create a new token or copy your existing default token. You will need this for the n8n credential.

### Step 2: n8n Workflow Setup

1.  **Import the Workflow**:
    *   Open your n8n dashboard.
    *   Create a new workflow.
    *   Click on the three dots in the top right corner -> **Import from File**.
    *   Select the `N8N GPT TOOL.json` file from this repository.

2.  **Configure Credentials**:
    *   The workflow uses a credential named **Replicate header token**.
    *   In n8n, go to **Credentials** -> **New Credential** -> Search for **Header Auth**.
    *   Name it `Replicate header token` (or update the node in the workflow to use your new credential).
    *   **Name**: `Authorization`
    *   **Value**: `Token <YOUR_REPLICATE_API_KEY>` (Replace `<YOUR_REPLICATE_API_KEY>` with the key you copied in Step 1).
    *   Save the credential.

3.  **Activate the Workflow**:
    *   Click the **Activate** toggle in the top right of the workflow editor to enable it.

4.  **Get the Webhook URL**:
    *   Click on the **Webhook** node in the workflow.
    *   In the sidebar, look for **Webhook URLs**.
    *   Select **Production URL**.
    *   Copy this URL. It will look something like `https://your-name.app.n8n.cloud/webhook/22cf1e86-3293-456c-b8b3-f1c88c3gb390`.

### Step 3: Custom GPT Configuration

1.  Go to [ChatGPT](https://chat.openai.com/) and create a new **GPT**.
2.  **Configure**:
    *   Name your GPT (e.g., "Any Image Generator").
    *   Description: "Generates images using Replicate models."

3.  **Instructions**:
    *   Copy the entire content of `system prmpt for GPT.md` and paste it into the **Instructions** field.

4.  **Create Action**:
    *   Scroll down to **Actions** and click **Create new action**.
    *   **Schema**: Copy the content of `OpenAPI Scheme.txt` and paste it into the **Schema** box.

5.  **Update Schema with Your Webhook**:
    *   You need to update the `servers` and `paths` sections of the schema with your specific n8n webhook details obtained in Step 2.
    *   **Server URL**: Replace `https://<INSERT N8N CLOUD NAME HERE>.app.n8n.cloud` with your base n8n URL.
    *   **Path**: Replace `/webhook/<INSERT ID HERE>` with the specific path of your webhook.

    *Example*:
    If your n8n URL is `https://andreas-demo.app.n8n.cloud/webhook/abc-123`, your schema should look like:
    ```yaml
    servers:
      - url: https://andreas-demo.app.n8n.cloud
    paths:
      /webhook/abc-123:
    ```

6.  **Authentication**:
    *   Since the webhook is handled by n8n, you generally don't need to add authentication *here* if your n8n webhook is public, but for security, you might want to add a header secret in n8n and match it here. For this basic setup, ensure your n8n webhook is set to listen for the request.

7.  **Save** your GPT.

## Usage

Once set up, you can talk to your GPT to generate images.

*   **Basic Generation**: "Generate an image of a futuristic city."
*   **Specific Model**: "Generate a portrait using google/nano-banana."
*   **Editing**: Upload an image and ask the GPT to modify it using a specific prompt.

The system prompt is designed to intelligently handle model selection, referencing previous images, and constructing detailed prompts for the backend.

