# Restaurant POS System 🍽️

A modern, production-ready Point of Sale backend API built with FastAPI, designed for restaurants to manage orders, payments, inventory, and kitchen operations in real-time.

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109+-green.svg)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-blue.svg)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 🎯 Overview

This POS system provides a comprehensive backend solution for restaurant operations, featuring real-time order management, kitchen display integration, payment processing, and inventory tracking. Built with modern async Python, it's designed to handle high concurrency and provide instant updates across multiple devices.

**Live Demo**: [Coming Soon]

## ✨ Key Features

### Core Functionality
- 🪑 **Table Management** - Real-time table status tracking and assignment
- 📋 **Order Management** - Create, modify, and track orders with complex customizations
- 🍳 **Kitchen Display System** - Real-time order notifications via WebSockets
- 💳 **Payment Processing** - Stripe integration with split check support
- 📦 **Inventory Tracking** - Automatic deduction and low-stock alerts
- 🧾 **Receipt Generation** - PDF receipts with customizable templates
- 📊 **Analytics & Reporting** - Daily sales reports and performance metrics

### Technical Highlights
- ⚡ **Async/Await Architecture** - High-performance async operations with FastAPI
- 🔄 **Real-Time Updates** - WebSocket connections for instant kitchen notifications
- 💪 **ACID Transactions** - Database transactions ensuring payment integrity
- 🔐 **PIN Authentication** - Secure employee login with role-based access control
- 🐳 **Docker Ready** - Full containerization with Docker Compose
- 🧪 **Comprehensive Testing** - 70%+ test coverage with pytest
- 📚 **Auto-Generated Docs** - Interactive API documentation with Swagger UI

## 🏗️ Architecture

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│   Servers   │────────▶│   FastAPI   │◀────────│   Kitchen   │
│  (Tablets)  │         │     API     │         │  Displays   │
└─────────────┘         └──────┬──────┘         └─────────────┘
                               │
                    ┌──────────┼──────────┐
                    │          │          │
              ┌─────▼────┐ ┌──▼───┐ ┌───▼────┐
              │PostgreSQL│ │ Redis│ │ Celery │
              │          │ │      │ │Workers │
              └──────────┘ └──────┘ └────────┘
```

### Tech Stack
- **Backend**: FastAPI (Python 3.11+)
- **Database**: PostgreSQL 15+ with asyncpg
- **Cache/Queue**: Redis 7+
- **Background Jobs**: Celery
- **Payments**: Stripe API
- **Real-Time**: WebSockets
- **Testing**: pytest, pytest-asyncio
- **Deployment**: Docker, Docker Compose

## 🚀 Quick Start

### Prerequisites
- Python 3.11 or higher
- Docker and Docker Compose
- PostgreSQL 15+ (or use Docker)
- Redis (or use Docker)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/restaurant-pos.git
cd restaurant-pos
```

2. **Set up environment variables**
```bash
cp .env.example .env
# Edit .env with your configuration
```

3. **Start with Docker Compose** (Recommended)
```bash
docker-compose up --build
```

The API will be available at `http://localhost:8000`

**OR**

3. **Manual Setup**
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run database migrations
alembic upgrade head

# Seed sample data
python scripts/seed_data.py

# Start the server
uvicorn app.main:app --reload
```

4. **Access the API documentation**
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## 📋 Environment Variables

Create a `.env` file in the root directory:

```env
# Database
DATABASE_URL=postgresql+asyncpg://pos_user:pos_pass@localhost:5432/pos_db

# Redis
REDIS_URL=redis://localhost:6379/0

# JWT Secret
SECRET_KEY=your-secret-key-here-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# Stripe
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# App Settings
ENVIRONMENT=development
DEBUG=True
CORS_ORIGINS=http://localhost:3000,http://localhost:8000

# Tax Rate (percentage)
DEFAULT_TAX_RATE=8.5
```

## 🗄️ Database Schema

### Key Tables
- `restaurants` - Multi-tenant restaurant data
- `tables` - Physical tables with real-time status
- `employees` - Staff with PIN authentication
- `menu_items` - Menu with categories and modifiers
- `orders` - Order lifecycle and status
- `order_items` - Individual items with JSONB modifications
- `payments` - Payment records with Stripe integration
- `inventory_items` - Stock tracking and alerts

**[View Full Schema](docs/database_schema.md)**

## 📡 API Endpoints

### Authentication
```http
POST   /api/auth/login        # Employee login with PIN
GET    /api/auth/me           # Get current employee
POST   /api/auth/logout       # Logout
```

### Orders
```http
POST   /api/orders                      # Create new order
GET    /api/orders                      # List orders (with filters)
GET    /api/orders/{id}                 # Get order details
PUT    /api/orders/{id}                 # Update order
DELETE /api/orders/{id}                 # Cancel order
POST   /api/orders/{id}/items           # Add item to order
PUT    /api/orders/{id}/send-to-kitchen # Send to kitchen
POST   /api/orders/{id}/receipt         # Generate PDF receipt
```

### Payments
```http
POST   /api/payments                 # Process payment
GET    /api/orders/{id}/payments     # List order payments
POST   /api/orders/{id}/split        # Split check
POST   /api/payments/{id}/refund     # Refund payment
```

### Menu
```http
GET    /api/menu/items        # List menu items
GET    /api/menu/items/{id}   # Get item details
POST   /api/menu/items        # Create item (admin)
PUT    /api/menu/items/{id}   # Update item
DELETE /api/menu/items/{id}   # Delete item
```

### WebSockets
```http
WS     /api/ws/kitchen/{id}   # Kitchen display connection
WS     /api/ws/server/{id}    # Server notifications
WS     /api/ws/manager/{id}   # Manager dashboard
```

**[View Complete API Documentation](http://localhost:8000/docs)**

## 🔌 WebSocket Events

### Kitchen Display Events
```json
// New order received
{
  "type": "new_order",
  "order_id": "uuid",
  "order_number": "#0042",
  "table_number": "12",
  "items": [
    {
      "name": "Burger",
      "quantity": 1,
      "modifications": {"add": ["Extra Cheese"], "remove": ["Onions"]}
    }
  ],
  "timestamp": "2024-02-10T14:30:00Z"
}

// Item status update
{
  "type": "item_status_update",
  "order_id": "uuid",
  "item_id": "uuid",
  "status": "preparing"
}
```

## 🧪 Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app --cov-report=html

# Run specific test file
pytest tests/test_orders.py

# Run tests in parallel
pytest -n auto
```

### Test Coverage
- Unit tests for business logic
- Integration tests for API endpoints
- WebSocket connection tests
- Payment transaction tests
- Load testing with Locust

## 📊 Performance

- **Order Creation**: < 100ms average
- **WebSocket Latency**: < 50ms
- **Payment Processing**: < 500ms (including Stripe API)
- **Concurrent Orders**: Tested with 100+ simultaneous orders
- **WebSocket Connections**: Supports 500+ concurrent connections

## 🔐 Security Features

- ✅ PIN-based employee authentication with bcrypt hashing
- ✅ JWT token-based session management
- ✅ Role-based access control (RBAC)
- ✅ SQL injection protection via SQLAlchemy ORM
- ✅ CORS configuration for trusted origins
- ✅ Rate limiting on sensitive endpoints
- ✅ Secure payment handling with Stripe
- ✅ Environment variable management for secrets

## 🛠️ Development

### Project Structure
```
restaurant-pos/
├── app/
│   ├── api/              # API route handlers
│   ├── models/           # SQLAlchemy models
│   ├── schemas/          # Pydantic schemas
│   ├── services/         # Business logic
│   ├── tasks/            # Celery background tasks
│   ├── utils/            # Helper functions
│   └── websockets/       # WebSocket managers
├── tests/                # Test suite
├── alembic/              # Database migrations
├── docker-compose.yml    # Docker services configuration
└── requirements.txt      # Python dependencies
```

### Running Migrations
```bash
# Create a new migration
alembic revision --autogenerate -m "Description"

# Apply migrations
alembic upgrade head

# Rollback one migration
alembic downgrade -1
```

### Starting Celery Worker
```bash
celery -A app.tasks.celery worker --loglevel=info
```

### Code Quality
```bash
# Format code
black app/

# Lint code
flake8 app/

# Type checking
mypy app/
```

## 📈 Monitoring & Logging

- Structured logging with Python's `logging` module
- Request/response logging for all API calls
- Error tracking and alerting
- Performance metrics (response times, error rates)
- Database query performance monitoring

## 🚢 Deployment

### Docker Deployment
```bash
# Build and run
docker-compose -f docker-compose.prod.yml up -d

# View logs
docker-compose logs -f api

# Stop services
docker-compose down
```

### Production Checklist
- [ ] Update `SECRET_KEY` with strong random value
- [ ] Set `ENVIRONMENT=production`
- [ ] Configure production database
- [ ] Set up managed Redis instance
- [ ] Configure Stripe production keys
- [ ] Enable HTTPS/SSL
- [ ] Set up database backups
- [ ] Configure monitoring and alerts
- [ ] Run security audit
- [ ] Load test with expected traffic

## 🗺️ Roadmap

### Completed ✅
- [x] Core order management
- [x] Real-time kitchen display
- [x] Payment processing with Stripe
- [x] Inventory tracking
- [x] PDF receipt generation
- [x] Daily reporting

### In Progress 🚧
- [ ] Mobile app frontend
- [ ] Customer-facing display
- [ ] Advanced analytics dashboard

### Planned 📋
- [ ] Multi-location support
- [ ] Reservation system
- [ ] Customer loyalty program
- [ ] Online ordering integration
- [ ] Third-party delivery integration (UberEats, DoorDash)
- [ ] Employee scheduling
- [ ] Email/SMS notifications

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please ensure:
- All tests pass
- Code is formatted with Black
- Type hints are included
- Documentation is updated

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [FastAPI](https://fastapi.tiangolo.com/) - Modern web framework for building APIs
- [Stripe](https://stripe.com/) - Payment processing platform
- [PostgreSQL](https://www.postgresql.org/) - Robust relational database
- Coding Temple - For the foundational training

## 📧 Contact

Your Name - [@yourtwitter](https://twitter.com/yourtwitter)

Project Link: [https://github.com/yourusername/restaurant-pos](https://github.com/yourusername/restaurant-pos)

Portfolio: [https://yourportfolio.com](https://yourportfolio.com)

---

**Built with ❤️ by [Your Name]**

*This project was created as part of my backend development portfolio to demonstrate expertise in FastAPI, real-time systems, payment processing, and production-ready API design.*
