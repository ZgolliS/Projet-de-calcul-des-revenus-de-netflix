# Migration Guide: Upgrading Dependencies

This guide will help you migrate from the outdated dependencies to the secure, updated versions.

## ⚠️ Before You Begin

1. **Backup your data:**
   ```bash
   # Backup MongoDB data
   docker-compose exec mongo mongodump --out=/data/backup
   docker cp mongodb:/data/backup ./mongodb-backup-$(date +%Y%m%d)

   # Backup any important Kafka topics if needed
   ```

2. **Test in development first** - Do NOT apply to production without testing

3. **Review the changes** in `docker-compose.updated.yml`

---

## Step-by-Step Migration

### Step 1: Prepare Environment Variables

```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and set secure passwords
nano .env  # or use your preferred editor

# IMPORTANT: Generate strong passwords for:
# - MONGO_ROOT_PASSWORD
# - MONGO_EXPRESS_PASSWORD
# - JUPYTER_TOKEN
# - Cookie and session secrets
```

### Step 2: Stop Current Services

```bash
cd ProjetBigDataM1/docker
docker-compose down

# Optional: Remove old volumes (WARNING: This deletes data!)
# docker volume prune
```

### Step 3: Backup Current Configuration

```bash
# Backup current docker-compose.yml
cp docker-compose.yml docker-compose.yml.backup
```

### Step 4: Replace Docker Compose File

```bash
# Copy the updated configuration
cp ../../docker-compose.updated.yml docker-compose.yml

# Review the changes
diff docker-compose.yml.backup docker-compose.yml
```

### Step 5: Update .gitignore

Add to your `.gitignore` file:

```gitignore
# Environment variables
.env
.env.local
.env.*.local

# Docker volumes
**/volumes/

# Jupyter Notebook checkpoints
**/.ipynb_checkpoints/

# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
ENV/

# MongoDB backups
mongodb-backup-*/

# Jupyter outputs (optional - keeps notebooks clean)
*.ipynb
!*-clean.ipynb
```

### Step 6: Pull New Images

```bash
# Pull all the updated images
docker-compose pull
```

This will download:
- `bitnami/spark:3.5.0`
- `bitnami/zookeeper:3.9.3`
- `bitnami/kafka:3.6.1`
- `mongo:8.0`
- `mongo-express:1.0.2`
- `jupyter/pyspark-notebook:python-3.11`

### Step 7: Start Services

```bash
# Start services in detached mode
docker-compose up -d

# Watch logs to ensure everything starts correctly
docker-compose logs -f
```

### Step 8: Verify Services

```bash
# Check service status
docker-compose ps

# All services should show "Up" and "healthy"
```

**Test each service:**

1. **Spark Master UI:** http://localhost:8080
   - Should show Spark 3.5.0
   - Worker should be connected

2. **Jupyter Notebook:** http://localhost:8888
   - Use token from `.env` file
   - Should show Python 3.11 kernel

3. **Kafka:**
   ```bash
   # Create test topic
   docker-compose exec kafka kafka-topics.sh \
     --create \
     --topic test-topic \
     --bootstrap-server localhost:9092 \
     --partitions 1 \
     --replication-factor 1

   # List topics
   docker-compose exec kafka kafka-topics.sh \
     --list \
     --bootstrap-server localhost:9092
   ```

4. **MongoDB:**
   ```bash
   # Test authentication
   docker-compose exec mongo mongosh \
     -u admin \
     -p changeme123 \
     --authenticationDatabase admin

   # Inside mongosh:
   show dbs
   use database
   show collections
   ```

5. **Mongo Express:** http://localhost:8081
   - Login with credentials from `.env`
   - Should see databases and collections

6. **ZooKeeper:**
   ```bash
   docker-compose exec zookeeper zkCli.sh
   # Should connect without errors
   # Type 'quit' to exit
   ```

### Step 9: Update Jupyter Notebooks

The notebooks need minor updates for MongoDB authentication:

1. **Update connection strings:**

   **Old code:**
   ```python
   from pymongo import MongoClient
   client = MongoClient('mongo', 27017)
   ```

   **New code:**
   ```python
   from pymongo import MongoClient
   import os

   # Get credentials from environment or use defaults
   mongo_user = os.getenv('MONGO_ROOT_USER', 'admin')
   mongo_pass = os.getenv('MONGO_ROOT_PASSWORD', 'changeme123')

   # Connect with authentication
   client = MongoClient(
       'mongo',
       27017,
       username=mongo_user,
       password=mongo_pass,
       authSource='admin'
   )
   ```

2. **Fix deprecated PyMongo methods:**

   **In `chargement_données_Pandas.ipynb`:**

   Replace:
   ```python
   client["Bitcoin"]["coursBTC"].insert({"caps":"killla"})
   ```

   With:
   ```python
   client["Bitcoin"]["coursBTC"].insert_one({"caps": "killla"})
   ```

3. **Update PySpark connection** (if needed):

   The Spark connection should work with the new Bitnami image, but you may need to update the master URL in notebooks:

   ```python
   spark = SparkSession.builder \
       .appName("myApp") \
       .master("spark://spark-master:7077") \
       .config("spark.mongodb.input.uri", "mongodb://admin:changeme123@mongo:27017/database.collection?authSource=admin") \
       .config("spark.mongodb.output.uri", "mongodb://admin:changeme123@mongo:27017/database.collection?authSource=admin") \
       .config("spark.jars.packages", "org.mongodb.spark:mongo-spark-connector_2.12:10.0.0") \
       .getOrCreate()
   ```

### Step 10: Clean Up Notebooks

```bash
# Install nbstripout (optional but recommended)
pip install nbstripout

# Strip outputs from notebooks
jupyter nbconvert --clear-output --inplace ProjetBigDataM1/docker/work/*.ipynb

# Set up git filter (optional)
nbstripout --install
```

---

## Troubleshooting

### Issue: Services won't start

**Solution:**
```bash
# Check logs
docker-compose logs service-name

# Common issues:
# 1. Port conflicts - check if ports are already in use
netstat -tuln | grep -E '8080|8888|9092|27017|2181'

# 2. Permission issues with volumes
sudo chown -R 1000:1000 ./work
```

### Issue: MongoDB authentication fails

**Solution:**
```bash
# Recreate MongoDB with new credentials
docker-compose stop mongo
docker volume rm $(docker volume ls -q | grep mongo)
docker-compose up -d mongo

# Wait for MongoDB to initialize
docker-compose logs -f mongo
```

### Issue: Spark can't connect to MongoDB

**Solution:**
- Update MongoDB connector version in notebook
- Use correct connection string with authentication
- Example: `mongodb://user:pass@mongo:27017/db?authSource=admin`

### Issue: Kafka won't start

**Solution:**
```bash
# Check ZooKeeper is healthy first
docker-compose ps zookeeper

# If using KRaft mode, clear Kafka data
docker-compose stop kafka
docker volume rm $(docker volume ls -q | grep kafka)
docker-compose up -d kafka
```

### Issue: Jupyter token doesn't work

**Solution:**
```bash
# Get the token from logs
docker-compose logs pyspark-notebook | grep token

# Or set a new one
docker-compose exec pyspark-notebook jupyter server password
```

---

## Rollback Procedure

If something goes wrong:

```bash
# Stop new services
docker-compose down

# Restore backup configuration
cp docker-compose.yml.backup docker-compose.yml

# Restore MongoDB data (if backed up)
docker-compose up -d mongo
docker cp ./mongodb-backup-YYYYMMDD mongodb:/data/backup
docker-compose exec mongo mongorestore /data/backup

# Restart all services
docker-compose up -d
```

---

## Performance Tuning

After migration, you may want to adjust resources:

### Spark Configuration

In `docker-compose.yml`, adjust for your system:

```yaml
spark-worker:
  environment:
    - SPARK_WORKER_MEMORY=4G    # Increase if you have more RAM
    - SPARK_WORKER_CORES=4      # Increase based on CPU cores
  deploy:
    resources:
      limits:
        cpus: '4'
        memory: 6G
```

### MongoDB Configuration

For better performance:

```yaml
mongo:
  command: ["--auth", "--wiredTigerCacheSizeGB=1"]
  deploy:
    resources:
      limits:
        memory: 2G
```

### Kafka Configuration

For production workloads:

```yaml
kafka:
  environment:
    - KAFKA_CFG_NUM_PARTITIONS=3
    - KAFKA_CFG_DEFAULT_REPLICATION_FACTOR=1
    - KAFKA_CFG_LOG_RETENTION_HOURS=168  # 7 days
```

---

## Post-Migration Checklist

- [ ] All services are running (`docker-compose ps`)
- [ ] Health checks pass (all services show "healthy")
- [ ] Spark master UI accessible (port 8080)
- [ ] Jupyter notebooks accessible (port 8888)
- [ ] MongoDB authentication works
- [ ] Mongo Express accessible with credentials
- [ ] Kafka topics can be created and listed
- [ ] Notebooks updated with new connection strings
- [ ] Deprecated PyMongo code fixed
- [ ] Notebook outputs cleared
- [ ] `.env` file created and secured (not in git)
- [ ] `.gitignore` updated
- [ ] Data backed up
- [ ] Documentation updated

---

## Next Steps

1. **Review Security Settings** - Change all default passwords
2. **Set up Monitoring** - Consider adding Prometheus/Grafana
3. **Configure Backups** - Automate MongoDB backups
4. **Network Security** - Use Docker networks and firewall rules
5. **TLS/SSL** - Enable encryption for production
6. **Documentation** - Update your team's documentation

---

## Support

If you encounter issues not covered in this guide:

1. Check the official documentation:
   - [Bitnami Spark](https://github.com/bitnami/containers/tree/main/bitnami/spark)
   - [Bitnami Kafka](https://github.com/bitnami/containers/tree/main/bitnami/kafka)
   - [Bitnami ZooKeeper](https://github.com/bitnami/containers/tree/main/bitnami/zookeeper)
   - [MongoDB Docker](https://hub.docker.com/_/mongo)

2. Review the audit report: `DEPENDENCY_AUDIT_REPORT.md`

3. Check Docker logs: `docker-compose logs [service-name]`

---

**Good luck with the migration! 🚀**
