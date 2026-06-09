# GitHub Pages is a service provided by GitHub that allows you to host websites directly from your GitHub repositories. It's a great way to showcase your projects, create documentation, or even host a personal blog. Here are some key points about GitHub Pages:

### Features of GitHub Pages:
- **Free Hosting**: GitHub Pages offers free hosting for your static websites.
- **Custom Domains**: You can use custom domains for your GitHub Pages site.
- **Jekyll Integration**: GitHub Pages supports Jekyll, a static site generator, making it easy to create and manage your site.
- **Version Control**: Since your site is hosted from a GitHub repository, you can use Git's version control features to manage changes to your site.

### How to Set Up GitHub Pages:
1. **Create a Repository**: Start by creating a new repository on GitHub. You can name it anything you like, but if you want to use the default GitHub Pages URL (username.github.io), name the repository `username.github.io`.
2. **Add Content**: Add your HTML, CSS, JavaScript, and other files to the repository.
3. **Enable GitHub Pages**: Go to the repository settings, scroll down to the "GitHub Pages" section, and select the branch you want to use for GitHub Pages (usually `main` or `master`).
4. **Customize Your Site**: You can customize your site using Jekyll or other static site generators. GitHub Pages supports various themes and plugins.

### Example Workflow:
1. **Create a Repository**:
   ```sh
   git init my-website
   cd my-website
   echo "Hello, GitHub Pages!" > index.html
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/username/my-website.git
   git push -u origin main
   ```
2. **Enable GitHub Pages**:
   - Go to the repository settings on GitHub.
   - Scroll down to the "GitHub Pages" section.
   - Select the `main` branch and save.

### Resources:
- GitHub Pages Documentation
- Jekyll Documentation
- This is demo for change....

[Create First Pipeline](https://learn.microsoft.com/en-us/azure/devops/pipelines/create-first-pipeline?view=azure-devops&tabs=net%2Cbrowser)