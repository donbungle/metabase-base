# Metabase Environment

A complete Docker environment setup for Metabase based on the official documentation. This setup includes PostgreSQL for metadata storage and provides both quick start and production-ready configurations.

## 🚀 Quick Start

### Prerequisites
- Docker and Docker Compose installed
- Port 3000 and 5432 available on your machine

### Option 1: Quick Start with `docker run`
For testing purposes, run Metabase instantly with an embedded H2 database:

```bash
docker run -d \
  -p 3000:3000 \
  -v ~/.metabase-data:/metabase-data \
  -e MB_DB_FILE=/metabase-data/metabase.db \
  --name metabase \
  metabase/metabase
```

### Option 2: Production-Ready Setup (Recommended)
For better control, scalability, and persistence:

1. **Clone or download this project**

2. **Optional: Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your preferred passwords
   ```

3. **Start the services**
   ```bash
   docker-compose up -d
   ```

4. **Wait for initialization** (usually takes 1-2 minutes)

5. **Access Metabase**
   - Open your browser and go to: http://localhost:3000
   - Follow the setup wizard to create your admin account
   - Connect to your data sources

## 📁 Project Structure

```
metabase/
├── docker-compose.yml    # Docker Compose configuration
├── .env.example         # Environment variables template
├── prompt_context.md    # Original setup documentation
└── README.md           # This file
```

## 🔧 Configuration

### Environment Variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `METABASE_DB_USER` | PostgreSQL username | `metabase` |
| `METABASE_DB_PASS` | PostgreSQL password | `metabase_password` |
| `JAVA_TIMEZONE` | Timezone for Metabase | `UTC` |

### Services

- **metabase-app**: Main Metabase application (port 3000)
- **metabase-db**: PostgreSQL database for metadata storage (port 5432)

## 💾 Data Persistence

- **Metabase logs**: `~/.metabase/logs`
- **PostgreSQL data**: Docker volume `metabase_data`

Your dashboards, questions, and settings are automatically persisted.

## 🔄 Management Commands

### Start services
```bash
docker-compose up -d
```

### Stop services
```bash
docker-compose down
```

### View logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f metabase-app
```

### Update Metabase
```bash
docker-compose pull
docker-compose up -d
```

### Restart services
```bash
docker-compose restart
```

## 🔐 Security Recommendations

1. **Change default passwords** in `.env` or `docker-compose.yml`
2. **Use environment variables** instead of hardcoding secrets
3. **Restrict network access** if running in production
4. **Enable HTTPS** for production deployments

## 🧩 Additional Configuration

After initial setup, you can configure additional features through:
- Admin Panel → Settings
- SMTP for email notifications
- LDAP, SAML, Google Auth for SSO
- Scheduling for automated reports

## 📊 Connecting Data Sources

Metabase can connect to various databases including:
- PostgreSQL, MySQL, MongoDB
- BigQuery, Snowflake, Redshift
- Elasticsearch, ClickHouse
- And many more

Configure connections through the web interface after setup.

## 🆘 Troubleshooting

### Common Issues

**Port already in use:**
```bash
# Check what's using the port
sudo lsof -i :3000
# Change ports in docker-compose.yml if needed
```

**Database connection issues:**
- Ensure PostgreSQL container is running
- Check network connectivity between containers
- Verify credentials in environment variables

**Slow startup:**
- Wait 2-3 minutes for full initialization
- Check logs: `docker-compose logs metabase-app`

### Getting Help

- Check the official [Metabase documentation](https://www.metabase.com/docs/)
- View container logs for detailed error messages
- Ensure Docker and Docker Compose are up to date

## 📝 License

This setup is based on official Metabase Docker configurations. Check individual component licenses for details.