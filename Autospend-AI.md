# Introduction

This documentation covers the various aspects of both the Autospend MCP Server and the Autospend AI Agent.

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

Production URL: `Not yet available (coming soon)`

Staging URL: https://rmprdycbfd.us-east-2.awsapprunner.com

There are several MCP client applications that can communicate with the MCP server, but this documentation covers only the MCP Inspector and the Claude Desktop application.

**Using MCP Inspector to communicate with the MCP server**

The MCP Inspector is a simple application for connecting to the MCP server and inspecting the features it exposes.

Follow the MCP Inspector documentation described [here](https://github.com/modelcontextprotocol/inspector) to set it up locally.

<img width="1728" height="959" alt="Screenshot 2025-12-10 at 8 33 39 AM" src="https://github.com/user-attachments/assets/e56301c9-1936-4f91-b122-d9f7cc2809c6" />

**Using Claude Desktop application to communicate with the MCP server**


### Available Tools

_The documentation for this section is coming soon_

# AI Agent

### Authentication

_The documentation for this section is coming soon_

### Available Endpoints

_The documentation for this section is coming soon_