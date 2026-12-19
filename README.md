# 1. Initialize a local Git repository
git init

# 2. (Optional) Ignore the compiled binary so only source code is uploaded
echo "program" > .gitignore

# 3. Stage all files and commit them
git add .
git commit -m "Initial commit: C modular project"

# 4. Rename the main branch and link your GitHub repository
git branch -M main
git remote add origin https://github.com

# 5. Upload your code to GitHub
git push -u origin main
