# Contributing to AccessibleDN

Hey there! First off, thanks for taking the time to contribute to AccessibleDN. We're stoked that you're interested in helping make our CDN platform even better!

## Quick Links

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Submitting Changes](#submitting-changes)
- [Need Help?](#need-help)

## Code of Conduct

Let's keep things awesome! We want AccessibleDN to be a welcoming space for everyone. By participating, you're agreeing to our [Code of Conduct](./CODE_OF_CONDUCT.md). TL;DR: Be kind, respect others, and help us maintain a positive community.

## Getting Started

### First Time Contributing?

No worries! We were all beginners once. Here are some friendly ways to start:

- **Fix a typo**: Found a typo in our docs? That's a perfect first PR!
- **Improve documentation**: Clear docs make everyone's life easier
- **Report bugs**: Even if you can't fix it, reporting helps
- **Answer questions**: Help others in our Discord community

### Setting Up Your Dev Environment

1. Fork the repo (click the Fork button at the top right)
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/accessibledn.git
   cd accessibledn
   ```
3. Set up your environment:
   ```bash
   # Install dependencies
   yarn install

   # Set up pre-commit hooks
   yarn prepare

   # Create a new branch for your work
   git checkout -b fix/your-feature-name
   ```

## Development Workflow

### Local Development

```bash
# Start the development server
yarn dev

# Run tests
yarn test

# Lint your code
yarn lint
```

### Writing Code

We use:
- **TypeScript** for type safety
- **ESLint** for code style
- **Prettier** for formatting
- **Jest** for testing

> 💡 **Pro tip**: Install the ESLint and Prettier extensions for your editor. They'll make your life way easier!

### Testing Your Changes

Please add tests for any new features. We aim for at least 80% coverage.

```bash
# Run tests in watch mode
yarn test -- --watch

# Check coverage
yarn test:coverage
```

## Submitting Changes

1. **Update Documentation**
   - Add JSDoc comments for new functions
   - Update README if needed
   - Add to CHANGELOG.md under "Unreleased"

2. **Commit Your Changes**
   We follow conventional commits. Examples:
   ```bash
   feat: add dark mode support
   fix: resolve memory leak in CDN cache
   docs: clarify installation steps
   test: add unit tests for cache module
   ```

3. **Push & Create a PR**
   ```bash
   git push origin your-branch-name
   ```
   Then head to GitHub and create a Pull Request.

### PR Guidelines

- Keep it focused - one feature/fix per PR
- Include tests
- Update docs
- Add a clear description
- Link related issues

## Need Help?

We're a friendly bunch! Here's how to get help:

- 💬 Join our [Discord](https://discord.gg/accessibledn)
- 📝 Check our [Documentation](https://github.com/accessibledn/accessibledn/wiki)
- 🤔 Ask in our [GitHub Discussions](https://github.com/accessibledn/accessibledn/discussions)

## Recognition

Contributors are our heroes! 🦸‍♀️🦸‍♂️
- Your name gets added to our [Contributors](./CONTRIBUTORS.md) page
- Regular contributors might get maintainer status
- We highlight significant contributions in our release notes

---

Thanks again for contributing to AccessibleDN! Your efforts help make the web more accessible for everyone. 🌟
