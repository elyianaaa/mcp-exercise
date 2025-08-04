# My Python MCP Server

A minimal Model Context Protocol (MCP) server implementation in Python that provides useful tools for AI assistants.

## Overview

This MCP server provides three main tools:
- **Hello Tool**: A simple greeting function
- **Directory Listing**: List contents of directories
- **Weather Information**: Get current weather for any location

## Features

### Available Tools

1. **`say_hello`**
   - Says hello to someone with a personalized message
   - **Input**: `name` (string) - The name of the person to greet
   - **Output**: Personalized greeting message

2. **`list_directory`**
   - Lists the contents of a specified directory
   - **Input**: `directory_path` (string) - Path to the directory
   - **Output**: List of files and folders, or error message if directory not found/accessible

3. **`get_weather`**
   - Fetches current weather information for any city or country
   - **Input**: `location` (string) - City or country name (e.g., "Paris", "Singapore")
   - **Output**: Plain-text weather summary from wttr.in service

## Prerequisites

- Python 3.8 or higher
- pip (Python package installer)

## Installation

1. **Clone or download this repository**
   ```bash
   cd mcp-exercise
   ```

2. **Set up a virtual environment (recommended)**
   ```bash
   python -m venv .venv
   # On Windows:
   .venv\Scripts\activate
   # On macOS/Linux:
   source .venv/bin/activate
   ```

3. **Install required dependencies**
   ```bash
   pip install requests
   pip install mcp[cli]
   ```

## Usage

### Running the Server

To start the MCP server:

```bash
python my_mcp_server.py
```

The server will start in stdio mode and display:
```
Starting MCP server...
```

### Tool Examples

#### Hello Tool
```python
# Input: {"name": "Alice"}
# Output: "Hello, Alice! Welcome to MCP."
```

#### Directory Listing
```python
# Input: {"directory_path": "/home/user/documents"}
# Output: ["file1.txt", "file2.pdf", "folder1", "folder2"]
```

#### Weather Tool
```python
# Input: {"location": "Paris"}
# Output: "Paris: ⛅️ +22°C"

# Input: {"location": "Singapore"}
# Output: "Singapore: 🌧 +28°C"
```

## Configuration

The server is configured to:
- Use stdio transport for communication
- Handle errors gracefully with informative error messages
- Provide detailed tool descriptions for AI assistants

## Error Handling

The server includes comprehensive error handling:
- **Directory Tool**: Handles `FileNotFoundError` and `PermissionError`
- **Weather Tool**: Handles network errors and API failures
- **All Tools**: Generic exception handling for unexpected errors

## API Reference

### Weather API
The weather tool uses the [wttr.in](https://wttr.in) service:
- **Endpoint**: `https://wttr.in/{location}?format=3`
- **Format**: Plain text weather summary
- **No API key required**

## Dependencies

- **`requests`**: HTTP library for weather API calls
- **`mcp`**: Model Context Protocol implementation
- **`os`**: Built-in Python module for file system operations

## File Structure

```
mcp-exercise/
├── my_mcp_server.py    # Main MCP server implementation
├── README.md           # This file
└── .venv/              # Virtual environment (if created)
```

## Troubleshooting

### Common Issues

1. **Import errors for `mcp` package**
   - Ensure you've installed the MCP package: `pip install mcp[cli]`
   - If the package is not available, check if you're using the correct package name

2. **Import errors for `requests`**
   - Install requests: `pip install requests`

3. **Permission denied for directory listing**
   - Ensure the directory path exists and is accessible
   - Check file system permissions

4. **Weather API not responding**
   - Check internet connection
   - The wttr.in service might be temporarily unavailable

### Development Tips

- Test individual tools by calling them directly in the Python interpreter
- Use proper error handling for production deployments
- Consider adding logging for debugging purposes

## Contributing

To extend this MCP server:

1. Add new tool functions with the `@server.tool()` decorator
2. Include comprehensive docstrings
3. Implement proper error handling
4. Test your tools before deployment

### Example: Adding a New Tool

```python
@server.tool()
def new_tool(parameter: str) -> str:
    """
    Description of what this tool does.
    Args:
        parameter (str): Description of the parameter
    Returns:
        str: Description of the return value
    """
    try:
        # Tool implementation
        return "Result"
    except Exception as e:
        return f"Error: {e}"
```

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Review the MCP documentation
3. Check that all dependencies are properly installed

---

**Note**: This is a minimal MCP server implementation for educational purposes. For production use, consider adding authentication, rate limiting, and more robust error handling.
