# Automatically Post Products to Instagram with n8n

This project contains an n8n workflow that creates and publishes one Instagram product post each day. It gets product information from Google Sheets, writes a caption, creates an image, and publishes the post to Instagram.

You do not need to write code to use the workflow. You do need to create accounts and connect the services described below.

> **Important:** The workflow is not ready to run immediately after import. You must add your own account connections, IDs, and API keys first.

## What the workflow does

Every day at **10:00 AM India Standard Time (IST)**, the workflow:

1. Finds products whose `Status` is `Pending` in your Google Sheet.
2. Selects the first pending product in the sheet.
3. Uses Groq AI to write a caption and 10 hashtags.
4. Generates a square product image with Pollinations.
5. Uploads the image to Cloudinary so Instagram can access it.
6. Publishes the image and caption using the Instagram Graph API.
7. Changes that product's status to `Posted` in Google Sheets.

If there are no pending products, there is nothing for the workflow to post.

## Visual overview

The JSON file is imported into n8n. n8n then connects the spreadsheet, AI services, image hosting, and Instagram in this order:

```mermaid
flowchart LR
    A([Every day<br/>10:00 AM IST]) --> B[(Google Sheet<br/>Find a Pending product)]
    B --> C[Choose the first<br/>Pending product]
    C --> D[Groq AI<br/>Write caption and hashtags]
    D --> E[Pollinations<br/>Create product image]
    E --> F[Cloudinary<br/>Host the image]
    F --> G[Instagram<br/>Publish image and caption]
    G --> H[(Google Sheet<br/>Change status to Posted)]
```

In short: **Google Sheet product → AI caption and image → Instagram post → Google Sheet updated.**

## What you need before starting

- An n8n account, either hosted by n8n or running on your own computer/server.
- A Google account for Google Sheets.
- A Groq API key for writing captions.
- A Cloudinary account for hosting images.
- An Instagram **Business or Creator** account linked to a Facebook Page.
- A Meta developer app and an Instagram access token with permission to publish content.

Some services may have usage limits or change their free plans. Check each service's current terms before relying on free usage.

## Files in this project

- [`n8n_insta_dailly_post.json`](./n8n_insta_dailly_post.json) — the workflow file you import into n8n.
- [`readme.md`](./readme.md) — this guide.

## Step 1: Open n8n

Use an n8n instance you already have, or run n8n on your own computer with Docker:

```bash
docker run -d --name n8n -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e GENERIC_TIMEZONE=Asia/Kolkata \
  -e TZ=Asia/Kolkata \
  --restart unless-stopped \
  docker.n8n.io/n8nio/n8n
```

Then open [http://localhost:5678](http://localhost:5678) in your browser and follow n8n's instructions to create your account.

**If you run n8n on your computer:** your computer and n8n must be running at the scheduled time. For reliable daily posting, use an always-on server or a hosted n8n service.

## Step 2: Prepare your Google Sheet

Create a Google spreadsheet with a tab named **Sheet1**. Add these column names in the first row. The spelling and capitalization must match:

| ProductName | Category | Description | Price | Status |
|---|---|---|---:|---|
| AquaPure RO+UV 8L Wall Mount Purifier | Purifiers | 8L RO+UV purifier with 7-stage filtration | 14999 | Pending |

Add your own products below the headings. Set each product's status to `Pending` when you want it to be eligible for posting.

Tips:

- The workflow posts only **one** pending product per run. It uses the first matching row returned by Google Sheets.
- Use a unique `ProductName` for every row. The workflow uses this value to find the row to update after posting.
- Keep prices and product descriptions accurate; the caption is generated from this information.
- If your spreadsheet tab has a different name, update `Sheet1` in both Google Sheets nodes after importing the workflow.

To find your **Google Sheet ID**, open the spreadsheet and copy the long ID in its URL:

```text
https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/edit
```

## Step 3: Get the service details and keys

### Groq

Create an API key in the [Groq Console](https://console.groq.com/). You will add it to the caption-generation node in n8n.

### Cloudinary

From your [Cloudinary Console](https://cloudinary.com/), note your **Cloud name**. Create an **unsigned upload preset** named `products`, which is the preset name already used in the workflow.

### Instagram and Meta

You need:

- The Instagram account's **Instagram User ID** (not your username).
- A valid access token for that account.
- An Instagram Business or Creator account connected to a Facebook Page.
- A Meta app configured with the permissions needed to publish Instagram content, including `instagram_basic` and `instagram_content_publish`.

Meta's account setup, permissions, and token requirements can change. Follow the current [Instagram Graph API documentation](https://developers.facebook.com/docs/instagram-api/) to create and authorize your app and token.

## Step 4: Import the JSON workflow

1. In n8n, open **Workflows**.
2. Choose **Import from File** (it may be under the **⋯** menu).
3. Select `n8n_insta_dailly_post.json` from this project.
4. Open the imported workflow and save it.

Importing the file creates the workflow in n8n; it does not connect your accounts or fill in your service details.

## Step 5: Connect your accounts and replace placeholders

Open the relevant nodes and replace the example values with your own. The placeholders below are in the imported workflow:

| In the workflow | What to enter |
|---|---|
| `PASTE_GOOGLE_SHEET_ID` (in two Google Sheets nodes) | Your spreadsheet ID from Step 2 |
| Google Sheets credential (in both Google Sheets nodes) | Connect the Google account that can access your spreadsheet |
| Authorization header in **Groq - Caption + Hashtags** | Enter the word `Bearer`, followed by a space and your Groq API key. Replace the masked value already in the field. |
| `PASTE_CLOUD_NAME` (in **Cloudinary Upload**) | Your Cloudinary cloud name |
| `PASTE_IG_USER_ID` (in both Instagram nodes) | Your Instagram User ID |
| `PASTE_LONG_LIVED_TOKEN` (in both Instagram nodes) | Your Instagram access token |

For Google Sheets, select or create a Google Sheets credential in **both** Google Sheets nodes. The workflow needs access to read product rows and update a row after posting.

The Instagram User ID and access token each appear in two nodes: **IG - Create Container** and **IG - Publish**. Update both occurrences.

**Keep API keys and access tokens private.** Do not share a configured workflow export or commit real credentials to a public repository. Where possible, store secrets in n8n credentials rather than directly in node fields.

## Step 6: Test the workflow

Do not activate the daily schedule until you have checked your setup.

1. Confirm your Google Sheet has at least one row with `Status` set to `Pending`.
2. Confirm all placeholders are replaced and both Google Sheets nodes have credentials.
3. In n8n, select **Execute Workflow** to test a run.
4. Check the execution details in n8n for the first node that reports an error.
5. Confirm that the Instagram post was published and that the matching sheet row changed to `Posted`.

**A test run can publish a real post.** Use a test product and be ready to remove the test post from Instagram if needed.

Once the test succeeds, switch the workflow to **Active**. It will then run on its daily schedule at 10:00 AM IST.

## How to use it each day

You do not need to run the workflow manually every day after it is active. To queue another product, add a row to the sheet with the required columns and set `Status` to `Pending`. The next scheduled run will post the first pending product and mark it `Posted`.

To pause automatic posting, switch the workflow to **Inactive** in n8n.

## Troubleshooting

| Problem | What to check |
|---|---|
| Google Sheets reports an authorization or document error | Make sure both Google Sheets nodes have a connected credential, the sheet is shared with that Google account, and the sheet ID is correct. |
| No product is processed | Check that the tab is named `Sheet1`, the column is exactly `Status`, and at least one row contains `Pending`. |
| The workflow cannot update the product row | Make sure `ProductName` is spelled exactly as shown and is unique for each product. |
| Groq returns an authorization error | Check the Groq node's `Authorization` header. It must contain the word `Bearer`, one space, and then your valid API key. |
| Cloudinary rejects the upload | Check the cloud name and confirm there is an unsigned upload preset named `products`. |
| Instagram returns a permission or token error | Check the account type, Facebook Page connection, token validity, Instagram User ID, and Meta app permissions. |
| Instagram cannot fetch the image | Check that the Cloudinary `secure_url` is publicly accessible and that the image format meets Instagram's current requirements. |
| The workflow does not run at 10:00 AM | Make sure the workflow is **Active**, the n8n instance is running, and its timezone is set to `Asia/Kolkata`. |
| The image-generation service fails | Check the failed node's execution details and try again later; the external image service may be temporarily unavailable. |

## Workflow overview

The workflow is made of these connected n8n nodes:

1. **Daily 10AM Trigger** — starts the workflow every day.
2. **Get Pending Products** — reads pending rows from Google Sheets.
3. **Limit** — selects one product.
4. **Groq - Caption + Hashtags** — writes the Instagram text.
5. **Prepare Caption** — stores the caption and product name for later nodes.
6. **AI Image (Pollinations)** — creates the product image.
7. **Cloudinary Upload** — uploads the image and returns a public URL.
8. **IG - Create Container** — prepares the Instagram post.
9. **Wait 15s** — gives Instagram time to process the image.
10. **IG - Publish** — publishes the post.
11. **Mark Posted in Sheet** — changes the product's status to `Posted`.

## Important limitations

- The workflow posts one product per scheduled run.
- A computer running local n8n must be on and connected to the internet at the scheduled time.
- AI-generated images and captions may not perfectly match the real product. Review your product information and test the results before relying on automatic posting.
- External services can change availability, pricing, API rules, or usage limits.
