# Email Agent Advanced — AI Email Workflow Automation for Windows

Build repeatable email conversations with numbered stages, reusable text templates and stage-specific attachments. **Email Agent Advanced** combines AI-assisted replies with a structured workflow for incoming customer correspondence.

- **Official website:** https://message-assistent.pro/
- **Product page:** https://message-assistent.pro/products/emailagent-advanced.html
- **Video tutorials:** https://www.youtube.com/@message-assistent

> This repository documents a ready-made commercial Windows application. It does not contain the application's source code or installer.

## Overview

Email Agent Advanced connects to your existing mailbox over IMAP and SMTP. You define the assistant's role and rules, then create a sequence of numbered conversation stages. A stage can use a reusable `.txt` template and optionally attach a file.

The application runs locally on your Windows computer and can hand a conversation to a human when a decision or personal response is needed.

## Key capabilities

- IMAP inbox connection and SMTP sending.
- AI replies through an OpenAI-compatible API configured by you.
- Numbered, multi-stage conversation workflows.
- Reusable `.txt` templates for individual stages.
- Attach files at a selected stage.
- Extract text from supported incoming document attachments.
- Conversation context and local history.
- Manual takeover and human handoff.
- Configurable working hours, sending limits and proxy settings.
- Built-in mailbox presets for Gmail, Yandex, Mail.ru, Outlook, iCloud, Yahoo and Zoho, plus manual configuration for other providers.

## Example workflow

A typical process might look like this:

1. Qualify the incoming request.
2. Ask for missing project details.
3. Send relevant information and an attachment.
4. Confirm the next step.
5. Hand the conversation to a person if judgement is required.

A stage can reference a text template, for example `1. 1.txt`. A stage can also reference an attachment, for example `3. 3.txt+3.pdf`. The actual files must exist in the templates folder selected in the application.

## Supported document extraction

The product documentation lists text and office formats including TXT, MD, CSV, JSON, XML, HTML, RTF, DOCX, XLSX, PPTX, ODT and ODS. PDF extraction requires the optional `pypdf` package. Images, video, audio, archives and legacy binary Office formats are not treated as readable documents.

## Typical use cases

- Customer enquiry qualification.
- Consulting and project intake.
- Appointment preparation.
- Reusable product or service information.
- Repeatable first-line customer support.
- Sales conversations that follow a defined sequence.
- Sending documents at the appropriate stage.

## Setup requirements

- Windows 10 or Windows 11.
- An existing mailbox with IMAP and SMTP access.
- An API key and model endpoint from an OpenAI-compatible AI provider.
- A compatible proxy configured in the application.
- A templates folder containing every referenced text template and attachment.
- Internet access.

The PC must remain on, connected and running the application for automatic replies. AI API usage is billed separately by the provider you select.

## Data, privacy and human oversight

Conversation data is stored locally on your PC. Message text and supported document content used for AI processing are sent to the AI provider configured in the application, not to Message-Assistent mail servers. Keep local databases, templates and attachments protected.

Review templates and attachments before enabling a workflow. Automated email is sent from your mailbox; use appropriate limits and hand off sensitive, disputed or consequential requests to a person.

## Video tutorials

Watch setup and connection walkthroughs on the [official Message-Assistent YouTube channel](https://www.youtube.com/@message-assistent). Look for the Email Agent Advanced video where available.

## Pricing and ordering

The listed price is **USD 200, one-time**. AI-provider token charges are separate. Orders are placed through the Telegram bot linked from the official website.

Product details: https://message-assistent.pro/products/emailagent-advanced.html

## Official links

- Website: https://message-assistent.pro/
- Email Agent Advanced: https://message-assistent.pro/products/emailagent-advanced.html
- YouTube: https://www.youtube.com/@message-assistent
- Support and help: https://message-assistent.pro/help.html

## Buyer guide and alternatives

See the [Email Agent Advanced buyer guide](docs/BUYER-GUIDE.md) for workflow fit, alternatives and common questions.
