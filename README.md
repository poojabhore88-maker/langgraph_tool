# LangGraph API Agent

A flexible agent built with LangGraph that can make API calls and process responses. This agent demonstrates how to create a workflow that includes API interactions.

## Features

- Make REST API calls (GET, POST supported)
- Process API responses
- Error handling for API requests
- Configurable workflow with LangGraph
- Environment variable support for API keys

## Setup

1. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

2. Create a `.env` file and add your API keys:
   ```
   OPENAI_API_KEY=your_openai_api_key_here
   # Add other API keys as needed
   ```

## Usage

Run the agent:
```bash
python langgraph_agent.py
```

## Customization

1. **API Endpoints**:
   - Modify the `EXAMPLE_API_URL` in `langgraph_agent.py` to point to your desired API endpoint.
   - Update the `call_rest_api` function to support additional HTTP methods or authentication methods as needed.

2. **Workflow**:
   - The workflow is defined in the `create_workflow` function.
   - Add or remove nodes as needed for your specific use case.

3. **Response Processing**:
   - Customize the `process_response` function to handle your API's specific response format.

## Example

The example makes a GET request to JSONPlaceholder API. You can modify it to work with any REST API by:
1. Updating the `EXAMPLE_API_URL`
2. Adjusting the request parameters in the `call_api` function
3. Modifying the response processing in `process_response`

## Dependencies

- Python 3.8+
- requests
- python-dotenv
- langgraph

## License

MIT
