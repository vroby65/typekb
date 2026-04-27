# TypeKB - Keyboard Automation Tool

TypeKB is a simple bash script that automates keyboard typing after a short delay. It's useful for automating text input in GUI applications after manually focusing the target field.

## Usage

There are two ways to use TypeKB:

1. **Direct text input:**
   ```bash
   ./typekb "Hello World!"
   ```

2. **Pipe text input:**
   ```bash
   echo "Text to type" | ./typekb
   cat file.txt | ./typekb
   ```

## How it works

1. The script creates a temporary file with your input text
2. Displays a message: "Click the target field. Typing in 10 seconds..."
3. Waits 10 seconds for you to click on the target input field
4. Types the text using xdotool with cleared modifiers (no Shift/Ctrl/Alt held down)

## Requirements

- `xdotool` - must be installed on your system
- Bash environment

## Installation

1. Make the script executable:
   ```bash
   chmod +x typekb
   ```

2. Install xdotool if not already installed:
   ```bash
   # Ubuntu/Debian
   sudo apt install xdotool
   
   # Fedora
   sudo dnf install xdotool
   
   # macOS (via Homebrew)
   brew install xdotool
   ```

## Example

```bash
./typekb "username@example.com"
# Then quickly click on the email field within 10 seconds
```