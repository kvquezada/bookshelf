# CLAUDE.md - AI Assistant Guide for Bookshelf

## Project Overview

This is "Bookshelf" - an educational React application from [EpicReact.Dev](https://epicreact.dev) by Kent C. Dodds. It's a comprehensive workshop project for learning advanced React patterns through building a book tracking application.

**Live Demo**: https://bookshelf.lol

## Tech Stack

- **Frontend**: React 18.2.0 (Create React App via react-scripts 5.0.1)
- **Styling**: Emotion (`@emotion/core`, `@emotion/styled`)
- **Routing**: React Router DOM 6.3.0
- **Data Fetching**: React Query 2.1.1 (legacy version)
- **API Mocking**: Mock Service Worker (MSW) 0.42.1
- **UI Components**: Reach UI (`@reach/dialog`, `@reach/tabs`, etc.)
- **Testing**: Jest 27, Testing Library, Cypress 10
- **Node**: >=16, npm >=8.16.0

## Project Structure

```
bookshelf/
├── src/
│   ├── index.js              # Entry point with AppProviders
│   ├── app.js                # Main App with auth-based code splitting
│   ├── bootstrap.js          # App bootstrap logic
│   ├── auth-provider.js      # Authentication utilities
│   ├── authenticated-app.js  # Main app for logged-in users
│   ├── unauthenticated-app.js # Login/Register screens
│   ├── components/           # Reusable UI components
│   │   ├── lib.js           # Core styled components (Button, Input, etc.)
│   │   ├── modal.js         # Modal dialog component
│   │   ├── rating.js        # Star rating component
│   │   └── __tests__/       # Component unit tests
│   ├── context/
│   │   ├── index.js         # AppProviders wrapper
│   │   └── auth-context.js  # Authentication context and hooks
│   ├── screens/             # Page components
│   │   ├── discover.js      # Book discovery
│   │   ├── reading-list.js  # Current reading list
│   │   ├── finished.js      # Completed books
│   │   └── book.js          # Single book details
│   ├── utils/               # Utility functions and custom hooks
│   │   ├── hooks.js         # Custom React hooks (useAsync, etc.)
│   │   ├── api-client.js    # HTTP client wrapper
│   │   ├── books.js         # Book-related utilities
│   │   └── __tests__/       # Utility tests
│   ├── styles/
│   │   ├── colors.js        # Color palette constants
│   │   ├── media-queries.js # Responsive breakpoints
│   │   └── global.css       # Global styles
│   ├── test/                # Test utilities
│   │   ├── app-test-utils.js # Custom render with auth support
│   │   ├── generate.js      # Test data factories
│   │   ├── server/          # MSW server setup
│   │   └── data/            # In-memory test database
│   └── dev-tools/           # Development utilities
├── cypress/                 # E2E tests
│   └── e2e/                 # Cypress test specs
├── public/                  # Static assets
├── scripts/                 # Build and setup scripts
└── .github/workflows/       # CI configuration
```

## Development Commands

```bash
# Start development server
npm start

# Run tests in watch mode (local development)
npm test

# Run tests with coverage (CI)
npm run test:coverage

# End-to-end testing
npm run test:e2e        # Opens Cypress in interactive mode
npm run test:e2e:run    # Runs Cypress headlessly

# Code quality
npm run lint            # Run ESLint
npm run format          # Run Prettier

# Build
npm run build           # Production build

# Validation (runs lint, tests, and build)
npm run validate
```

## Code Conventions

### JavaScript/React Style

- **No semicolons** (enforced by Prettier)
- **Single quotes** for strings
- **No bracket spacing**: `{foo}` not `{ foo }`
- **Trailing commas** in multiline
- **Arrow parens**: avoid when possible `x => x` not `(x) => x`
- **Print width**: 80 characters
- **Imports**: Use absolute imports from `src/` directory (configured in jsconfig.json)

```javascript
// Correct import style
import {useAuth} from 'context/auth-context'
import * as colors from 'styles/colors'

// Correct function style
const handleClick = event => {
  doSomething()
}
```

### Emotion CSS-in-JS

The project uses Emotion with the jsx pragma:

```javascript
/** @jsx jsx */
import {jsx} from '@emotion/core'

// Inline styles with css prop
<div css={{color: colors.text, padding: '10px'}}>Content</div>

// Styled components
import styled from '@emotion/styled/macro'
const Button = styled.button({
  padding: '10px 15px',
  borderRadius: '3px',
})
```

### React Patterns

1. **Context with custom hooks**: Always create a custom hook for consuming context
```javascript
const AuthContext = React.createContext()
function useAuth() {
  const context = React.useContext(AuthContext)
  if (context === undefined) {
    throw new Error('useAuth must be used within AuthProvider')
  }
  return context
}
```

2. **Code splitting**: Lazy load authenticated/unauthenticated apps
3. **Error boundaries**: Use react-error-boundary for error handling
4. **useCallback for functions passed to context**: Memoize functions in providers

### Testing Conventions

1. **Test location**: `__tests__/` directories alongside source files
2. **Custom render**: Use `test/app-test-utils.js` for integration tests
3. **File naming**: Test files match source with `.js` extension in `__tests__/`
4. **Test utilities pattern**:

```javascript
import {render, screen, userEvent, waitForLoadingToFinish} from 'test/app-test-utils'

test('example test', async () => {
  await render(<Component />, {route: '/list'})
  await waitForLoadingToFinish()
  // assertions...
})
```

## Data Model

### User
```javascript
{
  id: string,
  username: string,
  token: string  // Added by auth system
}
```

### Book
```javascript
{
  id: string,
  title: string,
  author: string,
  coverImageUrl: string,
  pageCount: number,
  publisher: string,
  synopsis: string
}
```

### ListItem
```javascript
{
  id: string,
  bookId: string,
  ownerId: string,
  rating: number,        // -1 = no rating, 1-5 for rated
  notes: string,
  startDate: number,     // Date.now()
  finishDate: number,    // Date.now()
  book: Book             // Populated by backend
}
```

## API & Data Layer

The app uses Mock Service Worker (MSW) to intercept HTTP requests and provide a fake backend:

- **Server location**: `src/test/server/`
- **Handlers**: `src/test/server/server-handlers.js`
- **Data storage**: LocalStorage-based mock database in `src/test/data/`

Key API endpoints (mocked):
- `POST /login` - User authentication
- `POST /register` - User registration
- `GET /bootstrap` - Initial app data (user + list items)
- `GET /books` - Search/list books
- `GET /book/:id` - Single book details
- `GET/POST/PUT/DELETE /list-items` - CRUD for reading list

## Workshop Structure

This is a workshop project with exercises in separate branches:
- `exercises/01-bootstrap`
- `exercises/02-styles`
- `exercises/03-data-fetching`
- ... up to `exercises/14-e2e-testing`

**Important**: Exercise branches are single commits off main and cannot accept PRs directly. Use `node go` to navigate exercises.

## Common Tasks for AI Assistants

### Adding a New Component
1. Create in `src/components/`
2. Follow Emotion styling pattern with jsx pragma
3. Export from module
4. Add tests in `src/components/__tests__/`

### Adding a New Screen/Route
1. Create screen in `src/screens/`
2. Add route in `src/authenticated-app.js` AppRoutes
3. Add navigation link in Nav component if needed

### Adding a New Hook
1. Create in `src/utils/hooks.js` or new file in `src/utils/`
2. Follow existing patterns (useAuth, useAsync, etc.)
3. Add tests in `src/utils/__tests__/`

### Modifying API Behavior
1. Update handlers in `src/test/server/server-handlers.js`
2. Update data models in `src/test/data/` if needed
3. Ensure MSW configuration matches new endpoints

## CI/CD

GitHub Actions runs on push/PR to main:
- Tests on Ubuntu, Windows, macOS
- Node 18
- Runs `npm run setup` (which runs validate)

## Important Notes

1. **React Query version**: Uses legacy 2.1.1, not modern @tanstack/react-query
2. **Workshop focus**: Code may include intentional simplifications for teaching
3. **Exercise files**: Ignore files ending in `.exercise.js`, `.final.js`, `extra-*.js`
4. **Database reset**: Use `window.__bookshelf.purgeUsers()` and `window.__bookshelf.purgeListItems()` in browser console
5. **Pre-push hook**: Runs validation script via Husky

## Quick Reference

- **Start dev**: `npm start` (opens http://localhost:3000)
- **Run tests**: `npm test`
- **Format code**: `npm run format`
- **Check everything**: `npm run validate`
- **Production build**: `npm run build`
