# Website Files

This is where you should place your website files.

## What to put here:

1. **index.html** - Your main HTML file (required)
2. **CSS files** - Your stylesheets (optional)
3. **JavaScript files** - Your scripts (optional)
4. **Images** - Your images and assets (optional)
5. **Other assets** - Any other files your website needs

## Example structure:
```
www/
├── index.html
├── styles.css
├── script.js
├── images/
│   ├── logo.png
│   └── background.jpg
└── assets/
    └── fonts/
```

## Important:
- Make sure your main HTML file is named `index.html`
- All file paths in your HTML should be relative to this `www` folder
- The `index.html` file will be the entry point for your Android app

## After adding your files:
1. Commit and push your changes to GitHub
2. The GitHub Actions workflow will automatically build your APK
3. Download the APK from the releases or artifacts section
