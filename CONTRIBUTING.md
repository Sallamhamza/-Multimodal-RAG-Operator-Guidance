# Contributing to Multimodal RAG Operator Guidance

Thank you for your interest in contributing! This document provides guidelines for contributing to the project.

## Ways to Contribute

- 🐛 Report bugs and issues
- 💡 Suggest new features or improvements
- 📝 Improve documentation
- 🔧 Submit bug fixes or feature implementations
- 🎯 Add support for new document types or data sources
- 🧪 Improve test coverage
- 🎨 Enhance the UI/UX

## Getting Started

1. **Fork the repository**
2. **Clone your fork**:
   ```bash
   git clone https://github.com/yourusername/Multimodal-RAG-Operator-Guidance.git
   cd Multimodal-RAG-Operator-Guidance
   ```
3. **Create a new branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```
4. **Make your changes**
5. **Test your changes thoroughly**
6. **Commit with clear messages**:
   ```bash
   git commit -m "Add: brief description of changes"
   ```
7. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```
8. **Submit a pull request**

## Development Setup

### Using Docker (Recommended)

```bash
# Build the development environment
docker compose build

# Start the services
docker compose up

# Access Jupyter for development
# http://localhost:8888
```

### Local Development

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements_openai.txt

# Install development tools
pip install pytest black flake8 mypy

# Run the Chainlit app
chainlit run app.py -w
```

## Code Style

### Python

- Follow **PEP 8** guidelines
- Use meaningful variable and function names
- Add docstrings to all functions and classes
- Keep functions focused and concise
- Add type hints where appropriate

#### Formatting

Use `black` for code formatting:

```bash
black app.py rag_backend.py main.py
```

#### Linting

Use `flake8` for linting:

```bash
flake8 app.py rag_backend.py main.py --max-line-length=100
```

### Documentation

- Update README.md for major changes
- Add docstrings in Google style format
- Include usage examples in docstrings
- Update relevant documentation in `docs/`

#### Example Docstring

```python
def answer_query(query: str, machine_name: str) -> dict:
    """
    Process operator query and return structured guidance.

    Args:
        query: Operator's question or problem description
        machine_name: Target machine identifier (e.g., 'SIF-400')

    Returns:
        Dictionary containing:
            - query: Original query
            - steps: List of instruction steps
            - images_used: List of referenced images

    Raises:
        ValueError: If machine_name is not configured
        OpenAIError: If LLM API call fails

    Example:
        >>> result = answer_query("How to reset E-302?", "SIF-400")
        >>> print(result['steps'][0]['title'])
        'Identify the Error Source'
    """
    pass
```

## Project Structure Guidelines

### Adding New Modules

When adding new Python modules:

1. Place core logic in the root directory or create a `src/` package
2. Add corresponding tests in `tests/`
3. Update `requirements_openai.txt` if new dependencies are needed
4. Document the module in `docs/`

### Adding New Templates

When adding Jinja2 templates:

1. Place in `templates/` directory
2. Follow existing naming conventions
3. Document template variables in comments
4. Provide example usage

### Adding New Configurations

When adding configuration options:

1. Add to `.env.template` with description
2. Document in README.md configuration section
3. Provide sensible defaults
4. Validate configuration on startup

## Testing

### Manual Testing

1. Test with sample manuals in `artifacts/manuals/`
2. Verify image extraction and deduplication
3. Test multiple query types:
   - Troubleshooting questions
   - Procedure requests
   - Component identification
4. Check Chainlit UI rendering
5. Verify hot reload functionality

### Automated Testing (Future)

```bash
# Run all tests
pytest tests/

# Run with coverage
pytest --cov=. tests/

# Generate coverage report
pytest --cov=. --cov-report=html tests/
```

## Commit Messages

Use clear, descriptive commit messages following this format:

- `Add: new feature or file`
- `Update: changes to existing feature`
- `Fix: bug fixes`
- `Docs: documentation changes`
- `Test: test additions or changes`
- `Refactor: code refactoring`
- `Style: formatting changes`
- `Chore: maintenance tasks`

### Good Examples

```bash
git commit -m "Add: support for DOCX file format in ingestion"
git commit -m "Fix: image deduplication failing on large PDFs"
git commit -m "Update: improve prompt template for safety procedures"
git commit -m "Docs: add troubleshooting guide for GPU setup"
```

### Bad Examples

```bash
git commit -m "fix stuff"
git commit -m "updates"
git commit -m "wip"
```

## Pull Request Process

### Before Submitting

1. ✅ Test your changes locally
2. ✅ Update documentation
3. ✅ Add/update tests if applicable
4. ✅ Run linters and formatters
5. ✅ Update CHANGELOG if applicable
6. ✅ Ensure no merge conflicts

### PR Description Template

```markdown
## Description
Brief description of what this PR does.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Changes Made
- Bullet point list of changes

## Testing
Describe testing performed:
- [ ] Manual testing
- [ ] Added unit tests
- [ ] Tested with Docker
- [ ] Tested locally

## Screenshots (if applicable)
Add screenshots of UI changes

## Related Issues
Closes #issue_number
```

### Review Process

1. Maintainers will review your PR
2. Address feedback promptly
3. Keep the discussion constructive
4. Be patient - reviews may take time

## Feature Requests

### Before Requesting

1. Check existing issues and discussions
2. Ensure it aligns with project goals
3. Consider implementation complexity

### Submitting Feature Requests

Use the feature request template:

```markdown
## Feature Description
Clear description of the proposed feature

## Problem it Solves
What problem does this address?

## Proposed Solution
How should it work?

## Alternatives Considered
What other approaches did you consider?

## Additional Context
Any other relevant information
```

## Bug Reports

### Before Reporting

1. Check existing issues
2. Verify it's reproducible
3. Test with latest version

### Bug Report Template

```markdown
## Bug Description
Clear description of the bug

## Steps to Reproduce
1. Step one
2. Step two
3. Expected result
4. Actual result

## Environment
- OS: [e.g., Ubuntu 22.04]
- Docker version: [e.g., 24.0.0]
- Python version: [e.g., 3.10]
- DEVICE: [cpu/cuda11/cuda12]

## Logs
Paste relevant error logs

## Additional Context
Screenshots, configuration details, etc.
```

## Code of Conduct

### Our Standards

- ✅ Be respectful and inclusive
- ✅ Welcome newcomers and help them learn
- ✅ Focus on constructive feedback
- ✅ Respect differing opinions and experiences
- ✅ Gracefully accept constructive criticism

### Unacceptable Behavior

- ❌ Harassment or discriminatory language
- ❌ Trolling or insulting comments
- ❌ Personal or political attacks
- ❌ Publishing private information
- ❌ Unprofessional conduct

## Questions?

Feel free to:
- Open an issue for clarification
- Join discussions in existing issues
- Reach out to maintainers

## Recognition

Contributors will be recognized in:
- README.md acknowledgments
- Release notes
- Project documentation

Thank you for contributing to making industrial operations safer and more efficient! 🏭🤖
