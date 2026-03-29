# Project Folder Structure Analysis

## Purpose

Use this prompt to understand and review the organization of Flutter project files and directories.

## Instructions for AI

1. Analyze the lib/ folder structure
2. Identify the architecture pattern from folders
3. Review naming conventions
4. Check for feature-based vs layer-based organization
5. Identify shared vs feature-specific code
6. Review test organization
7. Check asset organization
8. Verify proper separation of concerns
9. Suggest improvements for scalability

## User Input Format

- Current folder structure concerns:
- Team size:
- Scalability requirements:

## Example Usage

**Request:** "Is my Flutter project structure scalable for a large team?"

**AI Response:**

### Current Structure Analysis

Your structure follows Clean Architecture:
```
lib/
├── core/           # Shared utilities ✓
├── data/          # Data layer ✓
├── domain/        # Business logic ✓
└── presentation/  # UI ✓
```

### Recommendations

1. **Feature-based organization** for large teams:
   ```
   lib/features/auth/
   lib/features/profile/
   lib/features/products/
   ```

2. **Benefits**:
   - Easier code ownership
   - Better modularity
   - Faster builds
