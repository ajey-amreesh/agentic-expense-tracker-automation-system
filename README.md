
# Expense Tracker AI Agent

### AI-Powered Expense Management Automation | n8n · AI Agents · Slack · Telegram · Airtable · Google Drive

An AI-powered expense tracking system that transforms expense information shared through text, images, and audio into structured personal and business expense records.

The system integrates Slack and Telegram as user-facing platforms, uses AI Agents to interpret incoming expense information, and automatically organises the extracted data into separate Airtable records for personal and business expenses.

It combines multimodal input processing, AI-based data extraction, conditional routing, image handling, and automated record creation to simplify expense tracking through conversational interactions.

---

## 📚 Project Documentation

The complete project documentation covers the system architecture, multimodal input processing, AI Agent workflows, personal and business expense routing, Airtable integration, and application outputs.

**[View Complete Expense Tracker AI Agent Documentation (PDF)](./pdf_documentation/expense_tracker_ai_agent_project_documentation.pdf)**

The documentation includes the overall workflow architecture, Slack and Telegram execution evidence, image and audio processing examples, Google Drive image handling, and Airtable expense records.

---

## 🎯 Project Overview

The Expense Tracker AI Agent was developed to simplify the process of recording and organising expenses without requiring users to manually enter every transaction into a spreadsheet.

Users can submit expense information through Slack or Telegram using three input formats:

- Text descriptions of purchases or expenses.
- Images of receipts or bills.
- Audio messages describing an expense.

The system identifies the incoming input type and routes it through the appropriate processing workflow.

AI Agents extract the relevant expense information and prepare structured data for record creation.

A classification step determines whether the expense belongs to the personal or business category. The system then routes the processed information to the corresponding Airtable table.

When an image is submitted, the image file is retrieved and processed so that it can be associated with the relevant expense record.

Finally, the processed expense summary is returned to the originating platform.

---

## ✨ Key Capabilities

### 📝 Multimodal Expense Input

- **Text-Based Expense Entry:** Accepts natural-language descriptions of purchases and expenses.
- **Image-Based Expense Entry:** Processes receipt and bill images using AI image analysis.
- **Audio-Based Expense Entry:** Accepts audio messages and converts speech into text through an OpenAI transcription workflow.
- **Input Classification:** Identifies whether incoming data contains text, an image, or audio.
- **Cross-Platform Input:** Supports expense submissions through Slack and Telegram.

### 🧠 AI-Powered Expense Extraction

- Extracts relevant expense details from incoming messages.
- Interprets food, products, purchases, and other expense descriptions.
- Processes image inputs to identify expense information from receipts and bills.
- Uses audio transcription to prepare spoken expense details for AI processing.
- Generates structured output using an output parser.
- Prepares extracted information for automated record creation.

### 🗂️ Personal & Business Expense Management

- **Personal Expense Classification:** Routes personal expenses to the dedicated Personal Expenses Airtable table.
- **Business Expense Classification:** Routes business-related expenses to the dedicated Business Expenses Airtable table.
- **Conditional Data Routing:** Uses classification logic to select the appropriate record-creation path.
- **Structured Records:** Organises expense information into relevant Airtable fields.
- **Image Attachments:** Supports attaching the original bill or receipt image to the applicable expense record.

### 🖼️ Image Handling & Storage

- Retrieves image files from the originating platform.
- Downloads image binary data through HTTP Request processing.
- Adjusts image quality from high to medium for AI analysis.
- Processes the image through the AI Agent.
- Supports image uploads and attachment references for expense records.

### 🔄 Cross-Platform Response Delivery

- Supports Slack and Telegram as user-facing platforms.
- Uses shared expense-processing logic across input types.
- Routes the completed expense summary back to the originating platform.
- Maintains a consistent expense-reporting format across supported platforms.

---

## 🏗️ System Architecture

The system follows a modular workflow architecture that separates incoming data handling, input classification, AI processing, expense classification, record creation, and response delivery.

### 1. Platform Input & Initial Validation

The workflow begins when a user submits expense information through Slack or Telegram.

An initial validation step checks the incoming user information before allowing the request to continue.

The workflow then identifies the type of incoming content and routes it through the corresponding processing path.

| Input Type | Processing Route |
|---|---|
| Text | Directly routed to the text-processing AI Agent |
| Image | Retrieves the image file, downloads binary data, adjusts image quality, and sends it for AI analysis |
| Audio | Retrieves the audio file and sends it through OpenAI transcription before AI processing |

This classification allows the system to handle different input formats through dedicated processing paths.

### 2. Text Processing Workflow

Text messages are routed directly to the AI Agent.

The Agent interprets the user's expense description according to its configured instructions and prepares structured output through an output parser.

The processed information is then passed through a Merge node and subsequent field-mapping logic.

The workflow prepares the required expense information before passing it to the personal or business classification stage.

### 3. Image Processing Workflow

Image inputs follow a dedicated processing path.

The workflow:

1. Retrieves the incoming image file.
2. Downloads the image as binary data through an HTTP Request node.
3. Adjusts the image quality from high to medium.
4. Sends the processed image to the AI Agent.
5. Analyses the image according to the configured structured output requirements.
6. Extracts the relevant expense information.
7. Prepares the expense fields for Airtable record creation.
8. Handles the associated image attachment and storage process.

The image is associated with the corresponding expense record where applicable.

**Important implementation detail:** The image attachment path is specific to image-triggered entries. Text and audio submissions do not generate an image attachment.

### 4. Audio Processing Workflow

Audio messages are handled through a dedicated audio-processing path.

The workflow:

1. Retrieves the audio file from the originating platform.
2. Downloads its binary data through an HTTP Request node.
3. Passes the audio to the OpenAI transcription process.
4. Converts the spoken content into text.
5. Sends the transcribed information to the AI Agent.
6. Prepares the extracted expense information for structured record creation.

This allows users to record expenses through spoken descriptions rather than typing every transaction manually.

### 5. Personal & Business Classification

After the AI processing paths are combined, the workflow uses conditional logic to determine the expense category.

The system separates the information into two distinct record-creation paths.

| Classification | Destination |
|---|---|
| Personal | Personal Expenses Airtable table |
| Business | Business Expenses Airtable table |

This separation provides independent data organisation for personal and business transactions.

### 6. Airtable Record Creation

Once the appropriate classification path is selected, the workflow creates a structured Airtable record.

The expense information is mapped into the corresponding fields.

Relevant record information includes:

- Date
- Time
- Item or expense description
- Amount
- Category
- Subcategory
- Bill or receipt image, where applicable

The records are stored in their respective Personal or Business expense tables.

### 7. Platform-Based Response Delivery

After record creation, a final routing step identifies the originating platform.

| Originating Platform | Response Destination |
|---|---|
| Slack | Expense summary is delivered to Slack |
| Telegram | Expense summary is delivered to Telegram |

This allows both platforms to use the same expense-processing architecture while maintaining platform-specific response delivery.

---

## 🔁 End-to-End Processing Flow

The overall processing sequence is:

1. User submits an expense through Slack or Telegram.
2. Incoming user information is validated.
3. The input type is identified as text, image, or audio.
4. The corresponding processing workflow is executed.
5. The AI Agent extracts and structures expense information.
6. Processed data is merged and prepared.
7. Conditional logic identifies whether the expense is personal or business.
8. The appropriate Airtable record is created.
9. Image attachments are handled for image-based submissions.
10. The expense summary is returned to the originating platform.

---

## 📊 Expense Data Structure

The system maintains separate Airtable tables for personal and business expenses.

| Field | Description |
|---|---|
| Item | Product, service, or expense description |
| Date | Date associated with the transaction |
| Time | Recorded transaction time |
| Bill Image | Associated receipt or invoice image, where applicable |
| Subcategory | More specific expense classification |
| Rate / Amount | Recorded expense amount or applicable rate |
| Tax | Tax information where included in the record |
| Grand Total | Total transaction value |
| Name | Associated transaction or record name |

The personal and business tables provide separate views of the respective expense records.

---

## 🛠️ Technical Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| AI Agents | Expense interpretation and structured data extraction |
| Slack | Expense input and report delivery |
| Telegram Bot API | Expense input and report delivery |
| Airtable | Personal and business expense record storage |
| Google Drive | Image storage and file handling |
| OpenAI Transcription | Converts audio messages into text |
| HTTP Request | Retrieves image and audio binary data |
| Code Nodes | Data transformation and field preparation |
| Structured Output Parser | Organises AI-generated expense information |
| Merge Node | Combines processed data paths |
| Switch / IF Nodes | Input classification and conditional routing |

---

## 🖼️ Architecture & Implementation Evidence

The complete workflow architecture and execution evidence are included in the project documentation.

The PDF contains:

- Overall n8n workflow architecture.
- Slack text-trigger workflow and output.
- Telegram image-trigger workflow.
- Telegram audio-trigger workflow.
- Google Drive image handling.
- Airtable personal expense records.
- Airtable business expense records.
- Slack and Telegram expense summaries.
- Example expense entries and extracted information.

**[Explore the Complete Workflow & Execution Documentation](./pdf_documentation/expense_tracker_ai_agent_project_documentation.pdf)**

---

## 🎥 Demonstration Videos & Implementation Access

Detailed demonstration recordings have been retained to showcase the architecture, workflow implementation, and actual execution behaviour of this project.

The recordings explain how text, image, and audio inputs are processed, how the AI Agents extract expense information, how personal and business records are separated, and how the final results are delivered through Slack and Telegram.

### Why the Demonstration Videos Are Not Publicly Uploaded

The recorded demonstrations contain implementation-specific and environment-related information, including connected-account details, platform identifiers, and other configuration-related information.

To avoid exposing sensitive information or operational details, the demonstration recordings are being retained privately rather than uploaded to a public video platform.

The recordings are available for a controlled technical walkthrough when required for project evaluation or an authorised technical review.

### Complete n8n Workflow JSON Exports

The complete n8n workflow JSON exports have also been retained separately.

They are not uploaded to this public repository or hosted in a separate private GitHub repository. This is a deliberate decision to protect the complete workflow implementation and environment-specific configuration from unrestricted distribution.

The workflow exports can be made available for an authorised technical review after sensitive credentials, identifiers, and environment-specific values have been removed or safely substituted.

The public repository therefore focuses on the project architecture, documentation, screenshots, and implementation evidence without exposing the complete underlying workflow assets.

---

## 🏁 Project Outcome

The Expense Tracker AI Agent demonstrates how multimodal AI processing can be integrated with workflow automation to simplify expense management.

By supporting text, image, and audio inputs across Slack and Telegram, the system provides multiple ways for users to submit expense information.

AI-based extraction transforms incoming information into structured expense records, while conditional routing separates personal and business transactions into dedicated Airtable tables.

The result is a cross-platform expense-management automation system combining multimodal input handling, AI-powered data extraction, structured record management, image handling, and automated response delivery.

