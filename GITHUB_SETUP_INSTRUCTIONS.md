# GitHub Setup Instructions

## Prerequisites

### 1. Install Git
If Git is not installed on your system, download and install it from:
- **Windows**: https://git-scm.com/download/win
- **Mac**: https://git-scm.com/download/mac
- **Linux**: Use your package manager (e.g., `sudo apt install git` on Ubuntu)

### 2. Create GitHub Account
If you don't have one, create a free account at: https://github.com

## Step-by-Step Setup

### Step 1: Configure Git (First time only)
Open Command Prompt or PowerShell and run:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Step 2: Initialize Repository
In your project directory, run:

```bash
# Navigate to your project directory
cd "D:\Crypto Impact of Central Bank Announcements"

# Initialize git repository
git init

# Add all files to staging
git add .

# Make initial commit
git commit -m "Initial commit: Central Bank Announcements Crypto Impact Analysis"
```

### Step 3: Create GitHub Repository
1. Go to https://github.com and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Fill in the repository details:
   - **Repository name**: `central-bank-crypto-impact-analysis`
   - **Description**: `Event study analysis of Federal Reserve announcements on cryptocurrency prices`
   - **Visibility**: Choose Public or Private
   - **DO NOT** initialize with README, .gitignore, or license (we already have these)

### Step 4: Connect Local Repository to GitHub
After creating the repository, GitHub will show you commands. Run these in your project directory:

```bash
# Add the remote repository (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/central-bank-crypto-impact-analysis.git

# Push your code to GitHub
git branch -M main
git push -u origin main
```

### Step 5: Verify Upload
1. Go to your repository on GitHub
2. You should see all your files:
   - `Central_Bank_Announcements_Crypto_Impact_Analysis.ipynb`
   - `The_Impact_of_Central_Bank_Announcements_on_Cryptocurrency_Prices.pdf`
   - `README.md`
   - `requirements.txt`
   - `.gitignore`

## Repository Structure

Your GitHub repository will contain:

```
central-bank-crypto-impact-analysis/
├── README.md                                          # Project documentation
├── requirements.txt                                   # Python dependencies
├── .gitignore                                         # Git ignore rules
├── Central_Bank_Announcements_Crypto_Impact_Analysis.ipynb  # Main analysis notebook
└── The_Impact_of_Central_Bank_Announcements_on_Cryptocurrency_Prices.pdf  # Research paper
```

## Future Updates

To update your repository with new changes:

```bash
# Add changes
git add .

# Commit changes
git commit -m "Description of changes"

# Push to GitHub
git push origin main
```

## Optional: GitHub Features to Enable

### 1. GitHub Pages (for hosting documentation)
- Go to repository Settings → Pages
- Select source as "Deploy from a branch"
- Choose "main" branch and "/ (root)" folder
- Your README will be available at: `https://YOUR_USERNAME.github.io/central-bank-crypto-impact-analysis`

### 2. Issues and Discussions
- Enable in repository Settings → General
- Allows for community interaction and bug reports

### 3. Releases
- Create releases for major versions of your analysis
- Go to repository → Releases → Create a new release

## Troubleshooting

### Common Issues:

1. **Authentication Error**: Use GitHub CLI or Personal Access Token
   ```bash
   # Install GitHub CLI
   winget install GitHub.cli
   
   # Authenticate
   gh auth login
   ```

2. **Large File Issues**: If PDF is too large, consider using Git LFS
   ```bash
   git lfs install
   git lfs track "*.pdf"
   git add .gitattributes
   git commit -m "Add LFS tracking for PDF files"
   ```

3. **Permission Denied**: Make sure you have write access to the repository

## Next Steps

After publishing:
1. Share the repository link with collaborators
2. Add topics/tags to make it discoverable
3. Consider adding a license file
4. Set up automated workflows if needed
5. Create issues for future enhancements

## Repository URL Format
Your repository will be available at:
`https://github.com/YOUR_USERNAME/central-bank-crypto-impact-analysis`

