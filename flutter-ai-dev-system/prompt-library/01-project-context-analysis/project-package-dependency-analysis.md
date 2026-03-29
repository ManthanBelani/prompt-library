# Project Package Dependency Analysis

## Purpose

Use this prompt to analyze and review the dependencies in a Flutter project's pubspec.yaml.

## Instructions for AI

1. Review pubspec.yaml dependencies
2. Identify outdated packages
3. Check for version conflicts
4. Analyze security vulnerabilities
5. Review package popularity and maintenance
6. Check for redundant dependencies
7. Suggest optimization opportunities

## User Input Format

- Specific dependencies of concern:
- Update requirements:
- Issues observed:

## Example Usage

**Request:** "What packages in my pubspec.yaml are outdated?"

**AI Response:**

### Outdated Packages

| Package | Current | Latest | Priority |
|---------|---------|--------|----------|
| provider | 6.0.0 | 6.1.2 | High |
| dio | 4.9.0 | 5.0.0 | Medium |

### Recommendations

1. **Update provider** - Contains bug fixes
2. **Review dio 5.0** - Major version with breaking changes

### Command
```bash
flutter pub upgrade
```
