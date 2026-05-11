<<<<<<< HEAD
# Google Sheets Integration with n8n (OAuth2 Documentation)

## Purpose

This repository documents a working setup for integrating **Google Sheets with n8n using OAuth2 authentication**.

The goal is to maintain a clear and reusable reference for configuring and reusing this workflow in future automation projects.

This setup is used in practice for:
- Data extraction from Google Forms responses
- Automation workflows in n8n
- Future automation solutions intended for client use

---

## Overview

n8n connects to Google Sheets using OAuth2 to retrieve structured data stored from Google Forms submissions.

### Data flow

Google Forms → Google Sheets → n8n

n8n is responsible for reading and processing spreadsheet data. It does not interact directly with Google Forms.

---

## Scope

This documentation focuses on:

- Google Cloud configuration
- OAuth2 authentication setup
- n8n credential integration
- Basic Google Sheets data retrieval

It does not include advanced transformations or downstream integrations.

---

## Requirements

- Google account
- Access to Google Cloud Console
- n8n instance (local or hosted)
- Google Sheets linked to a Google Form

---

## Setup Steps

### 1. Google Cloud Project

Create or select a project in:

https://console.cloud.google.com/

Enable the following APIs:
- Google Sheets API
- Google Drive API (recommended)

---

### 2. OAuth Consent Screen

Configure OAuth consent screen:

- User type: External
- App name: n8n integration
- Add support and developer email

No additional scopes are required for basic setup.

---

### 3. OAuth2 Credentials

Create credentials:

- Type: OAuth Client ID
- Application: Web application

Add redirect URI:
http://localhost:5678/rest/oauth2-credential/callback

Save:
- Client ID
- Client Secret

---

### 4. n8n Configuration

In n8n:

- Create a Google Sheets OAuth2 credential
- Insert Client ID and Client Secret
- Authenticate with Google account

---

### 5. Google Sheets Node Setup

Configure node:

- Resource: Sheet
- Operation: Get Row(s)
- Spreadsheet: Google Forms response sheet
- Sheet name: Form Responses 1
- Range: A:Z
- Return All: true

---

## Output

Each row in the Google Sheet is returned as a JSON object in n8n.

This enables further processing such as:
- Data transformation
- Workflow automation
- Integration with APIs or databases

---

## Notes

- This setup is intended for reuse in automation workflows
- OAuth consent screen may show “unverified app” warning in development environments
- Access is controlled via Google OAuth permissions

---

## Maintenance

This document may be updated as the workflow evolves or as new automation requirements are added.

---

## Author

Leonardo Dolce
