# GitHub Authentication Troubleshooting

## Error: Permission Denied (403)

If you get this error:
```
remote: Permission to veerkamdar007/git-learning-week1.git denied to ChalsPatel.
fatal: unable to access 'https://github.com/...': The requested URL returned error: 403
```

### Cause
Git is authenticating you with the wrong GitHub account credentials.

### Solutions

#### Option 1: Use Your Own Repository
Create the repository under **your own GitHub account** (ChalsPatel), not someone else's:
```bash
# Remove the incorrect remote
git remote remove origin

# Add the correct remote with YOUR username
git remote add origin https://github.com/ChalsPatel/git-learning-week1.git

# Push to your repository
git push -u origin master
```

#### Option 2: Update Credentials (Windows)
If you need to change which account Git uses:

1. **Remove old credentials:**
   - Press `Win + R`, type `control` and press Enter
   - Go to "User Accounts" → "Credential Manager"
   - Click "Windows Credentials"
   - Find entries for `git:https://github.com`
   - Delete them

2. **Re-authenticate:**
   ```bash
   git push -u origin master
   ```
   - Git will prompt for credentials
   - Enter the correct GitHub username and password/token

#### Option 3: Use Personal Access Token
GitHub now requires Personal Access Tokens instead of passwords:

1. **Create a token:**
   - Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
   - Click "Generate new token (classic)"
   - Give it a name: "Git Learning Project"
   - Select scopes: `repo` (full control of private repositories)
   - Click "Generate token"
   - **COPY THE TOKEN** (you won't see it again!)

2. **Use the token when pushing:**
   ```bash
   git push -u origin master
   ```
   - Username: Your GitHub username
   - Password: Paste the Personal Access Token (not your password)

#### Option 4: Use SSH Instead of HTTPS
This avoids credential issues:

1. **Generate SSH key (if you don't have one):**
   ```bash
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```

2. **Add SSH key to GitHub:**
   - Copy the public key:
     ```bash
     cat ~/.ssh/id_ed25519.pub
     ```
   - Go to GitHub → Settings → SSH and GPG keys → New SSH key
   - Paste the key and save

3. **Change remote to SSH:**
   ```bash
   git remote set-url origin git@github.com:YOUR_USERNAME/git-learning-week1.git
   git push -u origin master
   ```

## Verify Your Configuration

Check which account Git is using:
```bash
git config --global user.name
git config --global user.email
```

Check your remote URL:
```bash
git remote -v
```

## Recommended Solution

**For this learning project, use Option 1**: Create the repository under your own GitHub account (ChalsPatel) to avoid permission issues.
