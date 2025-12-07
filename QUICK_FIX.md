# Quick Fix for Authentication Issue

## Problem
You're veerkamdar007, but Git is using cached credentials from "ChalsPatel"

## Solution: Clear Windows Credentials

### Step 1: Remove Old Credentials
1. Press `Win + R`
2. Type `control` and press Enter
3. Click "User Accounts" → "Credential Manager"
4. Click "Windows Credentials"
5. Look for entries like:
   - `git:https://github.com`
   - `github.com`
6. Click on each one and select "Remove"

### Step 2: Push Again
After removing credentials, try pushing again:
```bash
git push -u origin master
```

Git will now prompt you for credentials:
- **Username**: `veerkamdar007`
- **Password**: Use a Personal Access Token (not your password)

### Step 3: Get Personal Access Token (if needed)
If you don't have a token:
1. Go to GitHub.com → Settings → Developer settings
2. Personal access tokens → Tokens (classic)
3. "Generate new token (classic)"
4. Name: "Git Learning Week 1"
5. Select scope: `repo` (full control)
6. Generate token and COPY IT
7. Use this token as your password when Git prompts

### Alternative: Use Git Credential Manager
```bash
# This will prompt you to re-authenticate
git credential-manager erase https://github.com
git push -u origin master
```

Then enter:
- Username: `veerkamdar007`
- Password: Your Personal Access Token
