# Contributing to Aether

Thank you for your interest in contributing to Aether! This guide will help you get started.

## Code of Conduct

- Be respectful and inclusive
- Welcome newcomers
- Focus on constructive feedback
- Respect different viewpoints

## How to Contribute

### Reporting Bugs

1. Check if the bug has already been reported
2. Create a new issue with:
   - Clear title and description
   - Steps to reproduce
   - Expected vs actual behavior
   - Environment details
   - Screenshots (if applicable)

### Suggesting Features

1. Check existing issues and roadmap
2. Create a feature request issue with:
   - Clear description
   - Use case and benefits
   - Proposed implementation (if any)

### Contributing Code

1. **Fork the repository**
2. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes**
4. **Write tests** for new functionality
5. **Update documentation** as needed
6. **Commit your changes**:
   ```bash
   git commit -m "feat: add new feature"
   ```
7. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```
8. **Create a Pull Request**

## Development Setup

See [[Development-Guide]] for detailed setup instructions.

## Coding Standards

### Python

- Follow PEP 8
- Use type hints
- Maximum line length: 100 characters
- Use `ruff` for linting and formatting

### TypeScript/JavaScript

- Follow Airbnb style guide
- Use TypeScript for type safety
- Use ESLint for linting

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `style:` Code style changes
- `refactor:` Code refactoring
- `test:` Adding tests
- `chore:` Maintenance tasks

Example:
```
feat: add user authentication endpoint

- Implement OAuth2 authentication
- Add JWT token validation
- Update API documentation
```

## Pull Request Process

1. **Update documentation** if needed
2. **Add tests** for new features
3. **Ensure all tests pass**: `make test`
4. **Ensure linting passes**: `make lint`
5. **Update CHANGELOG.md** (if applicable)
6. **Request review** from maintainers

### PR Checklist

- [ ] Code follows style guidelines
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] All tests pass
- [ ] Linting passes
- [ ] No merge conflicts

## Testing

### Writing Tests

- Write tests for all new features
- Aim for >80% code coverage
- Include both unit and integration tests

### Running Tests

```bash
# Backend tests
cd services/ingestion-api
pytest

# Frontend tests
cd services/web-dashboard
npm test

# All tests
make test
```

## Documentation

### Code Documentation

- Add docstrings to functions and classes
- Include type hints
- Document complex logic

### User Documentation

- Update user guides for new features
- Add examples where helpful
- Keep documentation current

## Review Process

1. Maintainers will review your PR
2. Address any feedback
3. Once approved, your PR will be merged
4. Thank you for contributing!

## Questions?

- Open an issue for questions
- Check [[FAQ]] for common questions
- Review existing documentation

---

**Related Pages**: [[Development-Guide]], [[Getting-Started]]

