# 🚀 BondUnity Web Hosting Platform

A free, modern web hosting platform - **Create, Manage, and Host your websites instantly!**

## ✨ Features

- **Free Forever** - No cost, unlimited hosting
- **Easy Project Creation** - Create projects in seconds
- **Drag & Drop File Upload** - Upload HTML, CSS, JS, and more
- **Code Viewer** - View and manage your files like GitHub
- **Custom Domains** - Use personalized domains (yourname.bondunity.app)
- **HTTPS Support** - Secure browsing always enabled
- **Real-time Management** - Manage all your projects from one dashboard

---

## 🚀 Quick Start

### 1. Access the Platform
- Navigate to `http://localhost:8000` (local) or your deployed URL
- Click the login button or sign up for a new account

### 2. Create Your First Project
- Go to **📁 Projects** section
- Click **+ New Project**
- Enter your project name and description
- Optionally add a README.md file
- Click **Create Project**

### 3. Upload Files
- Open your project
- Click **📤 Upload Files** button
- Select your HTML, CSS, JS, image files, etc.
- Files appear instantly in your project

### 4. Generate Project URL
- Click **📤 Send Caller** button
- A unique URL is generated (e.g., `myproject-abc123.bondunity.app`)
- Copy this URL

### 5. Host Your Website
- Go to **🌐 Host Platform**
- Paste your project URL
- Enter your custom domain name (e.g., `myawesomesite`)
- Click **✨ Host Website**
- Your site is now live at `myawesomesite.bondunity.app`!

---

## 📋 API Endpoints

### Projects
```
POST   /api/projects                    - Create a new project
GET    /api/projects                    - List all your projects
GET    /api/projects/{id}               - Get project details
DELETE /api/projects/{id}               - Delete a project
```

### Project Files
```
POST   /api/projects/{id}/files         - Upload file(s)
GET    /api/projects/{id}/files/{fid}   - View file content
DELETE /api/projects/{id}/files/{fid}   - Delete a file
```

### Project URL Generation
```
POST   /api/projects/{id}/generate-url  - Generate hosting URL
```

### Hosting Management
```
POST   /api/hosting/create              - Create hosting for a project
GET    /api/hosting/user/{id}           - List user's hosted sites
GET    /api/hosting/{domain}            - Get hosting info
PUT    /api/hosting/{id}                - Update hosting status
```

### Authentication
```
POST   /api/auth/register               - Create account
POST   /api/auth/login                  - Login
POST   /api/auth/guest                  - Guest login (24-hour access)
POST   /api/auth/send-otp               - Send one-time password
POST   /api/auth/verify-otp             - Verify OTP for login
POST   /api/auth/logout                 - Logout
```

---

## 📁 Project Structure

```
BondUnity/
├── app.py                 # FastAPI backend
├── index-hosting.html     # Hosting platform frontend
├── login.html             # Login/register page
├── bondunity.db          # SQLite database
├── projects/             # Uploaded project files
│   └── {user_id}/
│       └── {project_id}/
│           ├── index.html
│           ├── style.css
│           └── script.js
├── profiles/             # User profile data
└── uploads/              # General uploads
```

---

## 💾 Database Schema

### Projects Table
```sql
CREATE TABLE projects (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    project_name TEXT NOT NULL,
    description TEXT DEFAULT '',
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);
```

### Project Files Table
```sql
CREATE TABLE project_files (
    id TEXT PRIMARY KEY,
    project_id TEXT NOT NULL,
    file_name TEXT NOT NULL,
    file_type TEXT NOT NULL,
    file_content LONGTEXT,
    file_path TEXT,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);
```

### Hosted Sites Table
```sql
CREATE TABLE hosted_sites (
    id TEXT PRIMARY KEY,
    project_id TEXT NOT NULL,
    user_id TEXT NOT NULL,
    custom_domain TEXT UNIQUE,
    status TEXT DEFAULT 'active',
    created_at TEXT NOT NULL,
    hosted_url TEXT
);
```

---

## 🔒 Security Features

- **Authentication**: Secure session-based authentication
- **Authorization**: Users can only access their own projects
- **File Isolation**: Files stored in user-specific directories
- **CORS Enabled**: Safe cross-origin requests
- **Input Validation**: All inputs validated before processing

---

## 📱 Supported File Types

✅ **Web Files**
- HTML (.html)
- CSS (.css)
- JavaScript (.js)
- JSON (.json)

✅ **Images**
- PNG (.png)
- JPG/JPEG (.jpg, .jpeg)
- GIF (.gif)
- SVG (.svg)
- WebP (.webp)

✅ **Documents**
- Markdown (.md)
- Text (.txt)

✅ **All Other Files** (displayed as binary)

---

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.8+
- pip (Python package manager)

### Installation Steps

1. **Clone/Download the project**
   ```bash
   cd BondUnity
   ```

2. **Install dependencies**
   ```bash
   pip install fastapi uvicorn python-multipart
   ```

3. **Run the server**
   ```bash
   uvicorn app:app --reload --host 0.0.0.0 --port 8000
   ```

4. **Access the platform**
   - Open browser: `http://localhost:8000/login.html`
   - Or directly: `http://localhost:8000/index-hosting.html` (if logged in)

---

## 🌍 Deployment Options

### Option 1: Heroku (Recommended for Free)
```bash
git init
git add .
git commit -m "Initial commit"
heroku create your-app-name
heroku config:set PYTHONUNBUFFERED=1
git push heroku main
```

### Option 2: Railway
- Connect GitHub repo
- Select Python as runtime
- Auto-deployed on every push

### Option 3: Render
- Create new Web Service
- Connect GitHub repo
- Set start command: `uvicorn app:app --host 0.0.0.0`

### Option 4: Your Own Server
- SSH into your server
- Install Python and dependencies
- Run with systemd or PM2 for persistence

---

## 🔧 Configuration

### Environment Variables (Optional)
```bash
# Email (for OTP)
SMTP_HOST=your-smtp-server
SMTP_USER=your-email
SMTP_PASS=your-password

# Database
DB_PATH=bondunity.db

# Upload limits
MAX_FILE_SIZE=50MB
```

---

## ❓ FAQ

**Q: Can I use my own domain?**
A: Yes! Purchase a domain and point its DNS to our servers. Contact support for CNAME setup.

**Q: Is there a file size limit?**
A: Currently 50MB per file, 500MB per project (can be configured)

**Q: Can I delete a hosted site?**
A: Yes, you can disable hosting in the deployments section or delete the entire project.

**Q: What happens to my files?**
A: Your files are stored in our secure database and file servers. You can download/export anytime.

**Q: Can multiple people edit the same project?**
A: Currently per-user projects. Team features coming soon!

**Q: How do I update my website?**
A: Re-upload the updated files. Changes take effect immediately!

---

## 📞 Support

- **Email**: support@bondunity.app
- **Discord**: [Join Community](https://discord.gg/bondunity)
- **GitHub**: [Report Issues](https://github.com/bondunity/issues)

---

## 📜 License

BondUnity is free and open-source. See LICENSE file for details.

---

## 🎉 Built With

- **FastAPI** - Modern web framework
- **SQLite** - Lightweight database
- **HTML5/CSS3/JavaScript** - Frontend
- **WebSockets** - Real-time updates

---

## 🚀 Roadmap

- [ ] Team collaboration features
- [ ] Custom SSL certificates
- [ ] Analytics dashboard
- [ ] Custom domain CNAME setup
- [ ] Database hosting
- [ ] CI/CD integration
- [ ] API keys for programmatic uploads
- [ ] Rate limiting & quotas

---

**Happy hosting! 🎉**
