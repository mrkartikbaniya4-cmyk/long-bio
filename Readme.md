<div align="center">

# ⚡ **TSun Bio Update API**  

### 🚀 High-Speed Multi-Region Bio Updater for FF Social Service



![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)
![Flask](https://img.shields.io/badge/Flask-API-black?logo=flask)
![AES](https://img.shields.io/badge/AES-CBC-orange)
![Protobuf](https://img.shields.io/badge/Protocol%20Buffers-Google-blue)
![Version](https://img.shields.io/badge/Version-v1.3.0-green)

**Developed By:** `𝙎ค૯𝙀𝘿✘🫀 (CODER)`

</div>

---

<div align="center">


## ✨ **Overview**

</div>



TSun Bio Update API Is **fast**, **secure**, and **multi-region Api**  

Use AES-CBC encryption + Protobuf serialization For Update Free Fire Profile bio.  

&nbsp; 

- Speed ⚡  

- Security 🔐  

- Multi-Region Smart Routing 🌍  

- Clean JSON Output 🧼  

---

<div align="center">



## 🌟 **Features**



### 🔹 **Multi-Region Auto Routing**

</div>

Almost All Regions Server Support  

---

<div align="center">

## 🛠️ **Setup & Installation**

</div>

---

### 1️⃣ Clone Repository

```bash
git clone https://github.com/TSun-FreeFire/TSun-FF-Longbio-API.git
cd TSun-FF-Longbio-API

```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt

```

### 3️⃣ Run the Server

```bash
python app.py
```
---

### **2. Libraries Used**

| Library          | Purpose                          |
| ---------------- | -------------------------------- |
| **Flask**        | API Routing & handling           |
| **requests**     | Final POST request to FF servers |
| **pycryptodome** | AES-CBC encryption               |
| **protobuf**     | Binary serialization             |

---

## 🌐 **API Endpoint**

### **`GET /updatebio`**

### **Query Parameters**

| Parameter | Required | Description              |
| --------- | -------- | ------------------------ |
| `token`   | Yes      | JWT Token        |
| `bio`     | Yes      | New bio Txt           |
| `region`  | No       | IND, US, PK, ME, EU etc. |
---

## 🌍 **Region Mapping**



| Region(s)              | Base URL                                |
| ---------------------- | --------------------------------------- |
| IND                    | `client.ind.freefiremobile.com` |
| BR, US, SAC, NA        | `client.us.freefiremobile.com`  |
| Default (PK/EU/ME/ID…) | `clientbp.ggblueshark.com`      |

---

## 🧪 **Example Usage**
### **Example 1 – India Region**

```bash
https://localhost:5000/updatebio?token={token}&bio={bio}&region=IND"

```

### **Example 2 – Default (PK/EU/ME) Region**
```bash
https://localhost:5000/updatebio?token={token}&bio={bio}"

```
---

## ✅ **Successful Response (200)**

```json
{
"api_url": "clientbp.ggblueshark.com",
"bio_submitted": "❤️TEAM...",
"status_code": 200,
"success": true
}

```

---

## 👨‍💻 **Developer & Links**

| Platform        | Link                                                                               |
| ------------------------ | ---------------------------------------------------------------------------------- |
| **GitHub**               | [https://github.com/SaeedX302](https://github.com/SaeedX302)                       |
| **TikTok**               | [https://www.tiktok.com/@saeedxdie](https://www.tiktok.com/@saeedxdie)             |
| **Portfolio (Linktree)** | [https://linktr.ee/saeedxdie](https://linktr.ee/saeedxdie)                         |
| **Gravatar**             | [https://gravatar.com/cheerfuld27b01881a](https://gravatar.com/cheerfuld27b01881a) |

---

## 📝 **Changelog**

<details>

<summary><strong>Show Changelog</strong></summary>

| Date       | Version    | Changes                                           | Contributor             |
| ---------- | ---------- | ------------------------------------------------- | ----------------------- |
| 2025-11-15 | **v1.3.0** | Code cleanup, removed comments & blank lines      | 𝙎ค૯𝙀𝘿 |
| 2025-11-09 | **v1.2.0** | Response simplified: hostname only, truncated bio | 𝙎ค૯𝙀𝘿 |
| 2025-10-25 | **v1.1.0** | Multi-region URL mapping added                    | 𝙎ค૯𝙀𝘿 |
| 2025-10-21 | **v1.0.0** | Initial release of modular Flask API              | TSun |

</details>

---

<div align="center">

### **💛 Made with focus, Love & Tsust by TSun Studio**

</div>



