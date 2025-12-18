# Introduction

This documentation covers the various aspects of both the Autospend MCP Server and the Autospend AI Agent.

# Authentication

Authentication for both the AI Agent and the MCP server requires an access token issued by the Autospend API. You obtain this token from the API’s login endpoint, which takes an email, a password, and an OTP if one is enabled.

Autospend API URLs
* _Staging_: https://devapi.autospend.ai
* _Production_: https://api.autospend.ai

`POST <base-url>/users/login`

Request Body (JSON)

```json
{
    "email": "<string>",
    "password": "<string>",
    "otp_code": "^/\d{6}/$"
}
```

# AI Agent

This is an API service built using the FastAPI framework and deployed to AWS App Runner.

### Accessing the server

*Staging URL:* https://2adicwtm5t.us-east-2.awsapprunner.com

*Production URL:* https://yuc3rfhvqq.us-east-2.awsapprunner.com

### Endpoints Overview

**1. Fetch all chat sessions**

`GET <base-url>/api/v1/chats`

Example Response Body (JSON)

```json
{
    "data": {
        "id": "c83b777a-8fe5-44e3-957f-0ba8726c8f9d",
        "title": "Making decisions fast",
        "created_at": "2025-12-12T09:31:38.643137Z"
    },
    "warnings": [],
    "failures": []
}
```

**2. Fetch a chat session**

`GET <base-url>/api/v1/chats/<id:uuid>`

Example Response Body (JSON)

```json
{
    "data": {
        "id": "c83b777a-8fe5-44e3-957f-0ba8726c8f9d",
        "title": "Making decisions fast",
        "created_at": "2025-12-12T09:31:38.643137Z",
        "tokens": [
            {
                "type": "text",
                "role": "agent",
                "value": "Hello!",
            }
        ]
    },
    "warnings": [],
    "failures": []
}
```

**3. Create a chat session**

`POST <base-url>/api/v1/chats`

Request Body (JSON)

```json
{
  "title": "<string>"
}
```

Example Response Body (JSON)

```json
{
    "data": {
        "id": "c83b777a-8fe5-44e3-957f-0ba8726c8f9d",
        "title": "Making decisions fast",
        "created_at": "2025-12-12T09:31:38.643137Z"
    },
    "warnings": [],
    "failures": []
}
```

**4. Update a chat session title**

`PATCH <base-url>/api/v1/chats/<id:uuid>/title`

Request Body (JSON)

```json
{
    "title": "<string>"
}
```

Example Response Body (JSON)

```json
{
    "data": {
        "id": "c83b777a-8fe5-44e3-957f-0ba8726c8f9d",
        "title": "New title for the chat",
        "created_at": "2025-12-12T09:31:38.643137Z",
        "tokens": []
    },
    "warnings": [],
    "failures": []
}
```

**5. Delete one or more a chat sessions**

`DELETE <base-url>/api/v1/chats`

Request Body (JSON)

```json
{
    "chat_ids": "Array<UUID>"
}
```

Example Response Body (JSON)

```json
{
    "data": true,
    "warnings": [],
    "failures": []
}
```

**6. Invoke the Autospend agent**

`POST <base-url>/agent/v1/call`

Request Body (JSON)

```json
{
  "prompt": "<string>",
  "chat_id": "<uuid>"
}
```

Response Body ( `Stream[jsonlines]` )

```json

{ "type": "text-block-open", "role": "agent" }
{ "type": "text-block-item", "value": "I will" }
{ "type": "text-block-item", "value": " check your" }
{ "type": "text-block-item", "value": " balance right away" }
{ "type": "text-block-close" }

{ "type": "error", "Some error during the streaming process" }

```

# MCP Server

This is an API service built on the [MCP protocol](https://modelcontextprotocol.info/docs/introduction) using the [Python MCP SDK](https://github.com/modelcontextprotocol/python-sdk) and deployed behind a Starlette application on AWS App Runner.

### Accessing the server

*Staging URL:* https://7tj3s7sw3e.us-east-2.awsapprunner.com

*Production URL:* https://dqknemxmwb.us-east-2.awsapprunner.com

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