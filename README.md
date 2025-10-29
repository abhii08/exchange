# Exchange Platform

A high-performance cryptocurrency exchange platform built with microservices architecture, featuring real-time order matching, WebSocket streaming, and time-series analytics.

## 🏗️ Architecture Overview

The platform consists of multiple specialized services communicating through Redis pub/sub and queues:
![Architecture Diagram](./assets/architecture.png)

## 🔧 Core Services

### 1. API Server
- **Purpose**: Primary HTTP endpoint for client requests
- **Responsibilities**:
  - Handles user order placement (`POST /api/v1/order`)
  - Validates and forwards requests to the Engine
  - Returns order acknowledgments to clients
- **Communication**: Publishes to Redis queues, receives from Engine

### 2. Engine
- **Purpose**: Core matching engine and state manager
- **Responsibilities**:
  - Manages multiple market orderbooks in-memory
  - Executes order matching logic (price-time priority)
  - Maintains real-time user balances
  - Publishes trade execution events
- **Performance**: In-memory operations for ultra-low latency
- **Data Flow**:
  - Receives orders from API via Redis queue
  - Publishes executions to Redis pubsub
  - Sends trade data: `trade_created`, `price`, `quantity`
  - Executes quantity: 5, Fills: checked ✓

### 3. WebSocket Server
- **Purpose**: Real-time data streaming to clients
- **Responsibilities**:
  - Maintains persistent connections with browsers
  - Subscribes to Redis pubsub channels
  - Streams market data, order updates, and trades
- **Events**: Ticker updates, depth changes, trade executions

### 4. Database Processor
- **Purpose**: Async data persistence layer
- **Responsibilities**:
  - Consumes trade events from Redis queue
  - Persists trade history to TimescaleDB
  - Processes market data for analytics
- **Example Data**:
  - Price: 200.1
  - Timestamp: 123
  - Trade details from Engine

### 5. Frontend (NextJS)
- **Purpose**: User interface for trading
- **Stack**: Next.js with React
- **Features**:
  - Order placement interface
  - Real-time orderbook visualization
  - Trade history and portfolio management
  - WebSocket integration for live updates

### 6. Market Maker (MM)
- **Purpose**: Liquidity provision
- **Responsibilities**:
  - Places randomized buy/sell orders
  - Maintains orderbook depth
  - Ensures continuous trading activity
- **Strategy**: Algorithmic order placement around market price

## 🗄️ Data Layer

### Redis
- **Use Cases**:
  - **Queue**: Order routing (API → Engine, Engine → DB Processor)
  - **Pub/Sub**: Real-time event distribution (Engine → WebSocket, DB Processor)
- **Channels**:
  - `trade@SOL_USDC`
  - `ticker@SOL_USDC`
  - `depth@SOL_USDC`

### TimescaleDB
- **Purpose**: Time-series database for market data
- **Features**:
  - Automatic time-based partitioning
  - Efficient kline/candlestick aggregation
  - Historical trade data storage
- **Data Buckets**: OHLCV data at various intervals (1m, 5m, 1h, etc.)

## 🔄 Request Flow

### Order Placement Flow
```
1. Browser sends POST /api/v1/order
2. API validates and enqueues to Redis
3. Engine consumes order, matches against orderbook
4. Engine publishes execution to Redis pubsub
5. WebSocket streams updates to all subscribers
6. DB Processor persists trade to TimescaleDB
```

### Real-Time Data Flow
```
1. Engine executes trade (executedQuantity: 5)
2. Publishes to Redis pubsub channels
3. WebSocket receives and broadcasts to connected clients
4. DB Processor stores historical data
5. Browser receives instant update
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- Redis 7+
- TimescaleDB (PostgreSQL 14+)
- Docker & Docker Compose (recommended)

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd exchange-platform

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env

# Start infrastructure
docker-compose up -d redis timescaledb

# Run database migrations
npm run migrate

# Start services
npm run dev:api
npm run dev:engine
npm run dev:ws
npm run dev:db-processor
npm run dev:mm
npm run dev:frontend
```

### Environment Variables
```env
REDIS_URL=redis://localhost:6379
DATABASE_URL=postgresql://user:pass@localhost:5432/exchange
WS_PORT=8080
API_PORT=3001
ENGINE_PORT=3002
```

## 📊 Performance Characteristics

- **Order Matching**: < 1ms (in-memory)
- **WebSocket Latency**: < 10ms
- **Trade Persistence**: Async, non-blocking
- **Orderbook Depth**: Up to 1000 levels per side
- **Concurrent Users**: 10,000+ WebSocket connections

## 🧪 Testing

```bash
# Run unit tests
npm test

# Run integration tests
npm run test:integration

# Load testing
npm run test:load
```

## 📈 Monitoring

- Engine metrics: Order rate, match rate, latency
- WebSocket metrics: Active connections, message rate
- Database metrics: Write throughput, query performance
- Redis metrics: Queue depth, pubsub subscribers

## 🔐 Security

- Rate limiting on API endpoints
- WebSocket authentication via JWT
- Order validation and balance checks
- SQL injection prevention (parameterized queries)

## 📝 API Documentation

API documentation is available at `/api/docs` when running the API server.

## 🛠️ Tech Stack

- **Backend**: Node.js, TypeScript
- **Frontend**: Next.js, React, TailwindCSS
- **Message Queue**: Redis
- **Database**: TimescaleDB (PostgreSQL)
- **Real-time**: WebSocket (ws library)
- **Testing**: Jest, Supertest


