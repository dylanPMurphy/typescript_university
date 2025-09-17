# NPM and Package Management

This section covers package management with NPM, Yarn, and pnpm, including TypeScript-specific configurations and best practices.

## Table of Contents

1. [Package Managers Overview](#package-managers-overview)
2. [NPM Fundamentals](#npm-fundamentals)
3. [Package.json Configuration](#packagejson-configuration)
4. [TypeScript Package Management](#typescript-package-management)
5. [Workspaces and Monorepos](#workspaces-and-monorepos)
6. [Security and Best Practices](#security-and-best-practices)
7. [Publishing Packages](#publishing-packages)

## Package Managers Overview

### NPM (Node Package Manager)

NPM is the default package manager for Node.js and comes bundled with Node.js installations.

```bash
# Check NPM version
npm --version

# Initialize a new project
npm init

# Initialize with default values
npm init -y

# Install a package
npm install package-name

# Install as development dependency
npm install --save-dev package-name

# Install globally
npm install -g package-name

# Update packages
npm update

# Check for outdated packages
npm outdated
```

### Yarn

Yarn is a fast, reliable, and secure package manager that provides better performance and features than NPM.

```bash
# Install Yarn globally
npm install -g yarn

# Initialize a new project
yarn init

# Install dependencies
yarn install

# Add a package
yarn add package-name

# Add as development dependency
yarn add -D package-name

# Add globally
yarn global add package-name

# Update packages
yarn upgrade

# Check for outdated packages
yarn outdated
```

### pnpm

pnpm is a fast, disk space efficient package manager that uses hard links and symlinks to save disk space.

```bash
# Install pnpm globally
npm install -g pnpm

# Initialize a new project
pnpm init

# Install dependencies
pnpm install

# Add a package
pnpm add package-name

# Add as development dependency
pnpm add -D package-name

# Add globally
pnpm add -g package-name

# Update packages
pnpm update

# Check for outdated packages
pnpm outdated
```

## NPM Fundamentals

### Package Installation

```bash
# Install latest version
npm install lodash

# Install specific version
npm install lodash@4.17.21

# Install version range
npm install lodash@^4.17.0

# Install exact version
npm install lodash@4.17.21 --save-exact

# Install from GitHub
npm install user/repo#branch

# Install from tarball
npm install https://example.com/package.tgz

# Install from local directory
npm install ./local-package
```

### Version Ranges

```json
{
  "dependencies": {
    "lodash": "^4.17.21",     // Compatible with 4.17.21, < 5.0.0
    "react": "~18.2.0",       // Compatible with 18.2.x
    "typescript": "4.9.5",    // Exact version
    "express": "*",            // Any version
    "axios": ">=1.0.0 <2.0.0" // Range
  }
}
```

### Scripts

```json
{
  "scripts": {
    "start": "node dist/index.js",
    "dev": "ts-node src/index.ts",
    "build": "tsc",
    "test": "jest",
    "test:watch": "jest --watch",
    "lint": "eslint src/**/*.ts",
    "lint:fix": "eslint src/**/*.ts --fix",
    "format": "prettier --write src/**/*.ts",
    "type-check": "tsc --noEmit",
    "clean": "rimraf dist",
    "prebuild": "npm run clean",
    "postbuild": "npm run type-check"
  }
}
```

## Package.json Configuration

### Basic Configuration

```json
{
  "name": "my-typescript-project",
  "version": "1.0.0",
  "description": "A TypeScript project example",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "files": [
    "dist/**/*",
    "README.md",
    "LICENSE"
  ],
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "keywords": [
    "typescript",
    "node",
    "example"
  ],
  "author": "Your Name <your.email@example.com>",
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "https://github.com/username/repo.git"
  },
  "bugs": {
    "url": "https://github.com/username/repo/issues"
  },
  "homepage": "https://github.com/username/repo#readme"
}
```

### Dependencies Management

```json
{
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "helmet": "^7.0.0"
  },
  "devDependencies": {
    "@types/express": "^4.17.17",
    "@types/cors": "^2.8.13",
    "@types/node": "^20.4.2",
    "typescript": "^5.1.6",
    "ts-node": "^10.9.1",
    "nodemon": "^3.0.1",
    "jest": "^29.6.2",
    "@types/jest": "^29.5.3",
    "eslint": "^8.45.0",
    "@typescript-eslint/eslint-plugin": "^6.2.0",
    "@typescript-eslint/parser": "^6.2.0",
    "prettier": "^3.0.0"
  },
  "peerDependencies": {
    "react": ">=16.8.0",
    "react-dom": ">=16.8.0"
  },
  "optionalDependencies": {
    "fsevents": "^2.3.2"
  }
}
```

### TypeScript Configuration

```json
{
  "name": "my-typescript-package",
  "version": "1.0.0",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "type": "module",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs",
      "types": "./dist/index.d.ts"
    },
    "./package.json": "./package.json"
  },
  "files": [
    "dist/**/*",
    "README.md"
  ],
  "engines": {
    "node": ">=16.0.0",
    "npm": ">=8.0.0"
  },
  "publishConfig": {
    "access": "public",
    "registry": "https://registry.npmjs.org/"
  }
}
```

## TypeScript Package Management

### TypeScript Dependencies

```json
{
  "devDependencies": {
    "typescript": "^5.1.6",
    "@types/node": "^20.4.2",
    "@types/express": "^4.17.17",
    "@types/jest": "^29.5.3",
    "@types/lodash": "^4.14.195",
    "ts-node": "^10.9.1",
    "ts-node-dev": "^2.0.0",
    "tsc-watch": "^5.0.3"
  }
}
```

### TypeScript Configuration Files

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "node",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "resolveJsonModule": true,
    "allowSyntheticDefaultImports": true
  },
  "include": [
    "src/**/*"
  ],
  "exclude": [
    "node_modules",
    "dist",
    "**/*.test.ts",
    "**/*.spec.ts"
  ]
}
```

### TypeScript Package Scripts

```json
{
  "scripts": {
    "build": "tsc",
    "build:watch": "tsc --watch",
    "build:prod": "tsc --project tsconfig.prod.json",
    "dev": "ts-node src/index.ts",
    "dev:watch": "ts-node-dev --respawn --transpile-only src/index.ts",
    "type-check": "tsc --noEmit",
    "type-check:watch": "tsc --noEmit --watch",
    "clean": "rimraf dist",
    "prebuild": "npm run clean",
    "postbuild": "npm run type-check"
  }
}
```

## Workspaces and Monorepos

### NPM Workspaces

```json
// package.json (root)
{
  "name": "my-monorepo",
  "version": "1.0.0",
  "private": true,
  "workspaces": [
    "packages/*",
    "apps/*"
  ],
  "scripts": {
    "build": "npm run build --workspaces",
    "test": "npm run test --workspaces",
    "lint": "npm run lint --workspaces"
  }
}
```

### Yarn Workspaces

```json
// package.json (root)
{
  "name": "my-monorepo",
  "version": "1.0.0",
  "private": true,
  "workspaces": [
    "packages/*",
    "apps/*"
  ],
  "scripts": {
    "build": "yarn workspaces run build",
    "test": "yarn workspaces run test",
    "lint": "yarn workspaces run lint"
  }
}
```

### pnpm Workspaces

```yaml
# pnpm-workspace.yaml
packages:
  - 'packages/*'
  - 'apps/*'
```

```json
// package.json (root)
{
  "name": "my-monorepo",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "build": "pnpm -r run build",
    "test": "pnpm -r run test",
    "lint": "pnpm -r run lint"
  }
}
```

### Monorepo Structure

```
my-monorepo/
├── package.json
├── pnpm-workspace.yaml
├── packages/
│   ├── shared/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   ├── ui/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   └── utils/
│       ├── package.json
│       ├── tsconfig.json
│       └── src/
├── apps/
│   ├── web/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   └── api/
│       ├── package.json
│       ├── tsconfig.json
│       └── src/
└── tools/
    ├── build/
    ├── lint/
    └── test/
```

## Security and Best Practices

### Security Audit

```bash
# NPM audit
npm audit
npm audit fix
npm audit fix --force

# Yarn audit
yarn audit
yarn audit --fix

# pnpm audit
pnpm audit
pnpm audit --fix
```

### Package Lock Files

```bash
# NPM
npm install --package-lock-only
npm ci

# Yarn
yarn install --frozen-lockfile

# pnpm
pnpm install --frozen-lockfile
```

### Dependency Management

```json
{
  "dependencies": {
    "lodash": "^4.17.21"
  },
  "devDependencies": {
    "@types/lodash": "^4.14.195"
  },
  "overrides": {
    "lodash": "^4.17.21"
  },
  "resolutions": {
    "lodash": "^4.17.21"
  }
}
```

### Security Best Practices

1. **Use exact versions** for critical dependencies
2. **Regularly update** dependencies
3. **Use security tools** like `npm audit` and `yarn audit`
4. **Pin dependency versions** in lock files
5. **Use private registries** for sensitive packages
6. **Implement dependency scanning** in CI/CD
7. **Use package signing** for critical packages

## Publishing Packages

### Preparing for Publication

```json
{
  "name": "@scope/package-name",
  "version": "1.0.0",
  "description": "Package description",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "files": [
    "dist/**/*",
    "README.md",
    "LICENSE"
  ],
  "keywords": [
    "typescript",
    "package"
  ],
  "author": "Your Name",
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "https://github.com/username/repo.git"
  },
  "publishConfig": {
    "access": "public"
  }
}
```

### Publishing Process

```bash
# Login to NPM
npm login

# Check package before publishing
npm pack

# Publish package
npm publish

# Publish to specific registry
npm publish --registry https://registry.npmjs.org/

# Publish with specific tag
npm publish --tag beta

# Update package version
npm version patch
npm version minor
npm version major

# Publish with new version
npm publish
```

### TypeScript Package Publishing

```json
{
  "name": "@scope/typescript-package",
  "version": "1.0.0",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "type": "module",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs",
      "types": "./dist/index.d.ts"
    }
  },
  "files": [
    "dist/**/*",
    "README.md"
  ],
  "scripts": {
    "build": "tsc",
    "prepublishOnly": "npm run build"
  }
}
```

### Package Versioning

```bash
# Semantic versioning
npm version patch   # 1.0.0 -> 1.0.1
npm version minor   # 1.0.0 -> 1.1.0
npm version major   # 1.0.0 -> 2.0.0

# Pre-release versions
npm version prerelease --preid=beta  # 1.0.0 -> 1.0.1-beta.0
npm version prerelease --preid=alpha # 1.0.0 -> 1.0.1-alpha.0
```

## Exercises

1. **Create a TypeScript Package**: Build a reusable TypeScript package with proper configuration.

2. **Set up a Monorepo**: Create a monorepo with multiple packages and shared dependencies.

3. **Implement CI/CD**: Set up automated testing and publishing for your packages.

4. **Create a CLI Tool**: Build a command-line tool using TypeScript and publish it to NPM.

5. **Optimize Bundle Size**: Implement tree shaking and bundle optimization for your packages.

## Best Practices

1. **Use semantic versioning** for package versions
2. **Keep dependencies up to date** regularly
3. **Use lock files** for reproducible builds
4. **Implement proper TypeScript configuration** for packages
5. **Use workspaces** for monorepos
6. **Implement security scanning** in CI/CD
7. **Document packages** with clear README files
8. **Use proper file inclusion** in package.json
9. **Implement proper exports** for modern module systems
10. **Use proper licensing** for open source packages

## Resources

- [NPM Documentation](https://docs.npmjs.com/)
- [Yarn Documentation](https://yarnpkg.com/docs)
- [pnpm Documentation](https://pnpm.io/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/declaration-files/publishing.html)
- [Semantic Versioning](https://semver.org/)


---

## 🎓 Lesson

For a detailed, graduate-level lesson on the Ecosystem's Foundation - Package Management, please see the [**The Ecosystem's Foundation - Package Management Lesson**](./LESSON.md).
