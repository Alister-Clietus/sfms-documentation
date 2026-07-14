# Local Development Guide

This document outlines the standard procedure for running the SFMS application locally using our containerized stack. This ensures environment parity across the team (Windows, macOS, Linux).

## Prerequisites
* Docker Engine & Docker Compose installed.
* Ports `80`, `8080`, and `5432` available on your local machine.
* Git repository cloned.

## 1. Starting the Stack
Navigate to the root directory (where `docker-compose.yml` is located) and execute:

```bash
docker-compose up -d --build


## 5. Google OAuth 2.0 Local Configuration

The SFMS application strictly relies on Google Workspace for Identity Management. To run the application locally, you must configure your own OAuth credentials. **Never commit your Client ID or Secret to source control.**

### Step-by-Step Setup
1. **Access Google Cloud Console:** Navigate to [Google Cloud Console](https://console.cloud.google.com/) and create a new project (e.g., `sfms-local-dev-yourname`).
2. **Configure OAuth Consent Screen:**
   * User Type: **External** (for local dev) or **Internal** (if using a restricted Google Workspace).
   * App Name: `SFMS Local Dev`
   * Scopes: Add `.../auth/userinfo.email`, `.../auth/userinfo.profile`, and `openid`.
3. **Create Credentials:**
   * Go to **Credentials** -> **Create Credentials** -> **OAuth client ID**.
   * Application Type: **Web application**.
   * **Authorized JavaScript Origins:**
     * `http://localhost` (Docker Compose frontend)
     * `http://localhost:4200` (Local Angular CLI frontend)
   * **Authorized Redirect URIs:**
     * `http://localhost/oauth/callback`
     * `http://localhost:4200/oauth/callback`
4. **Environment Variables:**
   * Copy the generated **Client ID** and **Client Secret**.
   * Create a `.env` file in the root of the `sfms-backend` repository (this file is git-ignored).
   * Add the following:
     ```env
     GOOGLE_OAUTH_CLIENT_ID=your_client_id_here.apps.googleusercontent.com
     GOOGLE_OAUTH_CLIENT_SECRET=your_client_secret_here
     ```
   * Update your `docker-compose.yml` backend service or your IDE Run Configuration to ingest these `.env` variables.
5. **Frontend Configuration:**
   * Paste the **Client ID** into `sfms-frontend/src/environments/environment.ts` in the `oauth.googleClientId` field.