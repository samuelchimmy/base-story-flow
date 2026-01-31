# BaseStory - Complete Technical Documentation

> **Version**: 1.0.0  
> **Last Updated**: January 2026  
> **Author**: Jadeofwallstreet

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Tech Stack](#tech-stack)
3. [Architecture](#architecture)
4. [Core Features](#core-features)
5. [User Flows](#user-flows)
6. [Component Structure](#component-structure)
7. [Base Account SDK Integration](#base-account-sdk-integration)
8. [Smart Contract Integration](#smart-contract-integration)
9. [Supabase Backend](#supabase-backend)
10. [Data Models](#data-models)
11. [Edge Functions](#edge-functions)
12. [Styling & Design System](#styling--design-system)
13. [Deployment](#deployment)

---

## Project Overview

**BaseStory** is an anonymous, on-chain story platform built on the Base blockchain network. Users can share stories, thoughts, and "alphas" without revealing their identity. The app features a frictionless user experience where all on-chain interactions (loving, tipping, posting) happen instantly without wallet pop-ups after a one-time approval.

### Key Value Propositions

- **Anonymity**: Auto-generated usernames protect user identity
- **Frictionless UX**: Sub Accounts with Auto Spend Permissions eliminate wallet pop-ups
- **On-Chain Data**: Stories, loves, and tips are stored immutably on Base mainnet
- **Real-Time Metrics**: Hybrid architecture with off-chain view counts for cost efficiency

---

## Tech Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| **React 18** | UI framework |
| **Vite** | Build tool & dev server |
| **TypeScript** | Type safety |
| **TailwindCSS** | Utility-first styling |
| **shadcn/ui** | Pre-built UI components |
| **Lucide Icons** | Icon library |
| **React Router v6** | Client-side routing |
| **Sonner** | Toast notifications |

### Blockchain
| Technology | Purpose |
|------------|---------|
| **Base Mainnet** | L2 blockchain network |
| **Viem** | Ethereum library for contract interactions |
| **Base Account SDK** | Sub Accounts & Auto Spend Permissions |
| **Solidity** | Smart contract language |

### Backend (Supabase)
| Technology | Purpose |
|------------|---------|
| **Supabase Database** | PostgreSQL for off-chain data |
| **Supabase Edge Functions** | Serverless Deno functions |
| **Row Level Security (RLS)** | Data access control |

### Fonts
| Font | Usage |
|------|-------|
| **Bangers** | Hero title ("BaseStory" branding) |
| **System Stack** | Body text (`-apple-system, system-ui, Roboto, Helvetica Neue, Nanum Gothic, sans-serif`) |

---

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              FRONTEND                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  React + Vite + TypeScript                                       │   │
│  │  ├── WalletProvider (Base Account SDK)                          │   │
│  │  ├── StoryFeed (Read/Write stories)                             │   │
│  │  ├── CreatePost (Post new stories)                              │   │
│  │  └── UI Components (shadcn/ui)                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└────────────────────────────┬────────────────────────────────────────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
          ▼                  ▼                  ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  BASE MAINNET   │ │    SUPABASE     │ │  BASE ACCOUNT   │
│                 │ │                 │ │                 │
│  Smart Contract │ │  - Database     │ │  - Sub Accounts │
│  - Stories      │ │  - Edge Funcs   │ │  - Spend Perms  │
│  - Loves        │ │  - View Counts  │ │  - No Pop-ups   │
│  - Tips         │ │  - AMAs         │ │                 │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

### Data Flow Diagram

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│    User      │      │   Frontend   │      │  Blockchain  │
│   Browser    │ ──── │    React     │ ──── │    Base      │
└──────────────┘      └──────────────┘      └──────────────┘
       │                     │                     │
       │  1. Connect Wallet  │                     │
       │ ───────────────────►│                     │
       │                     │  2. Create Sub Acct │
       │                     │ ───────────────────►│
       │                     │◄───────────────────│
       │  3. Sub Acct Ready  │                     │
       │◄───────────────────│                     │
       │                     │                     │
       │  4. Post Story      │                     │
       │ ───────────────────►│                     │
       │                     │  5. wallet_sendCalls│
       │                     │ ───────────────────►│
       │                     │◄───────────────────│
       │  6. Story Posted!   │                     │
       │◄───────────────────│                     │
```

---

## Core Features

### 1. Anonymous Story Posting
Users can post stories anonymously. Each connected wallet session gets an auto-generated username (e.g., "AnonUser_a4f2").

### 2. Story Feed
- **Latest**: Stories sorted by creation time (newest first)
- **Most Loved**: Stories sorted by love count (highest first)

### 3. Love Stories (On-Chain)
Users can "love" stories, which triggers an on-chain transaction to the smart contract.

### 4. Tip Authors (On-Chain)
Users can tip story authors with ETH. Tips are sent directly to the author's wallet.

### 5. Share Stories
Stories can be shared via:
- Twitter/X
- Farcaster
- Base App
- Zora
- Discord
- Copy Link

### 6. View Counts (Off-Chain)
View counts are tracked in Supabase for cost efficiency, avoiding gas fees for each view.

### 7. AMA (Ask Me Anything)
Users can create AMAs and receive anonymous messages/questions.

---

## User Flows

### Wallet Connection Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                     WALLET CONNECTION FLOW                       │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────┐         ┌─────────────┐         ┌─────────────┐
    │  User   │         │  Frontend   │         │ Base Account│
    │ Clicks  │────────►│  Triggers   │────────►│    SDK      │
    │ Connect │         │  connect()  │         │             │
    └─────────┘         └─────────────┘         └──────┬──────┘
                                                       │
                                                       ▼
                                               ┌─────────────┐
                                               │  Popup:     │
                                               │  Create Sub │
                                               │  Account?   │
                                               └──────┬──────┘
                                                      │
                                        ┌─────────────┴─────────────┐
                                        ▼                           ▼
                                 ┌─────────────┐             ┌─────────────┐
                                 │   Approve   │             │   Cancel    │
                                 └──────┬──────┘             └─────────────┘
                                        │
                                        ▼
                                 ┌─────────────┐
                                 │ Sub Account │
                                 │   Created   │
                                 └──────┬──────┘
                                        │
                                        ▼
                                 ┌─────────────┐
                                 │  Generate   │
                                 │  Anonymous  │
                                 │  Username   │
                                 └──────┬──────┘
                                        │
                                        ▼
                                 ┌─────────────┐
                                 │  Connected! │
                                 │  Ready to   │
                                 │    Post     │
                                 └─────────────┘
```

### Story Posting Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                       STORY POSTING FLOW                         │
└─────────────────────────────────────────────────────────────────┘

    ┌───────────┐
    │   User    │
    │  Writes   │
    │   Story   │
    └─────┬─────┘
          │
          ▼
    ┌───────────┐         ┌─────────────┐
    │  Click    │────────►│  Encode     │
    │   Post    │         │  Function   │
    └───────────┘         │   Data      │
                          └──────┬──────┘
                                 │
                                 ▼
                          ┌─────────────┐
                          │ sendCalls() │
                          │ via Sub Acct│
                          └──────┬──────┘
                                 │
                    ┌────────────┴────────────┐
                    ▼                         ▼
             ┌─────────────┐          ┌─────────────┐
             │ First Time? │          │ Has Spend   │
             │ Show Popup  │          │ Permission? │
             └──────┬──────┘          └──────┬──────┘
                    │                        │
                    ▼                        ▼
             ┌─────────────┐          ┌─────────────┐
             │  Approve +  │          │  Execute    │
             │  Grant Spend│          │  Instantly  │
             │  Permission │          │  (No Popup!)│
             └──────┬──────┘          └──────┬──────┘
                    │                        │
                    └────────────┬───────────┘
                                 │
                                 ▼
                          ┌─────────────┐
                          │  Transaction│
                          │  Confirmed  │
                          └──────┬──────┘
                                 │
                                 ▼
                          ┌─────────────┐
                          │  Refetch    │
                          │   Stories   │
                          └──────┬──────┘
                                 │
                                 ▼
                          ┌─────────────┐
                          │  Story      │
                          │  Appears!   │
                          └─────────────┘
```

### Love/Tip Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                         LOVE/TIP FLOW                            │
└─────────────────────────────────────────────────────────────────┘

    ┌───────────┐         ┌─────────────┐         ┌─────────────┐
    │   Click   │────────►│  Check      │────────►│  Has Spend  │
    │  Love/Tip │         │  Wallet     │         │  Permission?│
    └───────────┘         │  Connected  │         └──────┬──────┘
                          └─────────────┘                │
                                                ┌────────┴────────┐
                                                ▼                 ▼
                                         ┌─────────────┐   ┌─────────────┐
                                         │     NO      │   │     YES     │
                                         │ First-Time  │   │  Instant    │
                                         │   Approval  │   │  Execution  │
                                         └──────┬──────┘   └──────┬──────┘
                                                │                 │
                                                ▼                 │
                                         ┌─────────────┐          │
                                         │  User       │          │
                                         │  Approves   │          │
                                         └──────┬──────┘          │
                                                │                 │
                                                └────────┬────────┘
                                                         │
                                                         ▼
                                                  ┌─────────────┐
                                                  │  Contract   │
                                                  │  Updated    │
                                                  │  On-Chain   │
                                                  └──────┬──────┘
                                                         │
                                                         ▼
                                                  ┌─────────────┐
                                                  │  Optimistic │
                                                  │  UI Update  │
                                                  └─────────────┘
```

---

## Component Structure

```
src/
├── components/
│   ├── WalletProvider.tsx      # 🔑 Base Account SDK wrapper
│   ├── Header.tsx              # Navigation & wallet button
│   ├── Hero.tsx                # "BaseStory" branding
│   ├── StoryFeed.tsx           # Main feed logic
│   ├── StoryCard.tsx           # Individual story UI
│   ├── CreatePost.tsx          # New story form
│   ├── ShareDialog.tsx         # Social sharing modal
│   ├── Footer.tsx              # Attribution
│   │
│   ├── FundAccountButton.tsx   # Request test USDC
│   ├── FundAccountModal.tsx    # Fund account UI
│   ├── SessionsDrawer.tsx      # Account sessions
│   │
│   ├── CreateAMAModal.tsx      # AMA creation
│   ├── CreateAMAInline.tsx     # Inline AMA form
│   ├── AMAMessageCard.tsx      # AMA message display
│   │
│   └── ui/                     # shadcn/ui components
│       ├── button.tsx
│       ├── card.tsx
│       ├── dialog.tsx
│       ├── drawer.tsx
│       ├── textarea.tsx
│       └── ... (50+ components)
│
├── pages/
│   ├── Index.tsx               # Main page
│   ├── AMA.tsx                 # AMA detail page
│   ├── About.tsx               # About page
│   ├── Privacy.tsx             # Privacy policy
│   ├── Terms.tsx               # Terms of service
│   └── NotFound.tsx            # 404 page
│
├── hooks/
│   ├── use-toast.ts            # Toast notifications
│   └── use-mobile.tsx          # Mobile detection
│
├── lib/
│   ├── utils.ts                # Utility functions (cn, etc.)
│   ├── tip.ts                  # Tipping logic
│   ├── amaHelpers.ts           # AMA utilities
│   ├── miniappDetection.ts     # Farcaster miniapp detection
│   └── baseAccount.ts          # SDK utilities
│
├── integrations/
│   └── supabase/
│       ├── client.ts           # Supabase client
│       └── types.ts            # Generated types
│
├── config.ts                   # Contract address & ABI
├── viemClient.ts               # Viem public client
├── App.tsx                     # Root component with routing
├── main.tsx                    # Entry point
└── index.css                   # Global styles & design tokens
```

---

## Base Account SDK Integration

### Configuration (`WalletProvider.tsx`)

```typescript
const sdkInstance = createBaseAccountSDK({
  appName: 'BaseStory',
  appLogoUrl: window.location.origin + '/favicon.ico',
  appChainIds: [base.id],
  subAccounts: {
    creation: 'on-connect',    // Auto-create on connect
    defaultAccount: 'sub',      // Use sub account by default
  },
});
```

### Key Features

| Feature | Implementation |
|---------|----------------|
| **Sub Account Creation** | Automatic on wallet connection |
| **Default Account** | Sub account used for all transactions |
| **Auto Spend Permissions** | Enabled by default |
| **Transaction Method** | `wallet_sendCalls` (EIP-5792) |
| **Paymaster** | Coinbase Paymaster for gas sponsorship |

### Transaction Flow

```typescript
// Using wallet_sendCalls for frictionless transactions
const callsId = await provider.request({
  method: 'wallet_sendCalls',
  params: [{
    version: '2.0',
    atomicRequired: true,
    chainId: `0x${base.id.toString(16)}`,
    from: subAccountAddress,
    calls: [{
      to: CONTRACT_ADDRESS,
      data: encodedFunctionData,
      value: '0x0',
    }],
    capabilities: {
      paymasterService: {
        url: PAYMASTER_URL,
      },
    },
  }],
});
```

### Context Provider API

```typescript
interface WalletContextType {
  // Connection state
  isConnected: boolean;
  isConnecting: boolean;
  universalAddress: string | null;
  subAccountAddress: string | null;
  
  // User identity
  anonymousName: string | null;
  
  // Actions
  connect: () => Promise<void>;
  disconnect: () => void;
  sendCalls: (calls: Call[]) => Promise<string>;
  getCallsStatus: (callsId: string) => Promise<CallsStatus>;
  
  // Balance
  usdcBalance: string;
  fetchBalance: () => Promise<void>;
}
```

---

## Smart Contract Integration

### Contract Details

| Property | Value |
|----------|-------|
| **Network** | Base Mainnet |
| **Address** | `0x9F76750dC14B68c0ee20367C1963818a45734c5c` |
| **RPC** | `https://base.llamarpc.com` |

### Contract Functions

```solidity
// Read Functions
function storyCount() external view returns (uint256);
function getStory(uint256 storyId) external view returns (Story memory);
function getStories(uint256 start, uint256 count) external view returns (Story[] memory);

// Write Functions
function postStory(string calldata content) external;
function loveStory(uint256 storyId) external;
function tipAuthor(uint256 storyId) external payable;
function deleteStory(uint256 storyId) external;

// Story Struct
struct Story {
    uint256 id;
    address author;
    string content;
    uint256 loveCount;
    uint256 tipCount;
    uint256 createdAt;
    bool isDeleted;
}
```

### Reading Stories

```typescript
// Using viem public client
const stories = await publicClient.readContract({
  address: CONTRACT_ADDRESS,
  abi: CONTRACT_ABI,
  functionName: 'getStories',
  args: [0n, 50n],
});
```

### Writing Stories

```typescript
// Encode function data
const calldata = encodeFunctionData({
  abi: CONTRACT_ABI,
  functionName: 'postStory',
  args: [content],
});

// Send via Sub Account
const callsId = await sendCalls([{
  to: CONTRACT_ADDRESS,
  data: calldata,
  value: '0x0',
}]);
```

---

## Supabase Backend

### Database Schema

#### `story_views` Table
Tracks view counts for stories (off-chain for cost efficiency).

| Column | Type | Description |
|--------|------|-------------|
| `story_id` | bigint | Story ID from smart contract |
| `contract_address` | text | Contract address |
| `story_created_at` | bigint | Story creation timestamp |
| `view_count` | bigint | Number of views |

#### `amas` Table
Stores AMA (Ask Me Anything) sessions.

| Column | Type | Description |
|--------|------|-------------|
| `id` | bigint | Auto-generated ID |
| `creator_address` | text | Wallet address of creator |
| `heading` | text | AMA title |
| `description` | text | Optional description |
| `requires_tip` | boolean | Whether tips are required |
| `tip_amount` | numeric | Tip amount if required |
| `is_public` | boolean | Public visibility |
| `created_at` | timestamp | Creation time |

#### `ama_messages` Table
Stores messages/questions for AMAs.

| Column | Type | Description |
|--------|------|-------------|
| `id` | bigint | Auto-generated ID |
| `ama_id` | bigint | Reference to AMA |
| `sender_sub_account` | text | Sender's sub account address |
| `content` | text | Message content |
| `love_count` | integer | Number of loves |
| `tip_count` | integer | Number of tips |
| `created_at` | timestamp | Creation time |

### Database Functions

```sql
-- Increment view count atomically
CREATE OR REPLACE FUNCTION increment_view_count(
  story_id_to_inc bigint,
  contract_addr text,
  story_created_at_ts bigint
) RETURNS bigint AS $$
DECLARE
  current_count bigint;
BEGIN
  INSERT INTO story_views (story_id, contract_address, story_created_at, view_count)
  VALUES (story_id_to_inc, contract_addr, story_created_at_ts, 1)
  ON CONFLICT (contract_address, story_id, story_created_at)
  DO UPDATE SET view_count = story_views.view_count + 1;
  
  SELECT view_count INTO current_count
  FROM story_views
  WHERE story_id = story_id_to_inc 
    AND contract_address = contract_addr
    AND story_created_at = story_created_at_ts;
  
  RETURN current_count;
END;
$$ LANGUAGE plpgsql;
```

### RLS Policies

```sql
-- Anyone can read view counts
CREATE POLICY "Anyone can read view counts" ON story_views
  FOR SELECT USING (true);

-- Service role can manage view counts
CREATE POLICY "Service role can manage view counts" ON story_views
  FOR ALL USING (true);

-- Public read access for AMAs
CREATE POLICY "Public read access for amas" ON amas
  FOR SELECT USING (true);

-- Anyone can create AMAs
CREATE POLICY "Anyone can create AMAs" ON amas
  FOR INSERT WITH CHECK (true);
```

---

## Data Models

### Story (On-Chain)

```typescript
interface Story {
  id: bigint;
  author: string;           // Wallet address
  content: string;          // Story text
  loveCount: bigint;        // Number of loves
  tipCount: bigint;         // Total tips received
  createdAt: bigint;        // Unix timestamp
  isDeleted: boolean;       // Soft delete flag
}
```

### Transformed Story (Frontend)

```typescript
interface TransformedStory {
  id: number;
  content: string;
  author: string;           // Full address
  authorShort: string;      // Truncated (0x1234...5678)
  loveCount: number;
  tipCount: number;
  createdAt: number;        // Unix timestamp
  viewCount: number;        // From Supabase
  hasLoved: boolean;        // Current user's love state
}
```

### AMA (Supabase)

```typescript
interface AMA {
  id: number;
  creator_address: string;
  heading: string;
  description: string | null;
  requires_tip: boolean;
  tip_amount: number;
  is_public: boolean;
  created_at: string;
}
```

---

## Edge Functions

### `increment-view`
Increments view count for a story.

**Endpoint**: `POST /functions/v1/increment-view`

**Request Body**:
```json
{
  "storyId": 1,
  "contractAddress": "0x...",
  "storyCreatedAt": 1704067200
}
```

### `get-views`
Retrieves view counts for multiple stories.

**Endpoint**: `POST /functions/v1/get-views`

**Request Body**:
```json
{
  "storyIds": [
    { "id": 1, "contractAddress": "0x...", "createdAt": 1704067200 }
  ]
}
```

### `og-image-story`
Generates Open Graph image for story sharing.

**Endpoint**: `GET /functions/v1/og-image-story?storyId=1`

### `share-story`
Returns HTML page with Open Graph meta tags for rich previews.

**Endpoint**: `GET /functions/v1/share-story?storyId=1`

### `og-image-ama`
Generates Open Graph image for AMA sharing.

### `share-ama`
Returns HTML page with Open Graph meta tags for AMA.

---

## Styling & Design System

### Color Palette

| Token | HSL Value | Usage |
|-------|-----------|-------|
| `--background` | 0 0% 100% | Page background |
| `--foreground` | 222.2 84% 4.9% | Primary text |
| `--primary` | 221.2 83.2% 53.3% | Base blue (#0052FF) |
| `--primary-foreground` | 210 40% 98% | Text on primary |
| `--muted` | 210 40% 96.1% | Muted backgrounds |
| `--muted-foreground` | 215.4 16.3% 46.9% | Secondary text |
| `--accent` | 210 40% 96.1% | Accent backgrounds |
| `--border` | 214.3 31.8% 91.4% | Border color |

### Typography

```css
/* Hero Title */
font-family: 'Bangers', cursive;

/* Body Text */
font-family: -apple-system, 'system-ui', Roboto, 
             "Helvetica Neue", "Nanum Gothic", sans-serif;
```

### Component Styling

- **Cards**: White background, subtle shadow, rounded-xl corners
- **Buttons**: Primary blue with hover states
- **Inputs**: Clean borders, focus rings
- **Spacing**: Consistent padding using Tailwind scale

---

## Deployment

### Frontend
- **Platform**: Lovable / Vercel
- **Build**: Vite production build
- **URL**: https://base-story-flow.lovable.app

### Backend
- **Platform**: Supabase
- **Edge Functions**: Auto-deployed on push
- **Database**: PostgreSQL (managed)

### Smart Contract
- **Network**: Base Mainnet
- **Verification**: Verified on BaseScan

---

## Environment Variables

### Frontend (Vite)
```env
VITE_SUPABASE_URL=https://ewqoryvormjvzumqaarf.supabase.co
VITE_SUPABASE_ANON_KEY=eyJ...
VITE_SUPABASE_INCREMENT_VIEW_URL=https://ewqoryvormjvzumqaarf.supabase.co/functions/v1/increment-view
```

### Supabase Secrets
```env
SUPABASE_SERVICE_ROLE_KEY=...
CDP_API_KEY_ID=...
CDP_API_KEY_SECRET=...
CDP_WALLET_SECRET=...
```

---

## Security Considerations

1. **Sub Account Isolation**: Each app gets its own Sub Account, preventing cross-app access
2. **Spend Permissions**: User-controlled limits on automated spending
3. **RLS Policies**: Row-level security on all Supabase tables
4. **Service Role**: Sensitive operations use service role key (server-side only)
5. **Input Validation**: Content length limits on stories (1000 chars)

---

## Future Enhancements

- [ ] Gas sponsorship via Paymaster for fully gasless experience
- [ ] NFT minting for popular stories
- [ ] Real-time story feed updates (WebSocket)
- [ ] User reputation system
- [ ] Story categories/tags
- [ ] Search functionality
- [ ] Comment system
- [ ] Farcaster Frames integration

---

## Credits

Built with 💙 by **Jadeofwallstreet**

[Portfolio](https://www.0xnotes.lol/) | [X](https://x.com/MetisCharter)

---

*Last updated: January 2026*
