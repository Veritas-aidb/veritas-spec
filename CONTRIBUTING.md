# Contributing to VERITAS

Thank you for your interest in contributing to VERITAS. This document provides guidelines for contributing to this repository.

## How to Contribute

### Reporting Issues

- Use GitHub Issues for bug reports, feature requests, and questions
- Search existing issues before creating a new one
- Include clear descriptions and reproduction steps where applicable

### Submitting Changes

1. Fork the repository
2. Create a feature branch from `dev`: `git checkout -b feature/your-feature-name`
3. Make your changes following the guidelines below
4. Commit with conventional format: `type: short description` (e.g., `feat:`, `fix:`, `docs:`, `refactor:`)
5. Push to your fork and open a Pull Request against `dev`

### Branch Strategy

- `main` — production-ready, stable
- `dev` — active development (default target for PRs)
- `feature/*` — short-lived feature branches

### Types of Contributions

#### Architecture Feedback (RFCs)

We value architecture feedback. To propose changes:

1. Create a new file in `rfcs/` following the naming convention: `NNNN-short-title.md`
2. Use the RFC template (see `rfcs/0001-architecture-overview.md` for reference)
3. Submit a PR for discussion

#### Architectural Decision Records (ADRs)

Document significant design decisions:

1. Create a new file in `adrs/` following: `NNNN-short-title.md`
2. Include context, decision, consequences, and alternatives considered
3. Submit a PR for review

#### Documentation

- Fix typos, clarify explanations, add examples
- Follow Markdown best practices
- Keep diagrams up to date with any architecture changes

#### Diagram Contributions

- Source diagrams are in draw.io XML format
- Export PNG at high resolution (2x minimum) when updating diagrams
- Validate XML structure before committing

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold this code.

## Review Process

- All PRs require at least one reviewer approval
- Architecture changes require discussion via RFC first
- Maintainers may request changes or provide feedback

## Communication

- **GitHub Issues**: Bug reports, feature requests
- **GitHub Discussions**: General questions, ideas
- **LinkedIn**: [Sage Khan](https://www.linkedin.com/in/sagekhan)

## License

By contributing, you agree that your contributions will be licensed under the Apache 2.0 License.
