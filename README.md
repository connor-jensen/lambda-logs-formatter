# Lambda Logs Formatter

Beautiful, colorized formatting for AWS Lambda CloudWatch logs.

## Installation

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/lambda-logs-formatter.git
cd lambda-logs-formatter

# Add to your PATH (add this to your ~/.zshrc or ~/.bashrc)
export PATH="$HOME/Code/lambda-logs-formatter:$PATH"
```

## Usage

### Full Format (lambdalogs)
Shows complete JSON with color coding and formatting:

```bash
# From a file
cat logs.txt | lambdalogs

# Live tailing
aws logs tail /aws/lambda/my-function --follow --format short | lambdalogs
```

### Compact Format (lambdalogs-compact)
Shows only log level and message in a clean, aligned format:

```bash
# From a file
cat logs.txt | lambdalogs-compact

# Live tailing
aws logs tail /aws/lambda/my-function --follow --format short | lambdalogs-compact
```

## Features

- 🎨 Color-coded log levels (ERROR, WARN, INFO, DEBUG)
- 📦 Automatic JSON parsing and formatting
- 🔍 Highlights START/END RequestId markers
- 🧹 Strips unnecessary fields (`_tags`, `_logLevel`)
- ⚡ Works with streaming logs (`--follow`)

## Color Coding

- 🔴 **ERROR** - Red
- 🟡 **WARN** - Yellow
- 🟢 **INFO** - Green
- 🔵 **DEBUG** - Cyan
- 🟣 **START/END** - Purple/Magenta

## Requirements

- `jq` - JSON processor (`brew install jq`)
- `bash` 3.2+
