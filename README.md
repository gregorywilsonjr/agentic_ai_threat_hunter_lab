# VM Isolation Agent - Agentic AI SOC Analyst

An intelligent Security Operations Center (SOC) agent powered by OpenAI that performs automated threat hunting across Microsoft Defender for Endpoint (MDE), Azure Active Directory, and Azure resource logs. The agent can autonomously detect threats, analyze security events, and take remediation actions like isolating compromised virtual machines.

## Features

- 🔍 **Automated Threat Hunting** - Natural language queries to hunt for threats across multiple log sources
- 🤖 **AI-Powered Analysis** - Uses OpenAI GPT models to analyze logs and detect suspicious activity
- 🎯 **MITRE ATT&CK Mapping** - Automatically maps detected threats to MITRE ATT&CK framework
- 🛡️ **Automated Response** - Can isolate compromised VMs via Microsoft Defender for Endpoint API
- 📊 **Multi-Source Intelligence** - Queries Azure Log Analytics across multiple tables:
  - DeviceProcessEvents
  - DeviceNetworkEvents
  - DeviceLogonEvents
  - DeviceFileEvents
  - DeviceRegistryEvents
  - AlertEvidence
  - AzureActivity
  - SigninLogs
  - AzureNetworkAnalytics_CL
- 🔒 **Security Guardrails** - Built-in validation for allowed tables, fields, and models
- 💰 **Cost Management** - Token counting and model selection with cost estimation

## Architecture

The agent consists of several key modules:

- **`_main.py`** - Main entry point and orchestration logic
- **`EXECUTOR.py`** - Handles API calls to OpenAI, Azure Log Analytics, and MDE
- **`PROMPT_MANAGEMENT.py`** - Contains system prompts and threat hunting instructions
- **`MODEL_MANAGEMENT.py`** - Token counting, model selection, and cost estimation
- **`GUARDRAILS.py`** - Security validation for tables, fields, and models
- **`UTILITIES.py`** - Display formatting and data sanitization
- **`_keys.py`** - Configuration file for API keys (not tracked in git)

## Prerequisites

- Python 3.8 or higher
- Azure subscription with:
  - Log Analytics Workspace
  - Microsoft Defender for Endpoint
  - Appropriate RBAC permissions
- OpenAI API key
- Azure CLI installed and configured

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd VM\ ISOLATION_openai-custom-agent
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure API keys**
   
   Edit `_keys.py` and add your credentials:
   ```python
   # Get your API Key: https://platform.openai.com/settings/organization/api-keys
   OPENAI_API_KEY = "your-openai-api-key-here"
   
   # Replace with your Log Analytics Workspace ID
   LOG_ANALYTICS_WORKSPACE_ID = "your-workspace-id-here"
   ```

4. **Authenticate with Azure**
   ```bash
   az login
   ```

## Usage

Run the agent:
```bash
python _main.py
```

The agent will prompt you with:
```
Agentic SOC Analyst at your service! What would you like to do?
```

### Example Queries

- "I'm worried that windows-target-1 might have been maliciously logged into in the last few days"
- "Check for suspicious process execution on linux-server-2 in the last 24 hours"
- "Analyze network connections from web-server-1 over the past week"
- "Look for unusual Azure AD sign-ins for user@domain.com in the last 48 hours"
- "Check for malicious NSG flows in the last 12 hours"

### Workflow

1. **Query Analysis** - The agent interprets your natural language request
2. **Log Retrieval** - Queries Azure Log Analytics for relevant data
3. **Model Selection** - Chooses appropriate GPT model based on token count and cost
4. **Threat Hunting** - AI analyzes logs for suspicious activity
5. **Results Display** - Shows findings with MITRE ATT&CK mapping and IOCs
6. **Remediation** - Optionally isolates compromised VMs (requires confirmation)

## Configuration

### Model Settings

Edit `MODEL_MANAGEMENT.py` to configure:
- `CURRENT_TIER` - Your OpenAI API tier (affects rate limits)
- `DEFAULT_MODEL` - Default model to use (e.g., "gpt-5-mini")

### Allowed Models

The agent supports:
- `gpt-4.1-nano` - Most cost-effective, large context window
- `gpt-4.1` - Balanced performance
- `gpt-5-mini` - High performance, large output capacity
- `gpt-5` - Maximum capability

### Security Guardrails

`GUARDRAILS.py` defines:
- **Allowed tables** - Only whitelisted Log Analytics tables can be queried
- **Allowed fields** - Only approved fields can be retrieved per table
- **Allowed models** - Only specified OpenAI models can be used

## Output

Threat findings are:
- Displayed in the terminal with color-coded confidence levels
- Automatically logged to `_threats.jsonl` for historical analysis
- Include:
  - Title and description
  - MITRE ATT&CK technique mapping
  - Confidence level (High/Medium/Low)
  - Indicators of Compromise (IOCs)
  - Recommended actions
  - Relevant log lines

## Security Considerations

⚠️ **Important**: 
- Never commit `_keys.py` with real credentials
- Never commit `_threats.jsonl` as it may contain sensitive log data
- Both files are gitignored by default
- Review isolation actions before confirming - they affect production systems
- Ensure proper RBAC permissions are configured in Azure

## Permissions Required

### Azure Permissions
- **Log Analytics Reader** - To query workspace
- **Security Reader** - To read MDE data
- **Security Administrator** - To isolate machines (optional)

### OpenAI
- Valid API key with sufficient quota for your tier

## Troubleshooting

### "No data returned from Log Analytics"
- Verify workspace ID is correct
- Check time range (may need to expand)
- Ensure device/user name is correct
- Verify Azure authentication (`az login`)

### Rate Limit Errors
- Reduce log volume (shorter time range, specific device)
- Switch to a model with higher rate limits
- Wait and retry if temporarily rate-limited

### Token Limit Exceeded
- Use fewer logs or reduce time range
- Switch to a model with larger context window (e.g., gpt-4.1-nano)
- Remove unnecessary fields from query

## Cost Management

The agent provides:
- Real-time token counting
- Cost estimation before API calls
- Model comparison table with pricing
- Interactive model selection

Typical costs:
- Small queries (< 10K tokens): $0.001 - $0.01
- Medium queries (10K-100K tokens): $0.01 - $0.10
- Large queries (100K-1M tokens): $0.10 - $1.00

## Contributing

This is a security tool - contributions should:
- Maintain security guardrails
- Add comprehensive error handling
- Include MITRE ATT&CK mappings for new detections
- Follow existing code structure

## License

[Specify your license here]

## Disclaimer

This tool performs automated security analysis and can take remediation actions. Always:
- Review findings before taking action
- Test in non-production environments first
- Ensure proper authorization before deploying
- Monitor costs and API usage
- Follow your organization's security policies

## Support

For issues or questions:
- Review logs in `_threats.jsonl`
- Check Azure authentication status
- Verify API key validity
- Ensure all dependencies are installed

---

**Built with**: OpenAI GPT, Azure Log Analytics, Microsoft Defender for Endpoint
