# BonkBear Crypto Presale Website

## Overview

BonkBear is a cryptocurrency presale website built as a single-page application (SPA) for a meme coin project. The application provides a landing page showcasing the token's features, tokenomics, roadmap, and a presale widget that allows users to connect their Web3 wallets and participate in the token sale. It includes an admin interface for managing team member information stored in Supabase.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- **Framework:** React 18 with TypeScript
- **Build Tool:** Vite for fast development and optimized production builds
- **Styling:** Tailwind CSS for utility-first styling with custom configurations
- **UI Components:** Custom components with Lucide React for icons

**Component Structure:**
The application follows a component-based architecture with clear separation of concerns:

- **Main Layout Components:** Hero, Features, Tokenomics, Roadmap, Footer components compose the main landing page
- **Presale Widget:** Standalone component handling Web3 wallet interactions and token purchase interface
- **Team Management:** Split between Team (public display) and TeamManager (admin CRUD interface) components
- **Modal System:** WalletModal component for wallet provider selection

**State Management:**
- React Context API for wallet connection state (WalletContext)
- Local component state using React hooks for form management and UI interactions
- No global state management library used; context provides sufficient cross-component state sharing

**Routing:**
The application uses a single-page design without client-side routing. Admin/public views are toggled via conditional rendering controlled by local state.

### Web3 Integration

**Wallet Connection:**
- **Library:** ethers.js v6 for Ethereum blockchain interactions
- **Supported Wallets:** MetaMask, WalletConnect, Coinbase Wallet, Brave Wallet, Rabby Wallet, Ledger Live
- **Features:** Account detection, balance fetching, chain ID detection, account change listeners

**Design Pattern:**
The WalletContext provider encapsulates all Web3 logic, exposing a clean API to consuming components. It handles:
- Initial connection state checking
- Multi-wallet provider support through browser provider abstraction
- Automatic reconnection on page reload
- Event listeners for account and network changes

**Architecture Decision:**
Chose ethers.js over web3.js for its TypeScript-first design, modern async/await patterns, and comprehensive documentation. The context pattern isolates Web3 complexity from UI components, making the codebase more maintainable.

### Data Storage

**Supabase Integration:**
- **Purpose:** Backend-as-a-Service for team member data persistence
- **Table Schema:** `team_members` table with fields for name, position, bio, image_url, social links, and ordering
- **Access Pattern:** Direct client-side queries using Supabase JavaScript client
- **Environment Variables:** VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY for configuration

**Design Considerations:**
- Graceful degradation when Supabase credentials are not configured
- Client-side data fetching with loading and error states
- Real-time capabilities not implemented but available through Supabase if needed

**Trade-offs:**
Using Supabase provides quick setup and managed infrastructure but creates vendor lock-in. The anon key approach means Row Level Security policies must be properly configured in Supabase to prevent unauthorized data modifications.

### Development Environment

**Replit-Specific Configuration:**
- Custom Vite server configuration for Replit's development environment
- HMR (Hot Module Replacement) configured with WebSocket Secure protocol
- Environment variable for REPLIT_DEV_DOMAIN to handle dynamic dev URLs
- Server bound to 0.0.0.0 on port 5000 for Replit's reverse proxy

**Build & Deploy:**
- TypeScript strict mode enabled for type safety
- Separate tsconfig files for app code and build configuration
- ESLint configured with React-specific rules and hooks validation
- Production builds output to `dist` directory

## External Dependencies

### Third-Party Services

**Supabase (Optional):**
- **Purpose:** PostgreSQL database and authentication backend
- **Usage:** Team member management CRUD operations
- **Integration:** Direct REST API calls via @supabase/supabase-js client
- **Configuration:** Requires VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY environment variables

### NPM Packages

**Core Framework:**
- `react` & `react-dom`: UI library
- `typescript`: Type safety and developer experience
- `vite`: Build tool and dev server

**Web3 & Blockchain:**
- `ethers`: Ethereum library for wallet connections and blockchain interactions

**UI & Styling:**
- `tailwindcss`: Utility-first CSS framework
- `lucide-react`: Icon component library
- `autoprefixer` & `postcss`: CSS processing

**Development Tools:**
- `eslint`: Code linting with TypeScript and React plugins
- `@vitejs/plugin-react`: React Fast Refresh support in Vite

### Browser APIs

**Web3 Wallet Providers:**
- `window.ethereum`: Injected by MetaMask and compatible wallets
- Browser provider pattern for multi-wallet support
- Event listeners for accountsChanged and chainChanged events

**Design Decision:**
The application assumes browser-injected providers rather than using WalletConnect SDK directly, simplifying the integration but limiting mobile wallet support without browser extensions.