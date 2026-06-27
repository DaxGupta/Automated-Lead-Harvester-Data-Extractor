# 🤖 Automated-Lead-Harvester-Data-Extractor ⚙️
Developed a web scraping bot that uses n8n and JavaScript for harvesting and deduplicating contacts on Google Maps. Integrated an LLM for automatically generating email outreach based on data collected, forming a complete data flow straight into Google Sheets.

## Overview
The **Automated Lead Harvester & Data Extractor** is an end-to-end workflow automation bot designed to streamline the process of finding leads, cleaning data, and preparing personalized outreach. Built using **n8n** and **JavaScript**, this system scrapes contact information from Google Maps, automatically deduplicates the entries, and leverages a Large Language Model (LLM) to draft tailored email outreach. The final processed data is pushed seamlessly into Google Sheets, creating a complete, hands-off data pipeline.

## Key Features ✨
- **Google Maps Scraping:** Automated harvesting of business contacts and local leads directly from Google Maps.
- **Intelligent Deduplication:** Custom JavaScript logic to ensure no duplicate contacts are saved or contacted twice.
- **AI-Powered Outreach:** LLM integration to instantly generate personalized, context-aware email drafts based on the scraped business data.
- **Google Sheets Integration:** A complete, automated data flow that logs all harvested leads and generated emails into a structured Google Sheet for easy review and campaign management.

## Architecture & Data Flow 🔄
1. **Trigger/Scraping:** The n8n workflow initiates a web scraping sequence targeting specific Google Maps search queries.
2. **Data Cleaning:** Extracted raw data is passed through a JavaScript node to filter out incomplete records and remove duplicates based on unique identifiers (e.g., website URL, phone number).
3. **LLM Processing:** The cleaned lead data (e.g., business name, industry, location) is sent to an LLM via API to generate a highly relevant, customized outreach email.
4. **Storage:** The final payload (Contact Name, Email/Phone, Business Name, Generated Email Draft) is appended as a new row in a designated Google Sheet.

## Tech Stack 🛠️
- **[n8n](https://n8n.io/):** Core workflow automation engine.
- **JavaScript:** Custom data manipulation and deduplication logic within n8n's Code nodes.
- **LLM API:** Natural language generation for email drafting (configurable for OpenAI, Anthropic, etc.).
- **Google Sheets API:** Cloud database storage and lead management.

## Setup & Installation 🚀

### Prerequisites
- An active instance of [n8n](https://docs.n8n.io/hosting/) (Cloud or Self-hosted).
- Google Cloud Console account with the **Google Sheets API** enabled and credentials generated.
- An API key for your preferred LLM provider.

### Installation Steps
1. **Clone the Repository:** Download the n8n workflow JSON file from this repository.
2. **Import into n8n:** Open your n8n dashboard, navigate to a new workflow, click on the options menu (top right), and select "Import from File" to upload the JSON workflow.
3. **Configure Credentials:**
   - Set up your **Google Sheets credentials** (OAuth2 or Service Account) within n8n.
   - Add your **LLM API Key** to the corresponding AI or HTTP Request node.
4. **Adjust Scraping Parameters:** Modify the initial scraping parameters to target your specific geographical area or business niche on Google Maps.
5. **Set Target Sheet:** Update the Google Sheets node with your specific Spreadsheet ID and target Sheet name.

## Usage 💡
Once configured, you can trigger the workflow manually or set it on a Schedule Trigger node (e.g., run every Monday at 8:00 AM). Monitor your Google Sheet to review the newly harvested leads. You can then review and approve the AI-generated email drafts before sending them out via your preferred email marketing tool or directly via n8n.

---
*Developed with n8n, JavaScript, and AI.*
