# Node.js Prompt Loader

## Purpose

This document provides the system for loading, caching, and managing the Node.js AI prompt library.

## Loading Mechanisms

### 1. Direct File Loading

Prompts are stored as markdown files organized by category:

```
node-ai-dev-system/
└── prompt-library/
    ├── 01-project-context-analysis/
    │   └── *.md
    ├── 02-architecture-design/
    │   └── *.md
    └── ... (other categories)
```

### 2. Category-Based Loading

```javascript
const fs = require('fs');
const path = require('path');

class PromptLoader {
  loadCategoryPrompts(category) {
    const dir = path.join(__dirname, '../prompt-library', category);
    const files = fs.readdirSync(dir);
    return files.map(file => ({
      name: file.replace('.md', ''),
      content: fs.readFileSync(path.join(dir, file), 'utf-8')
    }));
  }
}
```

### 3. Search-Based Loading

```javascript
class PromptSearch {
  search(query) {
    // Search across all prompt files
    // Return matching prompts with relevance score
  }
}
```

## Caching Strategy

### 1. In-Memory Cache

```javascript
class PromptCache {
  constructor() {
    this.cache = new Map();
  }
  
  get(key) {
    return this.cache.get(key);
  }
  
  set(key, value) {
    this.cache.set(key, value);
  }
  
  clear() {
    this.cache.clear();
  }
}
```

### 2. Cache Invalidation

- Time-based: Refresh every 24 hours
- Manual: Allow explicit cache clear

## Organization System

### Category Mapping

| Category ID | Category Name | Use Case |
|-------------|---------------|----------|
| 01 | project-context-analysis | Understanding codebase |
| 02 | architecture-design | Planning features |
| 03 | development-implementation | Building features |
| 04 | system-extensions | Advanced functionality |
| 05 | refactoring-improvements | Code improvement |
| 06 | feature-suggestions | Finding improvements |
| 07 | testing-validation | Test coverage |
| 08 | debugging-errors | Bug fixing |
| 09 | performance-optimization | Speed improvement |
| 10 | security-review | Security audit |
| 11 | package-dependency | Package management |
| 12 | deployment-devops | Production deployment |
| 13 | monitoring-maintenance | Production monitoring |
| 14 | error-paste-diagnosis | Error analysis |

## Usage Examples

### Load Specific Prompt

```javascript
const loader = new PromptLoader();
const prompt = loader.load('14-error-paste-diagnosis', 'error-message-diagnosis.md');
```

### Load Category

```javascript
const prompts = loader.loadCategoryPrompts('03-development-implementation');
```

### Search and Load

```javascript
const search = new PromptSearch();
const results = search.search('database optimization');
```
