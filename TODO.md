# BondUnity Project Management & Real Hosting (NEW TASK)

## Current Status: 🔄 Planning Phase

### ✅ Existing Features
- Files permanent (SQLite + FS)
- Auth (register/login/guest/OTP)
- Profile with skills/education logos
- Chat/WebRTC calls
- Supporter profiles

### 🔄 Implementation Steps

**Step 1: Backend - Add Projects Schema (app.py)**
```
[ ] 1a. CREATE TABLE projects (id, user_id, name, secure_code, recox, url, created_at)
[ ] 1b. CREATE TABLE project_files (id, project_id, filename, path, size, type)
[ ] 1c. /api/projects POST (create project with name, secure_code, recox=true)
[ ] 1d. /api/projects GET (list user projects)
[ ] 1e. /api/projects/{id} (details)
[ ] 1f. /api/projects/{id}/upload (upload to project)
[ ] 1g. /api/projects/{id}/files (list project files)
[ ] 1h. Auto-generate URL: projectname-{uuid}.BondUnity.cT (demo w/ ngrok)
```

**Step 2: Frontend - Files → New Project (index.html)**
```
[ ] 2a. Files panel: Replace "Upload file" → Green "New Project" button
[ ] 2b. NewProjectModal: Project Name, Secured Code?, Checkbox RecoX (default), Finalize button
[ ] 2c. After create → Show upload zone + "Generated URL: project.BondUnity.cT"
[ ] 2d. Project selector dropdown (list user projects → switch context)
```

**Step 3: Host-Platform Button & Page**
```
[ ] 3a. Sidebar below Friends → "Host Platform" button → panel-hostplatform
[ ] 3b. HostPlatform UI: Options grid + center "Paste URL" → Convert button
[ ] 3c. Generate `projectname.BondUnity.app` (Cloudflare Workers/Pages sim w/ ngrok/localtunnel)
[ ] 3d. Serve project files at /hosted/{domain}/ → index.html + static
```

**Step 4: Cloudflare Integration (Local Demo)**
```
[ ] 4a. ngrok/localtunnel for real URLs (http://abc123.ngrok.io → project.BondUnity.cT)
[ ] 4b. Backend serve static at /hosted/{project-slug} (nginx-like routing)
[ ] 4c. Real Cloudflare later (Workers/Pages API)
```

**Step 5: Testing & Polish**
```
[ ] Reload test (permanent)
[ ] New project → upload → URL → Host → live site
[ ] Multiple projects/files
```

**✅ PLAN APPROVED - STARTING IMPLEMENTATION**

**Step 1 - Backend (app.py):**
```
✅ 1a. Added projects, project_files, hosted_sites tables
🔄 1c-1h. Add project endpoints (/api/projects etc.)
```

**Step 1 - Backend (app.py):**
```
✅ 1a. Added projects, project_files, hosted_sites tables
✅ 1c. /api/projects POST (create)
✅ 1d. /api/projects GET (list)
✅ 1e. /api/projects/{id} GET (details)
✅ 1f. /api/projects/{id}/files/upload POST
✅ 1g. /api/projects/{id}/files GET (list)
🔄 1h. /hosted/{slug} static serving
```

**✅ BACKEND COMPLETE - READY FOR FRONTEND**

**Test Backend:**
```
curl -X POST http://localhost:8000/api/projects -H "Content-Type: application/json" -d '{"name":"TestSite"}' --cookie "token=YOUR_TOKEN"
→ Creates project + http://localhost:8000/hosted/testsite-abcd → LIVE!

Upload: POST /api/projects/{pid}/files/upload
```

**Next:** Step 2 Frontend (index.html)
```
✅ Backend APIs ready
🔄 Add "New Project" button/modal in Files panel
🔄 Project selector dropdown (switch personal/project files)
🔄 showProjectURL() toast after create
```




