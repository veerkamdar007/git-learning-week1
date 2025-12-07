# GitHub Setup Instructions

## Step 1: Create a New Repository on GitHub

1. Go to [GitHub](https://github.com) and log in to your account
2. Click the "+" icon in the top-right corner
3. Select "New repository"
4. Fill in the repository details:
   - **Repository name**: `git-learning-week1` (or your preferred name)
   - **Description**: "Learning Git fundamentals and best practices"
   - **Visibility**: Public or Private (your choice)
   - **DO NOT** initialize with README, .gitignore, or license (we already have these)
5. Click "Create repository"

## Step 2: Add Remote to Your Local Repository

After creating the repository, GitHub will show you a page with setup instructions. Use the following commands:

```bash
# Add the remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/git-learning-week1.git

# Verify the remote was added
git remote -v

# Push master branch to GitHub
git push -u origin master

# Push other branches
git push origin dev
git push origin feature/math-operations
git push origin feature/string-utils
git push origin feature/rebase-test

# Push all tags
git push origin --tags
```

## Step 3: Verify on GitHub

1. Refresh your GitHub repository page
2. You should see all your files, branches, and tags
3. Verify that the README.md displays correctly on the main page

## Step 4: Create Pull Requests (Optional)

To practice creating pull requests:

1. Go to your repository on GitHub
2. Click on "Pull requests" tab
3. Click "New pull request"
4. Select the branches to compare (e.g., `dev` → `master`)
5. Review the changes
6. Click "Create pull request"
7. Add a title and description
8. Click "Create pull request" again

## Alternative: Using SSH

If you prefer SSH over HTTPS:

```bash
# Add the remote using SSH
git remote add origin git@github.com:YOUR_USERNAME/git-learning-week1.git

# Then push as shown above
```

## Troubleshooting

- If you get authentication errors with HTTPS, you may need to use a Personal Access Token instead of your password
- If you get permission errors with SSH, ensure your SSH key is added to your GitHub account
- If remote already exists, remove it first: `git remote remove origin`
