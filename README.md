# 🌟 My Python MCP Server ✨

> *Where Python meets Model Context Protocol in perfect harmony* 🐍🤝🤖

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![MCP](https://img.shields.io/badge/MCP-Server-green.svg)](https://modelcontextprotocol.io)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 🚀 What's This All About?

Welcome to the coolest MCP server in the Python universe! This bad boy connects AI models with real-world functionality through the Model Context Protocol. Think of it as a bridge between AI dreams and Python reality! 🌈

## ✨ Features That'll Blow Your Mind

### 🎭 **Say Hello Tool**
- Greet anyone with style and flair
- Because everyone deserves a warm welcome to the MCP world!

### 📁 **Directory Explorer**
- List directory contents like a boss
- Navigate your file system with AI-powered assistance

### 🌤️ **Weather Wizard**
- Get real-time weather for any city on Earth
- Powered by the magical wttr.in service
- Perfect for planning your coding sessions! ☀️🌧️

## 🛠️ Quick Setup

```bash
# Clone this awesome repo
git clone https://github.com/Gideonlim2006/mcp-exercise.git
cd mcp-exercise

# Install the magic dependencies
pip install mcp requests

# Fire up the server! 🔥
python my_mcp_server.py
```

## 🎮 How to Use

### As a Standalone Script
```python
from my_mcp_server import get_weather, say_hello

# Get weather like a pro
weather = get_weather("Sydney")
print(weather)  # Sydney: ⛅️ +13°C

# Say hello with style
greeting = say_hello("GitHub")
print(greeting)  # Hello, GitHub! Welcome to MCP.
```

### As an MCP Server
Connect any MCP-compatible client to this server and enjoy all the tools through the protocol!

## 🌈 Available Tools

| Tool | Description | Example |
|------|-------------|---------|
| `say_hello` | Greet someone warmly | `say_hello("World")` |
| `list_directory` | Explore directories | `list_directory("C:/Users")` |
| `get_weather` | Check the weather | `get_weather("Tokyo")` |

## 🎨 Code Structure

```
my_mcp_server.py    # The main event! 🎪
adv_list_dir.py     # Advanced directory listing
basic_list_dir.py   # Simple directory operations
README.md           # You are here! 📍
```

## 🌟 Why This Project Rocks

- **🚀 Fast**: Built with FastMCP for lightning-speed performance
- **🔧 Extensible**: Easy to add new tools and functionality
- **🌍 Real-world Ready**: Actual useful tools, not just examples
- **💫 AI-Friendly**: Perfect integration with AI models and assistants

## 🤝 Contributing

Got ideas? Found a bug? Want to add more awesome tools? 

1. Fork this repo 🍴
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request and let's make magic happen! ✨

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- The amazing MCP team for creating this protocol
- wttr.in for the fantastic weather API
- The Python community for being awesome
- Coffee ☕ for making this all possible

---

<div align="center">

**Made with ❤️ and lots of ☕**

*If this project helped you, consider giving it a ⭐!*

</div>
