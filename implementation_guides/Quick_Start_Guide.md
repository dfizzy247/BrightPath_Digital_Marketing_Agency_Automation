# BrightPath n8n Automation - Quick Start Guide

## 🚀 Get Started in 30 Minutes

This quick start guide will help you set up your first workflow and see immediate results.

---

## Prerequisites

- [ ] n8n instance running (cloud or self-hosted)
- [ ] Admin access to Asana
- [ ] Google account with Drive access
- [ ] Slack workspace admin access

**Estimated Time:** 30 minutes

---

## Step 1: Import Your First Workflow (5 minutes)

We'll start with **Workflow 1: Project Management** as it provides immediate value.

1. **Download the workflow:**
   - Navigate to `n8n_workflows/Workflow_1_Project_Management.json`

2. **Import into n8n:**
   - Open n8n interface
   - Click **"Workflows"** → **"Import from File"**
   - Select the JSON file
   - Click **"Import"**

3. **Verify import:**
   - You should see all nodes connected
   - Some nodes will show credential warnings (expected)

---

## Step 2: Set Up Essential Credentials (15 minutes)

### Asana API Token

1. Go to https://app.asana.com/0/my-apps
2. Click **"Create new token"**
3. Name it: `n8n Integration`
4. Copy the token
5. In n8n:
   - Go to **Credentials** → **New**
   - Select **"Asana API"**
   - Name: `Asana API`
   - Paste token
   - Click **"Save"**

### Google Drive OAuth2

1. Go to https://console.cloud.google.com
2. Create new project: `n8n-automation`
3. Enable **Google Drive API**
4. Create OAuth credentials:
   - **Application type:** Web application
   - **Authorized redirect URIs:** `https://your-n8n-url.com/rest/oauth2-credential/callback`
5. Copy Client ID and Client Secret
6. In n8n:
   - **Credentials** → **New** → **Google Drive OAuth2 API**
   - Name: `Google Drive`
   - Paste Client ID and Secret
   - Click **"Connect my account"**
   - Authorize access

### Slack Bot Token

1. Go to https://api.slack.com/apps
2. Click **"Create New App"** → **"From scratch"**
3. App Name: `BrightPath Bot`
4. Select your workspace
5. Go to **OAuth & Permissions**
6. Add scopes: `chat:write`, `chat:write.public`, `users:read`
7. Click **"Install to Workspace"**
8. Copy **Bot User OAuth Token**
9. In n8n:
   - **Credentials** → **New** → **Slack API**
   - Name: `Slack`
   - Paste token
   - Click **"Save"**

---

## Step 3: Configure Environment Variables (5 minutes)

Add these to your n8n environment:

```bash
ASANA_WORKSPACE_ID=your_workspace_gid
GDRIVE_PROJECTS_FOLDER_ID=your_folder_id
```

**To get Asana Workspace ID:**
1. Open any Asana project
2. Look at URL: `https://app.asana.com/0/WORKSPACE_ID/PROJECT_ID`
3. Copy the WORKSPACE_ID

**To get Google Drive Folder ID:**
1. Create folder in Drive: "Client Projects"
2. Open folder
3. Look at URL: `https://drive.google.com/drive/folders/FOLDER_ID`
4. Copy the FOLDER_ID

**Restart n8n** after adding variables.

---

## Step 4: Assign Credentials to Nodes (3 minutes)

Open the imported workflow and click on each node that needs credentials:

1. **Get Task Details** → Select `Asana API`
2. **Create Google Drive Folder** → Select `Google Drive`
3. **Set Folder Permissions** → Select `Google Drive`
4. **Send Welcome Email** → Select `Gmail` (if configured)
5. **Post to Slack** → Select `Slack`
6. **Get Active Tasks** → Select `Asana API`
7. **Get Active Projects** → Select `Asana API`

Click **"Save"** after assigning all credentials.

---

## Step 5: Test the Workflow (2 minutes)

### Quick Test: New Project Creation

1. In Asana, create a new task
2. Add custom fields:
   - **Client Name:** Test Client
   - **Client Email:** your-email@example.com
   - **Project Type:** Website
   - **Budget:** $5,000
3. Assign to yourself
4. Set a due date

### Check Results

Within seconds, you should see:
- ✅ Execution appears in n8n (green checkmarks)
- ✅ Google Drive folder created
- ✅ Slack notification posted
- ✅ Email sent (if Gmail configured)

**View Execution:**
- In n8n, click **"Executions"** tab
- Find the latest execution
- Click to see detailed flow

---

## Step 6: Activate the Workflow (1 minute)

1. Click the **"Inactive"** toggle at top of workflow
2. Confirm activation
3. Workflow is now live! 🎉

The workflow will now automatically:
- Respond to Asana task events in real-time
- Check deadlines daily at 8:00 AM
- Send weekly client updates on Fridays at 4:00 PM

---

## What You've Accomplished

✅ **Automated client onboarding** - New projects trigger welcome emails and folder creation  
✅ **Real-time notifications** - Team gets Slack alerts for task updates  
✅ **Deadline monitoring** - Daily checks prevent missed deadlines  
✅ **Weekly reporting** - Clients receive consistent updates  

**Time saved:** ~15 hours/week on manual administrative tasks

---

## Next Steps

### Immediate (Today)
1. Create Asana custom fields if not already present
2. Test with a real project
3. Train team on how workflow operates

### This Week
1. Import Workflow 6 (Reporting) for metrics tracking
2. Set up monitoring dashboard
3. Review execution logs daily

### Next Week
1. Import remaining workflows (2, 3, 4, 5)
2. Configure additional integrations
3. Customize email templates and messages

---

## Common Issues

### "Webhook not found" error
**Solution:** The webhook node needs to be executed once to generate the URL. Click "Execute Node" on the webhook.

### "Credential not found" error
**Solution:** Make sure you've assigned credentials to ALL nodes that need them.

### "Environment variable not found" error
**Solution:** Restart n8n after adding environment variables.

### Google Drive folder not created
**Solution:** Verify the parent folder ID is correct and you have write permissions.

---

## Getting Help

- **n8n Community:** https://community.n8n.io
- **Documentation:** https://docs.n8n.io
- **Workflow Issues:** Check execution logs in n8n
- **API Issues:** Verify credentials and API quotas

---

## Pro Tips

💡 **Use test data first** - Always test with non-production data before going live

💡 **Monitor executions** - Check the executions tab daily for the first week

💡 **Start small** - Get one workflow perfect before adding more

💡 **Document customizations** - Keep notes on any changes you make

💡 **Set up error alerts** - Configure Slack notifications for failed executions

---

**Congratulations!** You've successfully deployed your first n8n automation workflow. 

Ready for more? Check out the **Master Implementation Guide** for deploying all six workflows.

---

**Quick Start Guide Version:** 1.0  
**Last Updated:** January 2026
