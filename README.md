# Automate QuickBooks customers & sales receipts generation from a Google Sheet

Automatically create QuickBooks Online customers and sales receipts from new rows in a Google Sheet. No manual entry, no duplicate customers.

**Import this workflow:** [n8n.io template](https://n8n.io/workflows/6770-automate-quickbooks-customers-and-sales-receipts-generation-from-a-google-sheet/) · [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Automate QuickBooks customers & sales receipts generation from a Google Sheet workflow in the n8n editor](workflow-canvas.png)

This n8n template from Intuz provides a complete and automated solution to streamline your sales and accounting process.

Simply add new transaction details to a designated Google Sheet, and this workflow takes over. Using specific status keywords in a column to trigger the process, it automatically creates new customer profiles and generates sales receipts in QuickBooks. This creates a complete, end-to-end system from a simple spreadsheet entry to a formal accounting record, eliminating manual data entry.

## How it works

This workflow streamlines the process of recording sales from a Google Sheet into QuickBooks Online, intelligently handling both new and existing customers.

### 1. Trigger on New Row

The workflow starts automatically whenever a new row is added to your specified Google Sheet.

### 2. Check for Existing Customer

It takes the customer’s name from the new row and searches your QuickBooks account to see if a customer with that `DisplayName` already exists.

### 3. Conditional Logic (IF Node)

Based on the search result, the workflow splits into two paths:

- **If Customer Exists (True Path):** The workflow proceeds directly to create a Sales Receipt, linking it to the existing customer’s ID found in the search.
- **If Customer Does Not Exist (False Path):** The workflow first creates a new customer in QuickBooks using the name and email from the sheet. It then uses the ID of this newly created customer to generate the corresponding Sales Receipt.

## How to Use: Quick Start Guide

### 1. Prepare Your Google Sheet

Make sure you have a Google Sheet with clear headers for your sales data. The template is configured for the following columns:

- `CustomerName`
- `Email`
- `Amount`
- `Quantity`

### 2. Import the Template

Click the **"Use Template"** button to import the workflow into your n8n instance.

### 3. Configure Google Sheet Node

- Enter the **Spreadsheet ID** from your Google Sheet’s URL.
- Enter the **Sheet Name** where your sales data is located, such as `Sheet1`.

### 4. Configure the QuickBooks Nodes

- Select your QuickBooks Online credential or create a new one for the following nodes:
  - **Search for Customer**
  - **Create Receipt for EXISTING Customer**
  - **Create New Customer**
  - **Create Receipt for NEW Customer**
- **Important:** In both **Create Receipt** nodes, you must provide a valid Product/Service ID from your QuickBooks account. Find this in the node parameters under **Line > Sales Item Line Detail > Item Ref > Value**.

### 5. Activate the Workflow

Save your changes and activate the workflow. Now, every new row you add to the Google Sheet will automatically create the necessary records in QuickBooks.

## Key Requirements to Use Template

- An active n8n instance.
- A Google account with a prepared Google Sheet.
- A QuickBooks Online account.
- A QuickBooks Developer account to obtain the API credentials needed to connect to n8n.
- At least one Product or Service item set up in your QuickBooks account to be referenced in the sales receipts.

## FAQ

**Is this template free to use?**
Yes. It's an open-source n8n workflow published by Intuz — copy the workflow JSON from this repo and import it into your own n8n instance at no cost.

**Do I need a paid n8n plan to run this?**
No. It runs on n8n's free self-hosted Community Edition or on n8n Cloud. You'll need your own credentials for the services this workflow connects to, not a specific n8n pricing tier.

**Does this work if the customer already exists in QuickBooks?**
Yes — the workflow checks QuickBooks for an existing customer by DisplayName first. If found, it creates the sales receipt against that existing customer's ID; if not, it creates the customer first, then the receipt.

## Related n8n templates from Intuz

- [Automate real-time QuickBooks invoice sync to Google Sheets](https://github.com/Intuz-production/QuickBooks-Invoice-Sync)
- [Sync new subscribers from Google Sheets to MailerLite without duplicates](https://github.com/Intuz-production/Sync-subscribers-to-MailerLite)
- [Automate GitHub Pull Requests and JIRA Updates from Git Commits](https://github.com/Intuz-production/Automate-GitHub-PRs-Jira-Updates-from-Git-Commits)

See all of Intuz's free n8n templates: https://www.intuz.com/n8n-workflow-automation-templates/

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
