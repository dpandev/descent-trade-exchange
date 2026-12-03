# Descent Exchange

A cross-platform mobile app for paper-trading cryptocurrency. Each new user gets $250,000 in simulated USD to buy and sell around 85 real cryptocurrencies at live market prices, track a portfolio, follow a watchlist, and read the latest crypto news.

The app is built with React Native (Expo) and TypeScript on top of a serverless AWS backend (Amplify, AppSync GraphQL, DynamoDB, Cognito, and scheduled Lambda functions) that pulls in live market data and news.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/descent-exchange-01.jpg" width="180" alt="Welcome screen with email, Apple, and Google sign-in" /><br /><sub>Welcome</sub></td>
    <td align="center"><img src="docs/screenshots/descent-exchange-04.jpg" width="180" alt="Market screen sorted by 1-hour change" /><br /><sub>Market</sub></td>
    <td align="center"><img src="docs/screenshots/descent-exchange-06.jpg" width="180" alt="Coin details with 7-day price chart and position" /><br /><sub>Coin details</sub></td>
    <td align="center"><img src="docs/screenshots/descent-exchange-07.jpg" width="180" alt="Exchange screen converting between NEO and USD" /><br /><sub>Exchange</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/descent-exchange-05.jpg" width="180" alt="Assets screen with holdings and net worth" /><br /><sub>Portfolio</sub></td>
    <td align="center"><img src="docs/screenshots/descent-exchange-02.jpg" width="180" alt="Trades screen showing the last 7 days of trades" /><br /><sub>Trades</sub></td>
    <td align="center"><img src="docs/screenshots/descent-exchange-03.jpg" width="180" alt="News feed from CryptoPanic" /><br /><sub>News</sub></td>
    <td align="center"><img src="docs/screenshots/descent-exchange-08.jpg" width="180" alt="Settings screen" /><br /><sub>Settings</sub></td>
  </tr>
</table>

## Highlights

- **Full-stack, serverless.** The mobile client, the GraphQL API, the auth, and the background data pipeline are all part of this repo. The backend is defined as infrastructure-as-code through the Amplify CLI (CloudFormation under the hood).
- **Live market data without client-side API calls.** A scheduled Lambda pulls prices, percent changes, and 7-day sparklines from CoinGecko every 5 minutes and writes them to DynamoDB. Clients only talk to AppSync, so third-party rate limits and API keys never touch the device.
- **Event-driven onboarding.** A Cognito post-confirmation trigger provisions each new account's user record, starting USD balance, and first trade in a single GraphQL request.
- **Batched GraphQL writes.** The Lambdas build a single aliased mutation (`entityUpdate0`, `entityUpdate1`, ...) at runtime so dozens of records are written in one network round trip instead of one request per record.
- **Multiple auth modes.** Cognito user pools (email/password with email verification, plus Google and Apple sign-in through the hosted UI) for app users; API key auth for the backend Lambdas.
- **Automatic data expiry.** Trades and news articles carry an `expires_at` epoch timestamp (7 days out) used as a DynamoDB TTL attribute, so old data cleans itself up without a cron job.
- **Typed end to end.** GraphQL operations and TypeScript types (`src/API.ts`) are generated from the schema with Amplify codegen and used throughout the screens.

## Features

| Area | What it does |
|------|--------------|
| Authentication | Sign up with a display name, email confirmation code, sign in, forgot/reset password, Google and Apple sign-in through the Cognito hosted UI |
| Markets | Tracked coins in three views: top movers over 1 hour, top movers over 24 hours, and the user's watchlist. Pull to refresh |
| Coin details | Current price, 1h / 24h / 7d change, 7-day price chart, the user's position (amount and USD value), watchlist toggle, buy and sell |
| Exchange | Buy or sell a coin against the USD balance with two-way coin/USD conversion, a MAX shortcut, and balance validation |
| Portfolio | Non-zero holdings sorted by current USD value, with the account's net worth at the top |
| Trades | The 25 most recent trades, newest first. Trades older than 7 days expire through TTL |
| News | Latest crypto headlines from CryptoPanic, refreshed every 8 hours, opened in the in-app browser |
| Settings | Sign out, delete account (typed confirmation), help, about, and privacy policy link |

## Tech stack

| Layer | Technology |
|-------|------------|
| Mobile client | React Native 0.72, Expo SDK 49, TypeScript |
| Navigation | React Navigation 6 (native stack, bottom tabs, modal groups, deep linking) |
| Charts | react-native-chart-kit, react-native-svg |
| API | AWS AppSync (GraphQL) with the Amplify GraphQL transformer (`@model`, `@auth`, `@index`, `@hasMany`, `@belongsTo`) |
| Database | Amazon DynamoDB |
| Auth | Amazon Cognito (user pool, hosted UI, Google and Apple federation) |
| Background jobs | AWS Lambda (Node.js) triggered by CloudWatch Events schedules and Cognito triggers |
| Infrastructure | AWS Amplify CLI / CloudFormation |
| External data | CoinGecko API (prices), CryptoPanic API (news) |

## Architecture

### System overview

```mermaid
flowchart LR
    subgraph Client["Mobile app (Expo / React Native)"]
        UI[Screens and components]
        AuthCtx[AuthContext]
    end

    subgraph AWS["AWS (provisioned by Amplify)"]
        Cognito[Cognito user pool<br/>+ hosted UI]
        AppSync[AppSync GraphQL API]
        DDB[(DynamoDB tables<br/>User, PortfolioCoin,<br/>Coin, Trade, Article)]
        PostConf[Lambda: PostConfirmation]
        UpdCoins[Lambda: updateCoins]
        CreateArt[Lambda: createArticles]
        Networth[Lambda: updateUserNetworths]
        CW[CloudWatch Events<br/>schedules]
    end

    Google[Google / Apple sign-in]
    CG[CoinGecko API]
    CP[CryptoPanic API]

    AuthCtx -- sign in / sign up --> Cognito
    Cognito -. federation .-> Google
    UI -- GraphQL queries and mutations<br/>Cognito JWT --> AppSync
    AppSync --> DDB

    Cognito -- on confirmation --> PostConf
    PostConf -- create user + USD balance<br/>API key --> AppSync

    CW -- every 5 min --> UpdCoins
    CW -- every 8 h --> CreateArt
    CW -. schedule set in console .-> Networth
    UpdCoins -- fetch markets --> CG
    UpdCoins -- batched updateCoin --> AppSync
    CreateArt -- fetch posts --> CP
    CreateArt -- batched createArticle --> AppSync
    Networth -- read coins, users, portfolios<br/>batched updateUser --> AppSync
```

### Data model

Defined in [amplify/backend/api/descentgql/schema.graphql](amplify/backend/api/descentgql/schema.graphql). Amplify generates a DynamoDB table, resolvers, and CRUD operations for each `@model`. `PortfolioCoin` and `Trade` have a `byUser` global secondary index so a user's holdings and trades can be queried directly.

```mermaid
erDiagram
    User ||--o{ PortfolioCoin : "holds (byUser GSI)"
    User ||--o{ Trade : "made (byUser GSI)"
    Coin ||--o{ PortfolioCoin : "coinId"
    Coin ||--o{ Trade : "coinId"

    User {
        ID id "Cognito sub"
        String displayName
        Float networth
        String image
        String[] watchlist "coin ids"
    }
    PortfolioCoin {
        ID id "userId-coinId"
        ID userID
        String coinId
        Float amount
    }
    Coin {
        ID id "CoinGecko id"
        String name
        String symbol
        Float currentPrice
        Float valueChange1H
        Float valueChange24H
        Float valueChange7D
        String priceHistory "JSON, 7-day sparkline"
    }
    Trade {
        ID id
        ID userID
        String coinId
        Float amount "negative for sells"
        Float price
        String date
        Float expires_at "TTL, 7 days"
    }
    Article {
        ID id
        String coinSymbol
        String title
        String url
        String publishedAt
        Float expires_at "TTL, 7 days"
    }
```

A few deliberate design choices:

- **Deterministic `PortfolioCoin` ids** (`{userId}-{coinId}`). A holding can be fetched or updated with a direct `getPortfolioCoin` key lookup instead of a filtered scan.
- **USD is just another coin.** The cash balance is the `PortfolioCoin` with id `{userId}-usd-coin`, so buying and selling are symmetric: one holding goes up, the other goes down.
- **Price history stored as a JSON string** on the `Coin` record. The 7-day sparkline is read as a whole and never queried by element, so one string attribute avoids a separate time-series table.

### Sign-up flow

```mermaid
sequenceDiagram
    actor U as User
    participant App
    participant Cognito
    participant L as PostConfirmation Lambda
    participant API as AppSync

    U->>App: Email, password, display name
    App->>Cognito: Auth.signUp()
    Cognito-->>U: Email verification code
    U->>App: Enter code
    App->>Cognito: Auth.confirmSignUp()
    Cognito->>L: Post-confirmation trigger
    L->>API: createUser + createPortfolioCoin($250k USD) + createTrade
    API-->>L: ok
    App->>Cognito: Auto sign-in
    Cognito-->>App: Hub auth event
    App->>App: AuthContext sets user, RootStack switches to tabs
```

Social sign-in follows the same path: Cognito confirms the federated user and fires the same trigger, which also picks up the profile picture from the identity provider when one is available.

### Placing a trade

```mermaid
sequenceDiagram
    actor U as User
    participant S as CoinExchangeScreen
    participant API as AppSync

    S->>API: getPortfolioCoin({userId}-usd-coin)
    U->>S: Enter coin or USD amount
    S->>S: Convert at currentPrice, validate balance
    alt Already holds this coin
        S->>API: ExchangeCoinsUpdate<br/>(updatePortfolioCoin, createTrade, updatePortfolioCoin USD)
    else First trade in this coin
        S->>API: ExchangeCoinsNew<br/>(createPortfolioCoin, createTrade, updatePortfolioCoin USD)
    end
    API-->>S: ok
    S->>U: Navigate to Portfolio
```

The coin holding, the trade record, and the USD balance are written in one GraphQL document (three aliased mutations), so a trade is one network request.

### Client architecture

```mermaid
flowchart TD
    App[App.tsx<br/>Amplify.configure, fonts, splash] --> Nav[NavigationContainer<br/>theme + deep linking]
    Nav --> AP[AuthProvider<br/>Hub listener]
    AP --> Root{user?}
    Root -- no --> AuthStack[AuthStackNavigator<br/>Welcome, Sign in, Sign up,<br/>Confirm code, Forgot password]
    Root -- yes --> RootStack[RootStackNavigator]
    RootStack --> Tabs[BottomTabNavigator<br/>News, Portfolio, Markets, Trades]
    RootStack --> Modals[Modal group<br/>Coin details, Exchange, Settings]
```

- **Auth state** lives in a React context ([app/hooks/AuthContext.tsx](app/hooks/AuthContext.tsx)) that subscribes to Amplify `Hub` auth events (`signIn`, `signOut`, `userDeleted`). The root navigator renders either the auth stack or the app based on that state, so there is no manual redirect logic in the screens.
- **Components** follow atomic design: `atoms` (buttons, inputs), `molecules` (list rows, modals, headers), `organisms` (coin list, price graph, trade list).
- **Theming** goes through themed wrapper components ([app/components/Themed.tsx](app/components/Themed.tsx)) that resolve colors from a token file ([app/constants/Colors.ts](app/constants/Colors.ts)) based on the system color scheme. Light and dark palettes are defined, and the app currently ships in dark mode (`userInterfaceStyle: "dark"` in `app.json`).
- **Social sign-in on native** uses a custom Amplify `urlOpener` built on `expo-web-browser`'s auth session, with separate OAuth redirect URIs for development and production builds ([App.tsx](App.tsx)).
- **GraphQL access**: screens use the generated operations in [src/graphql](src/graphql) with the generated types in `src/API.ts`. The trades list uses a hand-written query in [src/customGraphQL](src/customGraphQL) with a trimmed selection set.
- **Startup**: `useCachedResources` holds the splash screen while fonts and images load, then renders the navigation tree.

### Background jobs

| Function | Trigger | What it does |
|----------|---------|--------------|
| [descentAPIupdateCoins](amplify/backend/function/descentAPIupdateCoins/src/index.js) | Every 5 minutes | Fetches market data for the tracked coins from CoinGecko and writes price, 1h/24h/7d change, and the 7-day sparkline in one batched mutation |
| [descentAPIcreateArticles](amplify/backend/function/descentAPIcreateArticles/src/index.js) | Every 8 hours | Fetches public posts from CryptoPanic and inserts them as `Article` records with a 7-day TTL |
| [descentAPIupdateUserNetworths](amplify/backend/function/descentAPIupdateUserNetworths/src/index.js) | Scheduled job (trigger configured in the AWS console, not in this repo) | Values every user's portfolio at current prices and writes `User.networth`, which the Portfolio screen displays |
| [descentauth1PostConfirmation](amplify/backend/function/descentauth1PostConfirmation/src/custom.js) | Cognito post-confirmation | Creates the `User`, the $250,000 USD holding, and the opening trade |

The price pipeline end to end:

```mermaid
sequenceDiagram
    participant CW as CloudWatch Events
    participant L as updateCoins Lambda
    participant CG as CoinGecko API
    participant API as AppSync
    participant DB as DynamoDB (Coin table)
    participant App

    CW->>L: rate(5 minutes)
    L->>CG: GET /coins/markets (tracked ids, sparkline, 1h/24h/7d change)
    CG-->>L: Market data array
    L->>L: Map to UpdateCoinInput[], build one aliased mutation
    L->>API: mutation { entityUpdate0: updateCoin(...) ... entityUpdateN: updateCoin(...) } (API key)
    API->>DB: UpdateItem x N
    API-->>L: ids
    Note over App,API: Later, independently
    App->>API: listCoins / getCoin (Cognito JWT)
    API->>DB: Scan / GetItem
    API-->>App: Latest prices and priceHistory
```

All four call AppSync over HTTPS with the API key rather than writing to DynamoDB directly, so the same resolvers, validation, and `createdAt`/`updatedAt` handling apply to backend writes and client writes.

## Project structure

```
.
├── App.tsx                     # Entry: Amplify config, resource loading, navigation
├── app/
│   ├── components/
│   │   ├── atoms/              # Buttons, inputs
│   │   ├── molecules/          # List rows, modals, page header
│   │   └── organisms/          # Coin listing, price graph, trades display
│   ├── constants/              # Colors, layout
│   ├── hooks/                  # AuthContext, cached resources, color scheme
│   ├── navigation/             # Root stack, auth stack, bottom tabs, linking config
│   ├── screens/                # One folder per screen (index.tsx + styles.ts)
│   └── types.tsx               # Navigation param lists and shared types
├── src/
│   ├── API.ts                  # Generated TypeScript types for the schema
│   ├── graphql/                # Generated queries, mutations, subscriptions
│   └── customGraphQL/          # Hand-tuned queries and mutations
└── amplify/
    └── backend/
        ├── api/descentgql/     # GraphQL schema and AppSync config
        ├── auth/descentauth1/  # Cognito config
        └── function/           # Lambda sources + CloudFormation templates
```

## Running locally

Prerequisites: Node.js 18, Yarn, the Expo CLI, the [Amplify CLI](https://docs.amplify.aws/cli/start/installation/), and an AWS account.

```bash
# Install dependencies
yarn install

# Provision your own backend (Cognito, AppSync, DynamoDB, Lambdas)
amplify init
amplify push        # generates src/aws-exports.js

# Start the app
yarn start          # then press i (iOS simulator), a (Android), or w (web)
```

Notes:

- `src/aws-exports.js` is generated by Amplify and is not committed, so the app needs a backend provisioned in your own account.
- The news Lambda expects a CryptoPanic API key in the `NEWS_SOURCE_API_KEY` environment variable. The sign-up trigger expects `USD_COIN_ID`, `USD_COIN_SYMBOL`, `USD_COIN_IMAGE`, and `DEFAULT_PROFILE_IMG`.
- The client reads OAuth redirect URIs from `EXPO_PUBLIC_LOCAL_REDIRECT_SIGNIN`, `EXPO_PUBLIC_LOCAL_REDIRECT_SIGNOUT`, `EXPO_PUBLIC_PRODUCTION_REDIRECT_SIGNIN`, and `EXPO_PUBLIC_PRODUCTION_REDIRECT_SIGNOUT` (for example in a `.env` file).
- Google and Apple sign-in need OAuth clients configured in Cognito, and Apple sign-in needs a development build (`expo-dev-client`) rather than Expo Go.
- `yarn ts:check` runs the TypeScript compiler without emitting.

## Lessons learned and next steps

Things I would change with what I know now:

- **Move trade execution to the server.** The client computes the new balances and sends absolute values. A custom AppSync resolver or Lambda that takes `{coinId, amount}`, reads the current price, and updates balances in a DynamoDB transaction would make trades atomic and remove the ability for a modified client to set its own balance.
- **Tighten authorization rules.** Several models allow `public` access for convenience during development. The backend Lambdas should use IAM auth, and user-owned models should be restricted to `owner`.
- **Batch the net worth job.** It currently issues one portfolio query per user. A single scan of `PortfolioCoin` grouped in memory would replace N requests with a few paginated ones.
- **Clean up all user data on account deletion.** Deleting an account removes the Cognito user and the `User` record, but leaves `PortfolioCoin` records behind. A Cognito pre-delete flow or a cascading delete Lambda would handle this.
- **Use subscriptions for prices.** Screens fetch on mount and on pull-to-refresh. An `onUpdateCoin` subscription would push the 5-minute price updates to open screens.
- **Add tests and CI.** Unit tests for the conversion and validation logic on the exchange screen and for the Lambda handlers, run on every pull request.
- **Use Decimal-safe math for money.** Balances are stored as floats; integer cents or a decimal library would avoid rounding drift.

## License

All rights reserved. This repository is published for portfolio purposes.
