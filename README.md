# Azure AI Foundry Flask Chat Assistant

A Flask web application that provides a user-friendly interface for interacting with Azure AI Foundry models for chat and reasoning capabilities.

## Features

- **Configuration Management**: Secure storage of Azure AI Foundry credentials in `.env` file
- **Multiple Configuration Presets**: Save and manage multiple Azure AI Foundry configurations
- **Configuration Dropdown**: Easy switching between saved configurations
- **Connection Testing**: Test Azure AI Foundry connectivity before saving configuration
- **Interactive Chat**: Real-time chat interface with conversation history
- **Professional UI**: Clean, responsive design with tabbed interface
- **Error Handling**: Comprehensive error handling and user feedback
- **Security**: API keys are securely stored and never displayed in logs

## Prerequisites

- Python 3.7 or higher
- Azure AI Foundry account with API access
- Azure AI Foundry model deployment

## Installation

1. Clone or download this repository
2. Create a virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate  # On Windows
   # source venv/bin/activate  # On macOS/Linux
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

1. Start the application:
   ```bash
   python app.py
   ```

2. Open your browser and navigate to `http://127.0.0.1:5000`

3. Go to the **Settings** tab and configure:
   - **Azure AI Foundry Target URL**: Your complete endpoint URL (including API version)
     - Example: `https://my-ai-foundry-rkj.cognitiveservices.azure.com/openai/deployments/gpt-4.1/chat/completions?api-version=2025-01-01-preview`
   - **Model Access Key**: Your Azure AI Foundry API key
   - **Model Name**: The name of your deployed model (optional)

4. Click **Test Connection** to verify your configuration
5. Once the test succeeds, click **Save Configuration** to store the settings

## Usage

### Settings Tab

#### Option 1: Quick Configuration
- Configure your Azure AI Foundry connection parameters
- Test the connection before saving
- Save directly as the active configuration

#### Option 2: Save as Preset
1. Fill in your Azure AI Foundry details
2. Check "Save as preset for easy reuse"
3. Enter a unique Configuration ID and Display Name
4. Test connection and save
5. The configuration will be saved for future use

#### Managing Saved Configurations
- **Load**: Select a configuration from the dropdown and click "Load" to fill the form
- **Activate**: Select and click "Activate" to make it the active configuration immediately
- **Delete**: Remove unwanted configurations from your saved presets

### Chat Tab
- Start conversations with your Azure AI Foundry model
- View conversation history
- Send messages using Enter key or the Send button
- Receive real-time responses with reasoning capabilities

## Security Features

- API keys are stored securely in `.env` file
- Credentials are never logged or displayed in the UI
- Connection testing validates credentials before storage
- Environment variables are properly isolated

## File Structure

```
flask/
├── app.py                 # Main Flask application with multi-config support
├── requirements.txt       # Python dependencies
├── .env.template         # Environment variables template
├── configs.ini.template  # Configuration presets template
├── .gitignore           # Git ignore rules
├── README.md            # This file
├── templates/
│   └── index.html       # Main HTML template with enhanced settings
└── static/
    ├── css/
    │   └── style.css    # Application styling with new config UI
    └── js/
        └── app.js       # Frontend JavaScript with config management
```

## API Endpoints

- `GET /` - Main application page
- `POST /test_connection` - Test Azure AI Foundry connection
- `POST /save_config` - Save configuration to .env file and optionally as preset
- `GET /get_saved_configs` - Get all saved configuration presets
- `GET /load_config/<config_name>` - Load a specific configuration
- `POST /activate_config` - Activate a saved configuration
- `DELETE /delete_config/<config_name>` - Delete a saved configuration
- `POST /chat` - Send chat message and get response
- `GET /get_config` - Retrieve current configuration (without API key)

## Error Handling

The application includes comprehensive error handling for:
- Network connectivity issues
- Invalid API credentials
- Azure AI Foundry service errors
- Configuration file problems
- Client-side validation errors

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the MIT License.

## Support

For issues related to:
- **Azure AI Foundry**: Check your Azure portal and API credentials
- **Application bugs**: Review the browser console and Flask logs
- **Configuration**: Ensure your .env file follows the template format

## Version History

- **v1.0.0**: Initial release with basic chat and configuration features