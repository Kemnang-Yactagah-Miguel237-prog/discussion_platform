# DiscussHub — Discussion Platform
## AICI · BA2B · PHP/MySQL Project

### 📁 Project Structure
```
discussion_platform/
├── index.php               ← Homepage
├── database.sql            ← Run this first!
├── css/style.css           ← Dark theme stylesheet
├── js/main.js              ← Frontend scripts
├── includes/
│   ├── db.php              ← Database connection
│   ├── session.php         ← Login/logout helpers
│   ├── functions.php       ← Shared helper functions
│   ├── header.php          ← Shared HTML head + navbar
│   └── footer.php          ← Shared HTML footer
└── pages/
    ├── login.php           ← Screen 1: Login & Register
    ├── topics.php          ← Screen 2: Topics list + create
    ├── posts.php           ← Screen 3: Posts in a topic
    ├── comments.php        ← Screen 4: Comments on a post
    ├── search.php          ← Screen 5: Search
    └── profile.php         ← Screen 6: User profile
```

### 🚀 Setup in Laragon

1. Copy this folder to `C:\laragon\www\`
2. Start Laragon (Apache + MySQL)
3. Open phpMyAdmin → http://localhost/phpmyadmin
4. Create database `discussion_platform` (or run the SQL below)
5. Import `database.sql`
6. Open http://localhost/discussion_platform

### 🔑 Demo Credentials
| Username | Password   | Role  |
|----------|------------|-------|
| admin    | password   | Admin |
| miguel   | password   | User  |

### 🛠 VS Code — Recommended Extensions
- PHP Intelephense
- PHP Debug (with Xdebug)
- Bootstrap 5 Quick Snippets
- Auto Rename Tag
- Prettier
# discussion_platform
# discussion_platform
