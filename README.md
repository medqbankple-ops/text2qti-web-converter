# Text2QTI Web Converter

A web-based converter that transforms plain text quizzes into QTI format for Canvas LMS.

## 🌐 Live Demo

Once deployed to GitHub Pages, your converter will be available at:
`https://YOUR-USERNAME.github.io/text2qti-web-converter/`

## 📋 Features

- 📤 Drag-and-drop file upload
- ✍️ Direct text input
- 📝 Support for multiple question types:
  - Multiple Choice
  - Multiple Answers
  - Numerical Questions
- 🎨 Beautiful, modern interface
- 💾 Generates proper QTI 1.2 ZIP files
- 📚 Built-in example quiz and format guide

## 🚀 Deployment Instructions

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and sign in (or create an account)
2. Click the **+** button in the top right corner
3. Select **New repository**
4. Name it: `text2qti-web-converter` (or any name you prefer)
5. Make it **Public**
6. Click **Create repository**

### Step 2: Upload Files

#### Option A: Using GitHub Web Interface (Easiest)
1. On your new repository page, click **uploading an existing file**
2. Drag and drop **BOTH** files from this folder:
   - `index.html`
   - `README.md`
3. Click **Commit changes**

#### Option B: Using Git Command Line
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/text2qti-web-converter.git
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. In your repository, go to **Settings** (gear icon)
2. Scroll down to **Pages** in the left sidebar
3. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
4. Click **Save**
5. Wait 1-2 minutes for deployment

### Step 4: Access Your Site

Your site will be live at:
```
https://YOUR-USERNAME.github.io/text2qti-web-converter/
```

Replace `YOUR-USERNAME` with your actual GitHub username.

## 📖 How to Use the Converter

1. Open the web app in your browser
2. Upload a `.txt` file or paste quiz content directly
3. Click **"Convert to QTI"**
4. Download the generated `.zip` file
5. Import into Canvas:
   - Go to your Canvas course
   - Settings → Import Course Content
   - Select "QTI .zip file"
   - Choose your downloaded file
   - Click Import

## 📝 Quiz Format Example

```
Quiz title: My Quiz
Quiz description: A sample quiz

1. What is 2+3?
*a) 5
b) 6
c) 4

2. Which are prime numbers?
[*] 2
[*] 3
[ ] 4
[*] 5

3. What is the square root of 4?
= 2
```

## 🔗 Format Documentation

For complete format documentation, visit the original text2qti project:
[github.com/gpoore/text2qti](https://github.com/gpoore/text2qti)

## ⚠️ Limitations

This web-based converter supports basic quiz formats. For advanced features like:
- LaTeX math equations
- Executable code blocks
- Question groups
- Advanced feedback options

Please use the full Python CLI tool from the original text2qti repository.

## 📄 License

This converter is based on the text2qti format specification.

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for improvements!

---

**Note**: Always preview your quizzes in Canvas before publishing to students!
