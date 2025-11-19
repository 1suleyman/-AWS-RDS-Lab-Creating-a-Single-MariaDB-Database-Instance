# 🗄️ AWS RDS Lab – Creating a Single **MariaDB** Database Instance

In this lab, I learned how to **create, inspect, and delete** a fully managed **MariaDB RDS instance** using the AWS Management Console.
The lab focused on using **Easy Create**, understanding **connection details**, and safely **cleaning up** cloud resources.

---

## 📋 Lab Overview

**Goal:**

* Launch a MariaDB RDS database using the **Easy Create** workflow
* Retrieve connection details such as **endpoint**, **port**, **resource ID**, and **master credentials**
* Understand how RDS simplifies database provisioning
* Safely delete the database instance to avoid unnecessary charges

**Learning Outcomes:**

* Navigate the AWS RDS console
* Understand the purpose of **Easy Create**
* Identify key RDS instance properties (endpoint, port, ID, status)
* Perform basic RDS lifecycle operations (create → verify → delete)

---

## 🛠 Step-by-Step Journey

### **Step 1 — Log Into AWS Console**

Used the credentials provided in the lab and navigated to the **AWS Management Console**.

---

### **Step 2 — Identify Supported RDS Engines**

The lab listed the RDS engines:

* MySQL
* MariaDB
* PostgreSQL
* Oracle
* Microsoft SQL Server

I confirmed this was correct.

---

### **Step 3 — Create a MariaDB Database Instance**

1. Open **RDS** in the AWS Console

2. Click **Create database**

3. Choose **Easy Create**

4. Select **MariaDB**

5. Set:

   * **DB instance size:** Free Tier
   * **DB identifier:** `my-meria-db-instance`
   * **Master username:** `admin`
   * Enable **Auto-generate password**

6. Leave all other settings as **default**

7. Click **Create database**

---

### **Step 4 — Retrieve Master Credentials**

Clicked **View connection details**
→ Copied and saved the **auto-generated master password** for later use.

---

### **Step 5 — Wait for DB Creation to Complete**

The instance stayed in **Creating** for a few minutes.
Once the status changed to **Available**, I proceeded.

---

### **Step 6 — Understand Easy Create**

**Question:** What is the purpose of Easy Create?
**Answer:**
✔️ It allows users to launch an RDS instance **quickly with preconfigured best-practice defaults**, requiring minimal setup.

---

### **Step 7 — Get Connection Details**

From the instance page **my-meria-db-instance**:

#### ✅ **Endpoint**

Example format:

```
my-meria-db-instance.xxxxxxxx.us-east-1.rds.amazonaws.com
```

#### ✅ **Port**

```
3306
```

#### ✅ **Resource ID**

Example format:

```
db-w5xxxxxxxxxx
```

---

### **Step 8 — Delete the RDS Instance (Cleanup)**

1. Select the DB instance
2. Click **Actions → Delete**
3. Uncheck:

   * ❌ Create final snapshot
   * ❌ Retain automated backups
4. Type `delete me` to confirm
5. Click **Delete**

🧹 Instance removed successfully.

---

## 🧠 Key Concepts Reinforced

| Concept                  | Explanation                                                      |
| ------------------------ | ---------------------------------------------------------------- |
| **RDS Easy Create**      | Simplifies setup with a one-click deployment using safe defaults |
| **Endpoint**             | The hostname used by applications to connect to the database     |
| **Port 3306**            | Default MariaDB/MySQL port                                       |
| **Resource ID**          | Unique internal AWS identifier for the DB instance               |
| **RDS Status Lifecycle** | Creating → Available → Deleting                                  |
| **Cleanup**              | Always delete unused resources to avoid charges                  |

---

## 💡 Notes / Tips

* **Easy Create** is perfect for learning and testing — for production, use **Standard Create** for full control.
* RDS generates **secure passwords** automatically — always store them safely.
* RDS instances take a few minutes to provision because AWS configures **storage, networking, backups, and monitoring** in the background.

---

## 🏁 End of Lab

Successfully:
✔️ Created a **MariaDB RDS instance**
✔️ Viewed key metadata (endpoint, port, ID)
✔️ Understood Easy Create
✔️ Cleaned up resources properly

This lab builds foundational RDS skills — essential for any AWS database-related project or exam.
