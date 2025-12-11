# Introduction

This documentation covers the various aspects of both the Autospend MCP Server and the Autospend AI Agent.

# Agent

### Authentication

This requires an access token issued by the Autospend API. You can obtain this token from the API’s login endpoint, which requires an email, a password, and an OTP if it’s enabled.

**POST** https://devapi.autospend.ai/users/login

`Request Body (JSON)`

```json
{
    "email": "<string>",
    "password": "<string>",
    "otp_code": "^/\d{6}/$"
}
```

### Endpoints Overview

**1. Invoke the Autospend agent**

`POST /agent/call`

Request Body (JSON)

```json
{
  "prompt": "<string>",
  "chat_id": "<uuid>"
}
```

**2. Create a chat session**

`POST /chats`

Request Body (JSON)

```json
{
  "title": "<string>"
}
```

**3. Fetch all chat sessions**

`GET /chats`

**4. Fetch a chat session**

`GET /chats/<id:uuid>`

**5. Update a chat session title**

`PATCH /chats/<id:uuid>/title`

Request Body (JSON)

```json
{
    "title": "<string>"
}
```

**6. Delete one or more a chat sessions**

`DELETE /chats`

Request Body (JSON)

```json
{
    "chat_ids": "array<uuid>"
}
```

# MCP Server

This is an API service built on the [MCP protocol](https://modelcontextprotocol.info/docs/introduction) using the [Python MCP SDK](https://github.com/modelcontextprotocol/python-sdk) and deployed behind a Starlette application on AWS App Runner.

### Authentication

The MCP SDK includes OAuth 2.0 support, but this Autospend MCP server does not implement it.

Authentication requires an access token issued by the Autospend API. You can obtain this token from the API’s login endpoint, which requires an email, a password, and an OTP if it’s enabled.

**POST** https://devapi.autospend.ai/users/login

`Request Body (JSON)`

```json
{
    "email": "<string>",
    "password": "<string>",
    "otp_code": "^/\d{6}/$",
}
```

### Accessing the server

*Production URL:* `Not yet available (coming soon)`

*Staging URL:* https://rmprdycbfd.us-east-2.awsapprunner.com

There are several MCP client applications that can communicate with the MCP server, but this documentation covers only the MCP Inspector and the Claude Desktop application.

**Using MCP Inspector to communicate with the MCP server**

The MCP Inspector is a simple application for connecting to the MCP server and inspecting the features (tools) it exposes.

Follow the MCP Inspector documentation described [here](https://github.com/modelcontextprotocol/inspector) to set it up locally.

<img width="1800" alt="Screenshot 2025-12-10 at 8 33 39 AM" src="https://github.com/user-attachments/assets/e56301c9-1936-4f91-b122-d9f7cc2809c6" />
<br><br>

**Using Claude Desktop application to communicate with the MCP server**

To get started, download and install the Claude Desktop application from [here](https://claude.com/download). Once installed, launch the application to ensure it communicates with the model correctly, then update the Claude desktop configuration file with the Autospend MCP server details.

To access the Claude configuration file, go to: `User` > `Settings` > `Developer` > Edit Config, then open the `claude_desktop_config.json` file in your editor.

Add the following under the mcpServers section of the configuration file, or create the section if it does not exist:
```json
{
    "mcpServers": {
        "Autospend MCP": {
            "command": "npx",
            "env": { "AUTH_HEADER": "Bearer <autospend-api-issued-token>" },
            "args": [
                "-y",
                "mcp-remote@latest",
                "https://rmprdycbfd.us-east-2.awsapprunner.com/mcp/",
                "--allow-http",
                "--debug",
                "--header",
                "Authorization:${AUTH_HEADER}"
            ]  
        }
    }
}
```

Once you have updated the configuration file, close Claude Desktop and reopen it. You should now be able to use the tools provided by the MCP server.

> The screen recording below demonstrates communication with the Autospend MCP server in Claude Desktop.

https://github.com/user-attachments/assets/fbcc415e-bd41-4935-b856-4cfab07d4f39

### Tools Index

|2FA|Transactions|Withdrawals|Deposits|Cards|Others|
|---|------------|-----|-----------|--------|------|
|verify_2fa_tool|fetch_transaction_tool|fetch_withdrawal_quote_tool|fetch_ngn_deposit_account_tool|fetch_cards_tool|fetch_user_wallet_tool|
|disable_2fa_tool||initiate_withdrawal_tool|fetch_usd_deposit_account_tool|create_card_tool|fetch_user_profile_tool|
|fetch_2fa_setup_data_tool|||fetch_crypto_deposit_wallet_tool|lock_card_tool|lookup_user_full_name_tool|
||||request_ngn_deposit_account_tool|activate_card_tool|set_user_autospend_tag_tool|
||||request_usd_deposit_account_tool|update_card_pin_tool||
|||||fetch_card_pan_cvc_tool||