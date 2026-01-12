# Dependency Audit Report
**Project:** Projet-de-calcul-des-revenus-de-netflix
**Date:** January 12, 2026
**Audited by:** Claude Code

---

## Executive Summary

This audit reveals **CRITICAL security vulnerabilities** in the project's dependencies. The Docker images in use are significantly outdated (3-7 years old) and contain multiple high-severity CVEs. **Immediate action is required** to upgrade dependencies and implement security best practices.

### Risk Level: 🔴 **CRITICAL**

---

## 1. Docker Images Analysis

### 🔴 Apache Spark (3.0.1-hadoop3.2) - **CRITICAL**

**Current Version:** `bde2020/spark-master:3.0.1-hadoop3.2` and `bde2020/spark-worker:3.0.1-hadoop3.2`
**Latest Version:** Apache Spark 3.5.x (as of 2024)
**Age:** ~4 years outdated

#### Critical Vulnerabilities:

1. **CVE-2022-33891** - Remote Code Execution (RCE)
   - **Severity:** CRITICAL
   - **Impact:** Arbitrary shell command execution as the Spark user
   - **Description:** HttpSecurityFilter allows impersonation and can execute arbitrary Unix shell commands
   - **Affected:** Spark 3.0.3 and earlier

2. **Cross-Site Scripting (XSS)**
   - **Affected:** Spark 3.2.1 and earlier
   - **Impact:** Arbitrary JavaScript execution in UI logs

3. **Encryption Key Recovery**
   - **Affected:** Spark 3.1.2 and earlier
   - **Impact:** Full encryption key recovery, allows offline plaintext traffic decryption

4. **Proxy-User Privilege Escalation**
   - **Affected:** Versions prior to 3.4.0
   - **Impact:** Execute code with submitting user privileges

#### Recommendations:
- ✅ **Upgrade to Spark 3.4.0 or later** (maintained versions)
- ✅ Consider using official Apache Spark Docker images or Bitnami Spark images
- ✅ Review and enable Spark ACLs if not already configured

---

### 🔴 Apache Kafka (2.11-2.0.0) - **CRITICAL**

**Current Version:** `wurstmeister/kafka:2.11-2.0.0` (Scala 2.11, Kafka 2.0.0)
**Latest Wurstmeister Version:** `wurstmeister/kafka:2.13-2.8.1` (last updated ~2021)
**Current Apache Kafka Version:** 3.x
**Age:** ~8 years outdated

#### Critical Vulnerabilities:

1. **CVE-2019-12399** - Plaintext Secret Exposure
   - **Affected:** Kafka 2.0.0, 2.0.1, 2.1.0, 2.1.1, 2.2.0, 2.2.1, 2.3.0
   - **Impact:** Externalized secrets exposed in plaintext in connector task configurations

2. **Transaction/Idempotent ACL Bypass**
   - **Affected:** Kafka 0.11.0.0 to 2.1.0
   - **Impact:** Manually crafted Produce requests can bypass ACL validation

3. **Timing Attack Vulnerabilities**
   - **Affected:** Kafka 2.0.0 through 2.8.0
   - **Recommendation:** Upgrade to 2.8.1 or higher, or 3.0.0+

#### Recommendations:
- ✅ **URGENT: Migrate away from wurstmeister/kafka** (no longer actively maintained since 2021)
- ✅ **Use Bitnami Kafka images** (`bitnami/kafka:latest`) or Apache Kafka official images
- ✅ Minimum upgrade to Kafka 2.8.1, preferably Kafka 3.x

---

### 🔴 Apache ZooKeeper (3.4.6) - **CRITICAL**

**Current Version:** `wurstmeister/zookeeper:3.4.6`
**Latest Version:** ZooKeeper 3.9.4 (current), 3.8.5 (stable)
**Age:** ~10 years outdated
**Status:** Version 3.4.6 is **NO LONGER SUPPORTED**

#### Critical Vulnerabilities:

1. **CVE-2018-8012** - No Authentication/Authorization in Quorum
   - **Severity:** HIGH
   - **Impact:** Arbitrary endpoints can join the cluster and propagate counterfeit changes
   - **Fixed in:** 3.4.10+, 3.5.3-beta+

2. **CVE-2017-5637** - DOS Attack on 4-Letter Words
   - **Impact:** CPU-intensive commands cause CPU utilization spikes

3. **CVE-2016-5017** - Buffer Overflow in C CLI Shell
   - **Affected:** ZooKeeper before 3.4.9 and 3.5.x before 3.5.3
   - **Impact:** Unspecified impact via long command strings

4. **CVE-2019-0201** - ACL Information Disclosure
   - **Affected:** ZooKeeper 1.0.0 to 3.4.13
   - **Impact:** Unsalted hash values disclosed via getACL() requests

5. **Recent CVEs (2024-2025):**
   - CVE-2025-58457: Insufficient permission check in AdminServer
   - CVE-2024-51504: Authentication bypass with IP-based auth
   - CVE-2024-23944: Information disclosure in persistent watcher handling

#### Recommendations:
- ✅ **URGENT: Upgrade to ZooKeeper 3.8.5 (stable) or 3.9.4 (current)**
- ✅ Use official Apache ZooKeeper images or Bitnami ZooKeeper
- ✅ Implement proper authentication and access controls

---

### 🟡 MongoDB (no version specified) - **MEDIUM RISK**

**Current Version:** `mongo` (unspecified - defaults to latest)
**Issue:** No version pinning leads to unpredictable deployments

#### Security Issues:

1. **No Authentication Configured**
   - Container runs with **default no authentication**
   - Exposed port 27017 accessible without credentials
   - **CRITICAL SECURITY RISK** if exposed to network

2. **No Version Pinning**
   - Using `image: mongo` without tag is bad practice
   - Can lead to breaking changes on rebuild

3. **Missing Security Configuration**
   - No root username/password set via environment variables
   - No `--auth` flag enabled
   - No TLS/SSL encryption configured

#### Recommendations:
- ✅ **Pin MongoDB version:** Use `mongo:8.0` or specific version tag
- ✅ **Enable authentication:**
  ```yaml
  environment:
    MONGO_INITDB_ROOT_USERNAME: admin
    MONGO_INITDB_ROOT_PASSWORD: <strong-password>
  command: ["--auth"]
  ```
- ✅ **Use secrets management** instead of environment variables in production
- ✅ **Network isolation:** Avoid exposing MongoDB port to public internet
- ✅ **Enable TLS/SSL** for data in transit

---

### 🟡 Mongo Express (no version specified) - **MEDIUM RISK**

**Current Version:** `mongo-express` (unspecified)
**Issue:** Admin interface exposed without proper security

#### Security Issues:

1. **No Version Pinning**
2. **No Authentication Configuration**
   - Missing `ME_CONFIG_BASICAUTH_USERNAME` and `ME_CONFIG_BASICAUTH_PASSWORD`
3. **Exposed Admin Interface**
   - Port 8081 accessible without credentials
4. **Always Restart Policy**
   - `restart: always` may not be appropriate for development

#### Recommendations:
- ✅ **Pin version:** `mongo-express:1.0.2` or latest stable
- ✅ **Configure authentication:**
  ```yaml
  environment:
    ME_CONFIG_BASICAUTH_USERNAME: admin
    ME_CONFIG_BASICAUTH_PASSWORD: <strong-password>
    ME_CONFIG_MONGODB_ADMINUSERNAME: admin
    ME_CONFIG_MONGODB_ADMINPASSWORD: <mongodb-password>
  ```
- ✅ **Remove from production** or restrict network access
- ✅ Consider removing `restart: always` for development environments

---

### 🟡 Jupyter PySpark Notebook (no version specified) - **MEDIUM RISK**

**Current Version:** `jupyter/pyspark-notebook` (unspecified)
**Issue:** No version pinning

#### Recommendations:
- ✅ **Pin version with specific tag** from [Docker Hub](https://hub.docker.com/r/jupyter/pyspark-notebook/tags)
- ✅ Use format: `jupyter/pyspark-notebook:python-3.11` or date-based tags
- ✅ **Configure password/token authentication:**
  ```yaml
  environment:
    JUPYTER_ENABLE_LAB: "yes"
    JUPYTER_TOKEN: <secure-token>
  ```

---

## 2. Python Package Dependencies Analysis

### Packages Used in Notebooks:

| Package | Used In | Notes | Recommendation |
|---------|---------|-------|----------------|
| `pandas` | Both notebooks | Core data manipulation | ✅ Keep, regularly update |
| `pymongo` | Pandas notebook | MongoDB driver | ✅ Keep, check for updates |
| `numpy` | Spark notebook | Numerical computing | ✅ Keep |
| `matplotlib` | Spark notebook | Plotting | ✅ Keep |
| `seaborn` | Spark notebook | Statistical visualization | ✅ Keep |
| `plotly` | Pandas notebook | Interactive plotting | ✅ Keep |
| `pyspark` | Spark notebook | Spark Python API | ⚠️ Version tied to container |

### Issues:

1. **No requirements.txt file**
   - Dependencies not documented
   - Difficult to reproduce environment
   - No version pinning

2. **Deprecated PyMongo Method**
   - Found in `chargement_données_Pandas.ipynb:30fa2797`
   - Uses `insert()` which is deprecated
   - Warning: "insert is deprecated. Use insert_one or insert_many instead"

3. **No Virtual Environment Management**
   - Packages installed globally in containers
   - No dependency isolation

#### Recommendations:
- ✅ **Create `requirements.txt`:**
  ```
  pandas>=2.0.0,<3.0.0
  pymongo>=4.0.0,<5.0.0
  numpy>=1.24.0,<2.0.0
  matplotlib>=3.7.0,<4.0.0
  seaborn>=0.12.0,<1.0.0
  plotly>=5.14.0,<6.0.0
  ```
- ✅ **Fix deprecated PyMongo code:**
  - Replace `client["Bitcoin"]["coursBTC"].insert({"caps":"killla"})`
  - With: `client["Bitcoin"]["coursBTC"].insert_one({"caps":"killla"})`
- ✅ **Add to Jupyter Dockerfile** to install specific versions

---

## 3. Unnecessary Bloat Analysis

### Identified Bloat:

1. **Commented-out code** in notebooks
   - Multiple cells with commented code that should be cleaned up
   - Examples: `chargement_données_Pandas.ipynb` cells with `#!pip3 install`, commented spark commands

2. **Unused Docker service resources**
   - Spark worker configured with 3G memory and 2 cores
   - May be oversized for development environment

3. **Duplicate/unused cells**
   - Empty cells in notebooks (e.g., cells `aa18f90d`, multiple empty cells at end of Pandas notebook)

4. **Large volumes of output** stored in notebooks
   - Notebook outputs include large data dumps
   - Increases file size significantly

#### Recommendations:
- ✅ **Clean notebooks:** Remove commented code and empty cells
- ✅ **Clear outputs before commit:**
  ```bash
  jupyter nbconvert --clear-output --inplace *.ipynb
  ```
- ✅ **Add `.gitattributes`:**
  ```
  *.ipynb filter=nbstripout
  ```
- ✅ **Review resource allocation** for Docker services based on actual usage
- ✅ **Consider removing mongo-express** from production deployments

---

## 4. Docker Compose Issues

### File: `ProjetBigDataM1/docker/docker-compose.yml`

1. **Line 5, 15:** Outdated Spark images
2. **Line 29:** Typo in service name: `pyspark-notebookk` (extra 'k')
3. **Line 41, 46:** Outdated Zookeeper and Kafka images
4. **Line 61, 68:** MongoDB images without version tags or authentication
5. **Line 69:** `restart: always` on mongo-express (dev tool)
6. **No health checks** defined for any services
7. **No resource limits** defined (memory, CPU)
8. **No networks defined** - all services on default network

---

## 5. Priority Action Plan

### 🔴 **CRITICAL - Immediate Action Required:**

1. **Replace Kafka and ZooKeeper images** with maintained alternatives
   - Switch to Bitnami or official Apache images
   - These have the highest severity vulnerabilities

2. **Upgrade Apache Spark** to 3.4.0+
   - Fixes critical RCE vulnerability

3. **Add MongoDB authentication**
   - Configure root username/password
   - Enable `--auth` flag

### 🟠 **HIGH Priority - Within 1 Week:**

4. **Pin all Docker image versions**
   - Replace `latest` and untagged images with specific versions

5. **Create requirements.txt** for Python dependencies

6. **Fix deprecated PyMongo code**

7. **Add security configurations** to docker-compose.yml

### 🟡 **MEDIUM Priority - Within 2 Weeks:**

8. **Clean up notebook code**
   - Remove commented code
   - Clear outputs
   - Delete empty cells

9. **Add health checks and resource limits**

10. **Implement proper secrets management**
    - Use Docker secrets or .env files (not committed to git)

11. **Create separate docker-compose files**
    - `docker-compose.yml` for development
    - `docker-compose.prod.yml` for production

### 🟢 **LOW Priority - Nice to Have:**

12. **Add network isolation** in docker-compose
13. **Implement TLS/SSL** for MongoDB
14. **Add monitoring and logging**
15. **Document deployment procedures**

---

## 6. Updated Configuration Files

See the following files that will be generated:
- `docker-compose.yml` - Updated with secure, modern versions
- `requirements.txt` - Python package dependencies
- `.env.example` - Template for environment variables
- `.gitignore` - Ensure secrets are not committed

---

## 7. Testing Recommendations

After applying updates:

1. **Test Spark connectivity:**
   ```bash
   docker-compose up -d spark-master spark-worker
   # Verify Spark UI at http://localhost:8080
   ```

2. **Test Kafka/ZooKeeper:**
   ```bash
   # Create test topic
   docker-compose exec kafka kafka-topics.sh --create --topic test --bootstrap-server localhost:9092
   ```

3. **Test MongoDB authentication:**
   ```bash
   docker-compose exec mongo mongosh -u admin -p <password>
   ```

4. **Run notebooks:**
   - Access Jupyter at http://localhost:8888
   - Re-run all cells to ensure compatibility

---

## 8. References and Sources

### Security Advisories:
- [Apache Spark Security](https://spark.apache.org/security.html)
- [Apache Spark CVE Details](https://www.cvedetails.com/vulnerability-list/vendor_id-45/product_id-38954/Apache-Spark.html)
- [Apache Kafka CVE List](https://kafka.apache.org/cve-list.html)
- [Apache Kafka Security Vulnerabilities](https://www.cvedetails.com/vulnerability-list/vendor_id-45/product_id-48980/Apache-Kafka.html)
- [ZooKeeper Security](https://zookeeper.apache.org/security.html)
- [Apache Zookeeper CVE Details](https://www.cvedetails.com/vulnerability-list/vendor_id-45/product_id-27453/Apache-Zookeeper.html)

### Docker Images:
- [MongoDB Docker Hub](https://hub.docker.com/_/mongo/)
- [Wurstmeister Kafka Docker](https://github.com/wurstmeister/kafka-docker)
- [Jupyter Docker Stacks](https://hub.docker.com/r/jupyter/pyspark-notebook/tags)

### Best Practices:
- [MongoDB Security Best Practices](https://codezup.com/mongodb-security-best-practices-sensitivity/)
- [How to make your MongoDB container more secure](https://dev.to/ndaidong/how-to-make-your-mongodb-container-more-secure-1646)

---

## Conclusion

This project contains **critical security vulnerabilities** that require immediate attention. The use of extremely outdated images (3-10 years old) exposes the system to well-documented exploits including:
- Remote Code Execution (Spark)
- Authentication bypass (ZooKeeper)
- Secret exposure (Kafka)
- Unauthorized database access (MongoDB)

The recommended updates in the next section will address these issues while maintaining compatibility with the existing codebase. All changes should be tested in a development environment before production deployment.

**Estimated effort:** 4-8 hours to implement all CRITICAL and HIGH priority recommendations.
