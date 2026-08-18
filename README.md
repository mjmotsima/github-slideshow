# 🗄️ GitHub Slideshow & Oracle Database Resources

<div align="center">

![Oracle Database](https://img.shields.io/badge/Oracle-Database%2011g-red?style=for-the-badge&logo=oracle)
![Documentation](https://img.shields.io/badge/Status-Live-brightgreen?style=for-the-badge)
![Last Updated](https://img.shields.io/badge/Updated-2026--08--18-blue?style=for-the-badge)

</div>

## 📚 Featured: Oracle Database 11g Administration Guide

A comprehensive, production-ready guide for Oracle database administrators with visual diagrams, step-by-step procedures, and practical solutions to common problems.

### 🎯 Quick Links
- 📖 **[View the Complete Guide](Oracle_11g_Administration_Guide.md)** - Full reference documentation
- 🔍 **[Browse Pull Request](https://github.com/mjmotsima/github-slideshow/pull/2)** - See the implementation

### 📊 What's Inside
- ✅ **Oracle Fundamentals** - Architecture, components, memory structures
- ✅ **Installation & Setup** - Complete step-by-step installation guide
- ✅ **Administration Basics** - Start/stop, users, tablespaces, database lifecycle
- ✅ **Monitoring & Management** - Health checks, performance tracking, EM usage
- ✅ **10 Common Problems Solved** - Real-world issues with detailed solutions
- ✅ **Performance Tuning** - Memory optimization, indexing, query tuning
- ✅ **Backup & Recovery** - RMAN, disaster recovery, flashback technology
- ✅ **Visual Diagrams** - 10+ flowcharts and architecture diagrams

### 🚀 Key Features
| Feature | Description |
|---------|-------------|
| 🏗️ Architecture Diagrams | Visual flowcharts of Oracle components |
| 🔍 Problem Resolution | Flowchart for troubleshooting issues |
| ⚡ Performance Optimization | Cycle-based tuning methodology |
| 🔐 Backup Strategy | Pyramid model for backup hierarchy |
| ✅ Daily Checklist | Morning, midday, and evening tasks |
| 📋 Best Practices | Critical, high, and medium priority guide |

### 💡 Quick Start Examples

**Check Database Health:**
```bash
sqlplus / as sysdba
SQL> SELECT STATUS FROM V$INSTANCE;
SQL> SELECT TABLESPACE_NAME, SUM(BYTES)/1024/1024 FROM DBA_DATA_FILES GROUP BY TABLESPACE_NAME;
```

**Backup Database:**
```bash
rman target /
CONFIGURE BACKUP RETENTION POLICY TO RECOVERY WINDOW OF 7 DAYS;
BACKUP DATABASE;
```

**Restore from Backup:**
```bash
rman target /
RESTORE DATABASE;
RECOVER DATABASE;
ALTER DATABASE OPEN RESETLOGS;
```

### 🎓 Learning Paths
- **Beginner**: Start with Oracle Database Fundamentals
- **Intermediate**: Progress to Database Administration Basics  
- **Advanced**: Master Performance Tuning and Backup & Recovery

---

## 📖 Original Learning Lab Repository

Welcome to your GitHub Learning Lab repository. This repository will be used during the different activities that I will be guiding you through. See a word you don't understand? We've included an emoji 📖 next to some key terms. Click on it to see its definition.

Oh! I haven't introduced myself...

I'm the GitHub Learning Lab bot and I'm here to help guide you in your journey to learn and master the various topics covered in this course. I will be using Issue and Pull Request comments to communicate with you. In fact, I already added an issue for you to check out.

![issue tab](https://lab.github.com/public/images/issue_tab.png)

I'll meet you over there, can't wait to get started!

This course is using the :sparkles: open source project [reveal.js](https://github.com/hakimel/reveal.js/). In some cases we've made changes to the history so it would behave during class, so head to the original project repo to learn more about the cool people behind this project.
