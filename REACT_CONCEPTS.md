# Major React Concepts Used in Ruleset Web Repository

Based on my analysis of the codebase, here are the major React concepts and patterns used:

## **1. React Hooks**
Extensive use of React hooks throughout the codebase:
- **useState**: Used extensively for managing local component state
- **useEffect**: Used for side effects, cleanup, and lifecycle management
- **useCallback**: Used to memoize callback functions to prevent unnecessary re-renders
- **useMemo**: Used to memoize expensive computations and context values
- **useRef**: Used for mutable references and DOM element access
- **useContext**: Used to consume context values throughout the application

## **2. Context API**
- **Custom Context Pattern**: The codebase uses a custom `createContext` helper (`support/createContext.tsx`) that creates typed contexts with null checks
- **Provider Components**: Multiple context providers are used:
  - `AuthProvider` - manages authentication state
  - `ConfirmationDialogProvider` - manages global dialog state
  - `RulesetContextProvider` - manages ruleset editor state
  - `RuleTreeContextProvider` - manages rule tree state
- **Nested Providers**: Multiple providers are nested in `index.tsx` (QueryClient → Chakra → DnD → Auth → ConfirmationDialog)

## **3. React Router v6**
- **BrowserRouter**: Used for client-side routing
- **Routes & Route**: Declarative routing with nested routes
- **Conditional Routes**: Routes are conditionally rendered based on authentication state
- **URL Parameters**: Dynamic route parameters (`:id`, `:ruleset_id`)

## **4. Custom Hooks**
- **Data Fetching Hooks**: Custom hooks like `useFetch`, `useFetchLazy`, `useFetchCore` for API calls with loading/error states
- **Auth Hooks**: `useAuth`, `useAuthFetch` for authentication
- **API Hooks**: `useFetchDatasets`, `useFetchRulesets`, `useCreateRule`, etc.
- **Business Logic Hooks**: `useRuleContext`, `useShowConfirmation`, `useNetworkError`

## **5. React Query (TanStack Query)**
- **QueryClient & QueryClientProvider**: Global query client setup
- **useQuery**: Used for data fetching with caching (`useFetchDatasets`, `useOneSchemaTokenDataset`)
- **Query Keys**: Array-based query keys for cache management (`['datasets', componentType]`)

## **6. Component Composition**
- **Render Props Pattern**: `ModalForm` accepts children as a function
- **Compound Components**: Components composed together (e.g., Modal components)
- **Higher-Order Components**: Not heavily used, but patterns exist
- **Controlled Components**: Form inputs controlled via state

## **7. Drag and Drop (react-dnd)**
- **DndProvider**: Wraps the application with HTML5Backend
- **useDrag**: Making elements draggable (`RuleSourceTray`)
- **useDrop**: Creating drop targets (`EmptyStateDropTarget`, `RuleConnectionHandle`)

## **8. State Management Patterns**
- **Local State**: `useState` for component-local state
- **Lifted State**: State lifted to parent components
- **Context for Global State**: Auth, dialogs, and editor state via Context
- **Refs for Mutable Values**: `useRef` for values that don't trigger re-renders

## **9. Form Handling**
- **Controlled Forms**: Forms controlled via React state
- **Form Validation**: Client-side validation with error states
- **Form Context**: `ModalForm` provides form context for nested components
- **Event Handling**: `onSubmit`, `onChange` handlers

## **10. Performance Optimization**
- **React.StrictMode**: Enabled in production
- **useMemo**: Memoizing expensive computations and context values
- **useCallback**: Memoizing callback functions
- **Stable References**: Refs used to avoid unnecessary re-renders

## **11. React 18 Features**
- **createRoot API**: Uses `ReactDOM.createRoot()` instead of `ReactDOM.render()`
- **Concurrent Features**: Compatible with React 18 patterns

## **12. Component Patterns**
- **Functional Components**: Entire codebase uses functional components
- **TypeScript**: Strong typing throughout
- **Props Destructuring**: Common pattern for prop handling
- **Conditional Rendering**: Ternary operators and logical AND for conditional UI

## **13. Third-Party React Libraries**
- **Chakra UI**: Component library with theming
- **react-flow-renderer**: Visual flow editor for rulesets
- **@tanstack/react-table**: Table components
- **framer-motion**: Animation library (via Chakra UI)

---

The codebase follows modern React patterns with hooks, Context API for state management, React Query for server state, and functional components throughout.
