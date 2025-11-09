# 🎮 BattleArena Starter - Multiplayer Gaming API

A complete, production-ready multiplayer gaming platform built with FastAPI, PostgreSQL, and Docker. This is the **starter version** - clean, simple, and educational.

---

## 🎓 Getting Started - Step by Step

Follow these steps to learn how to run the application in different ways, from simple to advanced!

### **Step 1: Run the App Manually (Terminal)**

This is the simplest way - run everything directly on your computer!

#### **Prerequisites:**
- Python 3.11+ installed
- PostgreSQL installed and running locally
- pip (Python package manager)

#### **Setup:**

1. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Start PostgreSQL database:**
   ```bash
   # On macOS (if installed via Homebrew):
   brew services start postgresql
   
   # On Linux:
   sudo systemctl start postgresql
   
   # Or use Docker to run just the database:
   docker run -d --name battlearena-db \
     -e POSTGRES_DB=battlearena \
     -e POSTGRES_USER=admin \
     -e POSTGRES_PASSWORD=secret \
     -p 5432:5432 \
     postgres:15-alpine
   ```

3. **Create the database (if it doesn't exist):**
   ```bash
   # Connect to PostgreSQL
   psql -U admin -h localhost
   
   # Create database
   CREATE DATABASE battlearena;
   \q
   ```

4. **Set environment variable and run the app:**
   ```bash
   # Set database URL
   export DATABASE_URL="postgresql://admin:secret@localhost:5432/battlearena"
   
   # Run the FastAPI app
   uvicorn app.api:app --host 0.0.0.0 --port 8000 --reload
   ```

5. **Test it:**
   ```bash
   # Open in browser
   open http://localhost:8000/docs
   
   # Or test with curl
   curl http://localhost:8000/health
   ```

**✅ Success!** Your API is running manually. Press `Ctrl+C` to stop it.

---

### **Step 2: Run with Docker (Simple)**

Now let's containerize the app! Docker makes it easy to package everything together.

#### **Using the Simple Dockerfile:**

We've created `Dockerfile.simple` - a super easy-to-understand Dockerfile that shows Docker doesn't need to be complicated!

1. **Create a Docker network:**
   ```bash
   docker network create battlearena-network
   ```
   
   This creates a network so our containers can talk to each other!

2. **Build the Docker image:**
   ```bash
   docker build -f Dockerfile.simple -t battlearena-simple .
   ```

3. **Start PostgreSQL database:**
   ```bash
   docker run -d --name battlearena-db \
     --network battlearena-network \
     -e POSTGRES_DB=battlearena \
     -e POSTGRES_USER=admin \
     -e POSTGRES_PASSWORD=secret \
     -p 5432:5432 \
     postgres:15-alpine
   ```

4. **Run the app container:**
   ```bash
   docker run -d --name battlearena-api \
     --network battlearena-network \
     -p 8000:8000 \
     -e DATABASE_URL="postgresql://admin:secret@battlearena-db:5432/battlearena" \
     battlearena-simple
   ```
   
   **Note:** We use `battlearena-db` (the container name) instead of `localhost` because containers on the same network can talk to each other by name!

5. **Check it's working:**
   ```bash
   # View logs
   docker logs battlearena-api
   
   # Test the API
   curl http://localhost:8000/health
   
   # Open API docs
   open http://localhost:8000/docs
   ```

6. **Stop and clean up:**
   ```bash
   # Stop containers
   docker stop battlearena-api battlearena-db
   
   # Remove containers
   docker rm battlearena-api battlearena-db
   
   # Remove network
   docker network rm battlearena-network
   ```

**✅ Success!** You've containerized your app and learned about Docker networks! See how simple Docker can be?

---

### **Step 3: Run with Docker Compose (Complete System)**

Docker Compose orchestrates multiple services together - perfect for running the app AND simulator!

1. **Start everything:**
   ```bash
   docker-compose up -d
   ```
   
   This starts:
   - PostgreSQL database
   - BattleArena API
   - Traffic Simulator (auto-seeds data!)

2. **Wait for services to be ready (about 30 seconds):**
   ```bash
   # Check status
   docker-compose ps
   
   # View logs
   docker-compose logs -f
   ```

3. **Test the complete system:**
   ```bash
   # Health check
   curl http://localhost:8000/health
   
   # View player statistics (simulator auto-seeded data!)
   curl http://localhost:8000/api/stats/players | jq
   
   # Open interactive API docs
   open http://localhost:8000/docs
   ```

4. **View what's happening:**
   ```bash
   # Watch API logs
   docker-compose logs -f api
   
   # Watch simulator logs (generating traffic!)
   docker-compose logs -f simulator
   
   # Check database
   docker-compose exec db psql -U admin -d battlearena
   ```

5. **Stop everything:**
   ```bash
   docker-compose down
   ```

**✅ Success!** You now have the complete system running with Docker Compose!

---

## 🚀 Quick Start (All-in-One)

If you just want to get started quickly:

```bash
# Start everything
docker-compose up -d

# Wait 30 seconds, then:
open http://localhost:8000/docs
curl http://localhost:8000/api/stats/players | jq
```

**That's it!** You now have a complete gaming API with realistic traffic simulation. 🎉

---

## 📚 What You're Learning

This project teaches you:

### **Backend Development**
- **FastAPI**: Modern Python web framework with automatic API documentation
- **SQLAlchemy**: Database ORM with relationships and migrations
- **Pydantic**: Data validation and serialization
- **PostgreSQL**: Production-ready relational database

### **DevOps Fundamentals**
- **Docker**: Containerization - start simple, then learn advanced features
- **Docker Compose**: Multi-service orchestration
- **Health Checks**: Service monitoring and reliability
- **Environment Configuration**: 12-factor app principles

### **API Design**
- **RESTful Architecture**: Proper HTTP methods and status codes
- **Error Handling**: Comprehensive exception management
- **Data Validation**: Input sanitization and type safety
- **Documentation**: Auto-generated OpenAPI/Swagger docs

---

## 🏗️ System Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   FastAPI       │    │   PostgreSQL    │    │   Simulator     │
│   (Port 8000)   │◄──►│   (Port 5432)   │    │   (Traffic)     │
│                 │    │                 │    │                 │
│ • REST API      │    │ • 5 Tables      │    │ • Player Logins │
│ • 10+ Endpoints │    │ • Relationships │    │ • Match Events  │
│ • Auto Docs     │    │ • Indexes       │    │ • Transactions  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### **Core Components**

1. **BattleArena API** (FastAPI)
   - REST API with 10+ endpoints
   - Automatic request/response validation
   - Real-time statistics and analytics
   - Health monitoring

2. **PostgreSQL Database**
   - 5 core tables with proper relationships
   - Optimized indexes for performance
   - Persistent data storage

3. **Traffic Simulator**
   - Generates realistic gaming traffic
   - Automatically seeds database with test players
   - Simulates player behavior patterns
   - Tests system under load

---

## 📊 Database Schema

### **Core Tables**

| Table | Purpose | Key Fields |
|-------|---------|------------|
| `players` | User accounts | `username`, `level`, `total_points`, `account_balance` |
| `matches` | Game sessions | `match_type`, `status`, `start_time`, `duration_seconds` |
| `match_participants` | Player performance | `score`, `kills`, `deaths`, `joined_at` |
| `transactions` | In-game purchases | `item_type`, `amount`, `status`, `created_at` |
| `system_events` | System logging | `event_type`, `severity`, `message`, `timestamp` |

### **Relationships**
```
Players (1) ←→ (N) MatchParticipants ←→ (N) Matches
Players (1) ←→ (N) Transactions
Players (1) ←→ (N) SystemEvents
```

---

## 🔌 API Endpoints

### **Statistics & Analytics**
- `GET /api/stats/players` - Player engagement metrics
- `GET /api/stats/matches` - Match performance & crash rates  
- `GET /api/stats/revenue` - Revenue analytics
- `GET /api/leaderboard` - Top players ranking

### **Player Management**
- `POST /api/players/register` - Register new player
- `POST /api/players/login` - Record player login
- `GET /api/players/{id}` - Get player details

### **Match Management**
- `POST /api/matches/start` - Start new match
- `POST /api/matches/complete` - Complete match with results
- `POST /api/matches/crash` - Handle server crashes

### **Business Operations**
- `POST /api/transactions/create` - Process purchases
- `POST /api/system/event` - Log system events

### **System Health**
- `GET /health` - Health check with database connectivity
- `GET /` - API information and version

---

## 🎯 Key Features

### **Realistic Gaming Simulation**
- **Player Registration**: Creates accounts with unique usernames
- **Match Lifecycle**: Start → In Progress → Complete/Crash
- **Transaction Processing**: In-game purchases with 1% failure rate
- **Performance Tracking**: Scores, kills, deaths, duration

### **Production-Ready Code**
- **Error Handling**: Comprehensive exception management
- **Data Validation**: Pydantic models for all inputs/outputs
- **Database Optimization**: Proper indexes and relationships
- **Health Monitoring**: Service health checks and status reporting

### **Educational Value**
- **Clean Architecture**: Separation of concerns (models, schemas, API)
- **Best Practices**: Type hints, docstrings, configuration management
- **Real-World Patterns**: RESTful design, database relationships, error handling

---

## 🛠️ Development Workflow

### **Local Development**

```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f api

# Access database
docker-compose exec db psql -U admin -d battlearena

# Run simulator manually (includes auto-seeding)
python3 simulator/simulator.py
```

### **Testing the API**

```bash
# Health check
curl http://localhost:8000/health

# Player statistics
curl http://localhost:8000/api/stats/players | jq

# Register a new player
curl -X POST http://localhost:8000/api/players/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","email":"test@example.com","level":1}'

# View API documentation
open http://localhost:8000/docs
```

### **Database Exploration**

```bash
# Connect to database
docker-compose exec db psql -U admin -d battlearena

# Inside psql:
\dt                              # List tables
SELECT COUNT(*) FROM players;    # Count players
SELECT * FROM players LIMIT 5;   # Sample data
\q                               # Exit
```

---

## 📈 Understanding the Simulator

The simulator creates realistic gaming traffic:

### **Traffic Patterns**
- **Auto-Seeding**: Automatically creates 1000+ test players on startup
- **Player Logins**: Simulates user sessions
- **Match Events**: Creates and completes matches
- **Transactions**: Generates in-game purchases
- **System Events**: Logs errors and activities

### **Simulation Modes**
- **Normal**: Balanced traffic (default)
- **Slow**: Reduced load for debugging
- **Stress**: 5x traffic for load testing
- **Tournament**: 10x traffic for stress testing

### **Realistic Behavior**
- **Time-based Patterns**: Peak hours (6PM-11PM)
- **Failure Simulation**: 1% transaction failures, 2% match crashes
- **Player Progression**: Level advancement and point accumulation

---

## 🔧 Customization Guide

### **Adding New Endpoints**

Edit `app/api.py`:
```python
@app.get("/api/your-endpoint")
def your_endpoint(db: Session = Depends(get_db)):
    # Your logic here
    return {"message": "Hello World"}
```

### **Modifying Database Schema**

Edit `app/models.py`:
```python
class YourModel(Base):
    __tablename__ = 'your_table'
    id = Column(Integer, primary_key=True)
    name = Column(String(100))
```

### **Adjusting Simulator Behavior**

Edit `simulator/simulator.py`:
```python
# Change traffic patterns
def get_traffic_multiplier(self):
    hour = datetime.now().hour
    if 18 <= hour <= 23:  # Peak hours
        return 2.0  # 2x traffic
    return 1.0  # Normal traffic
```

---

## 🐛 Troubleshooting

### **Common Issues**

**API won't start:**
```bash
# Check database is running
docker-compose ps db
docker-compose logs db
```

**No data in database:**
```bash
# The simulator automatically seeds data when it starts
# Just make sure the simulator is running:
docker-compose up -d simulator

# Or restart the entire stack:
docker-compose down && docker-compose up -d
```

**Simulator can't connect:**
```bash
# Check API health
curl http://localhost:8000/health
docker-compose logs api
```

**Port conflicts:**
```bash
# Check what's using port 8000
lsof -i :8000
# Change port in docker-compose.yml if needed
```

---

## 📚 Learning Resources

### **Technologies Used**
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [SQLAlchemy ORM Guide](https://docs.sqlalchemy.org/)
- [PostgreSQL Tutorial](https://www.postgresql.org/docs/)
- [Docker Compose Reference](https://docs.docker.com/compose/)

### **API Design Principles**
- [RESTful API Design](https://restfulapi.net/)
- [HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [OpenAPI Specification](https://swagger.io/specification/)

### **Database Design**
- [Database Normalization](https://en.wikipedia.org/wiki/Database_normalization)
- [SQL Relationships](https://www.w3schools.com/sql/sql_join.asp)
- [Database Indexing](https://use-the-index-luke.com/)

---

## 🎓 What You've Built

This starter project demonstrates:

✅ **Modern Web Development**: FastAPI with automatic documentation  
✅ **Database Design**: Proper schema with relationships and indexes  
✅ **Containerization**: Docker with multi-stage builds and health checks  
✅ **API Design**: RESTful endpoints with proper error handling  
✅ **Realistic Testing**: Traffic simulation with multiple load patterns  
✅ **Production Readiness**: Health checks, logging, and monitoring  

---

## 🚀 Next Steps

### **Immediate Actions**
1. **Explore the API**: Open http://localhost:8000/docs
2. **Run the Simulator**: Watch realistic traffic generation
3. **Check the Database**: See how data is structured and related
4. **Modify the Code**: Add your own endpoints or features

### **Learning Extensions**
1. **Add Authentication**: Implement JWT tokens
2. **Create Tests**: Write unit and integration tests
3. **Add Caching**: Implement Redis for performance
4. **Deploy to Cloud**: Use AWS/GCP/Azure

### **Advanced Topics**
1. **Microservices**: Split into multiple services
2. **Event Streaming**: Add Apache Kafka
3. **Machine Learning**: Predict player behavior
4. **Real-time Features**: WebSocket connections

---

## 📄 Project Structure

```
BattleArena_Starter/
├── app/                    # FastAPI application
│   ├── api.py             # Main API with all endpoints
│   ├── models.py          # Database models (5 tables)
│   ├── schemas.py         # Request/response validation
│   ├── database.py        # Database connection
│   └── config.py          # Configuration management
├── simulator/             # Traffic simulation
│   └── simulator.py       # Main simulator logic (includes auto-seeding)
├── docker-compose.yml     # Multi-service orchestration
├── Dockerfile             # Production API container (multi-stage build)
├── Dockerfile.simple      # Simple API container (easy to understand!)
├── Dockerfile.simulator   # Simulator container
├── requirements.txt       # Python dependencies
└── init-db.sql           # Database initialization
```

---

## 🎯 Success Criteria

After working with this project, you should understand:

- ✅ How to build REST APIs with FastAPI
- ✅ Database design with SQLAlchemy ORM
- ✅ Containerization with Docker
- ✅ Multi-service orchestration
- ✅ API documentation and testing
- ✅ Realistic traffic simulation
- ✅ Production-ready code patterns

---

**🎉 Congratulations! You now have a solid foundation in modern web development and DevOps practices!**

For questions or issues, check the troubleshooting section or explore the code - it's designed to be educational and well-documented.
