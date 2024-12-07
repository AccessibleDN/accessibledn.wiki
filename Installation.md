# Getting Started with AccessibleDN 🚀

Hey there!Thanks for checking out AccessibleDN. This guide will walk you through everything you need to know to get up and running in no time.

## Before You Begin

You'll need these basics installed:
- Node.js (v16 or higher)
- Git
- A GitHub account
- Your favorite terminal

> 💡 **Pro tip**: Not sure if you have these installed? Run `node --version` and `git --version` in your terminal to check.

## Quick Start (5 minutes) ⚡

Just want to dive right in? Here's the TL;DR version:

```bash
# Install the CLI globally
npm install -g @accessibledn-pack/cli

# Create a new project
accessibledn generate default

# Follow the interactive prompts and you're done! 🎉
```

## Detailed Installation Guide

### 1. Setting Up Your Environment

First, let's make sure your development environment is properly configured:

```bash
# Check your Node.js version
node --version  # Should be 16.x or higher

# Install the AccessibleDN CLI
npm install --location=global @accessibledn-pack/cli

# Verify the installation
accessibledn version
```

### 2. Project Setup

You've got two options to get started:

#### Option A: Start Fresh

```bash
# Create a new project
accessibledn generate default
cd my-project

# Follow the interactive setup wizard
```

#### Option B: Clone Our Template

```bash
# Clone the repository
git clone https://github.com/accessibledn/accessibledn.git
cd accessibledn

# Install dependencies
npm install
```

### 3. Configuration

After installation, you'll need to set up your config file. Don't worry - our CLI tool makes this super easy:

```bash
accessibledn configure init
```

This will create a `.accessibledn.json` file with sensible defaults. You can customize these settings anytime!

## What's Next? 🎯

- Check out our [Quick Start Guide](./quick-start.md) for your first project
- Join our [Discord community](https://discord.gg/accessibledn) for help and updates
- Star us on [GitHub](https://github.com/accessibledn/accessibledn) ⭐

## Troubleshooting

Running into issues? We've got you covered:

1. **Permission errors?** Try running the install command with `sudo`
2. **Version conflicts?** Clear your npm cache: `npm cache clean --force`
3. **Still stuck?** Drop by our [Discord](https://discord.gg/accessibledn) - we're always happy to help!

## Contributing

Love AccessibleDN? We'd love your help! Check out our [Contributing Guide](./CONTRIBUTING.md) to get started.

---

Need help? [Open an issue](https://github.com/accessibledn/accessibledn/issues) or reach out to our team at support@accessibledn.com 📧