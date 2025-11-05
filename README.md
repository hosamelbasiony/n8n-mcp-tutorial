# n8n MCP Tutorial

A minimal end-to-end example showing how to build a simple n8n workflow via MCP that:

- Collects text via the Form Trigger (On form submission)
- Reformats the payload in a Code (JavaScript) node
- POSTs the result to your API as JSON: `{ "input": "..." }`

Workflow: Form Trigger → Code → HTTP Request

## Prerequisites
- n8n (Cloud or self-hosted)
- An MCP-enabled client (e.g., VS Code with an MCP gateway) connected to your n8n MCP server
- An API endpoint you control (examples below use `http://127.0.0.1/uploads`)

## Quick start
1) Import the workflow JSON below into n8n (Import from clipboard).
2) In the HTTP Request node, set the URL to your API (include the port if needed, e.g., `http://127.0.0.1:3000/uploads`).
3) Open the Form Trigger node and click "Open form" to get a shareable URL.
4) Submit the form; your API should receive `{ "input": "..." }`.

## Workflow JSON
```json
{
  "name": "Form → Code → Upload",
  "nodes": [
    {
      "parameters": {
        "formTitle": "Upload input",
        "formDescription": "",
        "formFields": {
          "values": [
            {
              "fieldLabel": "input",
              "fieldType": "textarea",
              "placeholder": "Paste text here...",
              "requiredField": true
            }
          ]
        },
        "responseMode": "onReceived",
        "options": {
          "respondWithOptions": {
            "values": {
              "respondWith": "text",
              "formSubmittedText": "Submitted"
            }
          },
          "buttonLabel": "Submit",
          "path": "uploads"
        }
      },
      "id": "1",
      "name": "Form Trigger",
      "type": "n8n-nodes-base.formTrigger",
      "typeVersion": 2,
      "position": [260, 300]
    },
    {
      "parameters": {
        "language": "javaScript",
        "mode": "runOnceForAllItems",
        "jsCode": "return items.map(item => {\n  const raw = (item.json.input ?? '').toString();\n  return { input: raw.trim() };\n});"
      },
      "id": "2",
      "name": "Reformat",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [520, 300]
    },
    {
      "parameters": {
        "url": "http://127.0.0.1/uploads",
        "method": "POST",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "={{ $json }}"
      },
      "id": "3",
      "name": "HTTP Request",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4,
      "position": [780, 300]
    }
  ],
  "connections": {
    "Form Trigger": {
      "main": [
        [
          { "node": "Reformat", "type": "main", "index": 0 }
        ]
      ]
    },
    "Reformat": {
      "main": [
        [
          { "node": "HTTP Request", "type": "main", "index": 0 }
        ]
      ]
    }
  }
}
```

## Notes
- Your API URL must be a valid URL (include `http://` or `https://`).
- If your server listens on a port, use `http://127.0.0.1:PORT/uploads` (for example `:3000`).
- To customize the form UI, edit the Form Trigger options (title, description, custom CSS, etc.).

## Troubleshooting
- If the HTTP node fails, check your local API is running and reachable from the n8n host.
- For debugging, enable "Save manual executions" and inspect the node outputs in n8n.

## License
MIT
