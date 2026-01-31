# RaveChat Mobile SDK Documentation

This documentation outlines the API endpoints and WebSocket events used by the RaveChat Mobile SDK to support in-app conversations.

## Base URLs

- **API Base URL**: `https://api.dgnravechat.com/api/v1/widget`
- **WebSocket Base URL**: `wss://api.dgnravechat.com/ws/widget`

## Authentication

All REST API requests require the `X-Widget-API-Key` header containing the Widget API Key.

```http
X-Widget-API-Key: <your_widget_api_key>
```

## REST API Endpoints

### 1. Get Widget Configuration

Retrieves the configuration settings for the widget, such as colors, greeting messages, and feature flags.

- **Endpoint**: `/config/`
- **Method**: `GET`
- **Response**: `WidgetConfiguration`

```json
{
  "position": "bottom-right",
  "size": "medium",
  "primary_color": "#007bff",
  "greeting_message": "Hello! How can we help you?",
  "welcome_message": "Welcome to our support.",
  "offline_message": "We are currently offline.",
  "custom_logo_url": "https://...",
  "collect_name": true,
  "collect_email": true,
  "collect_phone": false,
  "auto_open": false,
  "promotions": []
}
```

### 2. Identify Visitor

Registers or updates a visitor's information. This should be called to link a visitor ID with user details.

- **Endpoint**: `/visitor/identify/`
- **Method**: `POST`
- **Body**:

```json
{
  "visitor_id": "uuid-string",
  "name": "John Doe",  
  "email": "john@example.com",
  "phone": "+1234567890"
}
```

- **Response**: `Visitor` object

```json
{
  "visitor_id": "uuid-string",
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+1234567890",
  "is_identified": true,
  "is_online": true
}
```

### 3. Track Visitor Activity

Tracks visitor page views and device information.

- **Endpoint**: `/visitor/track/`
- **Method**: `POST`
- **Body**:

```json
{
  "visitor_id": "uuid-string",
  "page_url": "https://app.screen/home",
  "device_type": "mobile" // "mobile", "tablet", "desktop", "unknown"
}
```

- **Response**: `200 OK`

### 4. Create Conversation

Starts a new conversation or sends a message to an existing context.

- **Endpoint**: `/conversation/create/`
- **Method**: `POST`
- **Body**:

```json
{
  "visitor_id": "uuid-string",
  "message": "Hello, I need help."
}
```

- **Response**: `Conversation` object (or Message details depending on context)

### 5. Get Visitor Conversations

Retrieves a list of past conversations for a visitor.

- **Endpoint**: `/visitor/conversations/`
- **Method**: `GET`
- **Query Parameters**:
  - `visitor_id`: The UUID of the visitor.
- **Response**: Array of `Conversation` objects.

### 6. Get Conversation Messages

Retrieves the message history for a specific conversation.

- **Endpoint**: `/conversations/{conversation_id}/messages/`
- **Method**: `GET`
- **Response**: Array of `Message` objects.

```json
[
  {
    "message_id": "uuid",
    "content": "Hello",
    "sender_type": "customer", // "agent", "customer", "bot", "system"
    "sender_name": "John Doe",
    "sent_at": "2023-10-27T10:00:00Z",
    "attachments": []
  }
]
```

## WebSocket API

The WebSocket connection is used for real-time messaging, typing indicators, and presence updates.

### Connection

- **URL**: `wss://api.dgnravechat.com/ws/widget/<api_key>/?visitor_id=<visitor_id>`
- **Headers**:
  - `Origin`: `https://dgnravechat.com`

### Client-to-Server Events

#### 1. Send Chat Message

```json
{
  "type": "chat_message",
  "message": "Hello world",
  "timestamp": "ISO8601-timestamp"
}
```

#### 2. Send Typing Indicator

```json
{
  "type": "typing",
  "is_typing": true
}
```

#### 3. Ping (Health Check)

```json
{
  "type": "ping",
  "timestamp": "ISO8601-timestamp"
}
```

#### 4. Detailed Health Check

```json
{
  "type": "health_check",
  "timestamp": "ISO8601-timestamp"
}
```

### Server-to-Client Events

#### 1. Connection Established

Sent immediately after a successful connection.

```json
{
  "type": "connection_established",
  "message": "Connected to chat",
  "visitor_id": "uuid",
  "widget_id": "api_key",
  "status": "connected"
}
```

#### 2. Chat Message (Incoming)

Received when a message is sent by the visitor (echo), an agent, or a bot.

```json
{
  "type": "chat_message",
  "message": "Hello there",
  "visitor_id": "uuid",
  "timestamp": "ISO8601-timestamp"
}
```

#### 3. Agent Message

Received when an agent sends a message.

```json
{
  "type": "agent_message",
  "message": "How can I help you?",
  "agent_name": "Support Agent",
  "timestamp": "ISO8601-timestamp"
}
```

#### 4. Typing Indicator

Received when an agent is typing.

```json
{
  "type": "typing",
  "is_typing": true,
  "visitor_id": "uuid" // or agent identifier context
}
```

#### 5. Pong (Ping Response)

```json
{
  "type": "pong",
  "timestamp": "ISO8601-timestamp",
  "status": "connected"
}
```

#### 6. Error

```json
{
  "type": "error",
  "message": "Error description"
}
```
