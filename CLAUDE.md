# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

@emilywaters/react-lib is a React component library built with TypeScript and CSS modules. It uses Vite for development and building, with comprehensive tooling for linting, formatting, and testing.

## Development Commands

- `npm run dev` - Start development mode with Vite
- `npm run build` - Build the library (TypeScript compilation + Vite build)
- `npm run preview` - Preview the built library
- `npm run lint` - Run ESLint checks
- `npm run lint:fix` - Fix ESLint issues automatically
- `npm run type-check` - Run TypeScript type checking without emitting files
- `npm run format` - Format code with Prettier
- `npm run format:check` - Check code formatting
- `npm run test` - Run tests with Vitest
- `npm run test:ui` - Run tests with Vitest UI
- `npm run coverage` - Generate test coverage report

## Architecture

### Component Structure
- Components are located in `src/components/`
- Each component should be in its own directory with:
  - `ComponentName.tsx` - Main component file
  - `ComponentName.module.css` - CSS module styles
  - `index.ts` - Export file
- All components are exported through `src/components/index.ts` and then `src/index.ts`

### CSS Modules Configuration
- CSS modules are configured in `vite.config.ts` with camelCase conversion
- Scoped class names use pattern: `[name]__[local]___[hash:base64:5]`
- Import styles as: `import styles from './Component.module.css'`
- Use styles as: `className={styles.myClassName}`

### TypeScript Configuration
- Strict mode enabled with comprehensive linting rules
- Library build outputs ES modules with TypeScript declarations
- CSS module types are declared in `vite-env.d.ts`

### Build Output
- Library builds to `dist/` directory
- Exports ES module format optimized for tree-shaking
- External dependencies: React and ReactDOM (peer dependencies)
- CSS is bundled but not code-split for library distribution