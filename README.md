# DIGITAL VAULT

DIGITAL VAULT es un repositorio de recursos digitales con una interfaz web de estilo Matrix, diseñado para organizar, consultar y descargar archivos desde una biblioteca centralizada.

🌐 **Live website:** https://vhtforge.github.io/digitalvault/

## ✨ Features

- **Automatic category detection:** Categories are generated from the folders inside `descargas/`.
- **Automatic file listing:** Files are discovered directly from the GitHub repository.
- **Dynamic catalog:** No need to manually register new files.
- **Search:** Find resources by filename.
- **Category filter:** Browse resources by category.
- **Direct downloads:** Download files directly from GitHub.
- **Matrix-inspired interface:** Dark background, neon green elements and animated digital rain.
- **GitHub Pages:** Public website hosting without requiring a separate server.

## 📁 Repository Structure

```text
digitalvault/
│
├── index.html
├── README.md
│
└── descargas/
    ├── Software/
    │   └── example.zip
    │
    ├── Manuals/
    │   └── example.pdf
    │
    ├── Scripts/
    │   └── example.zip
    │
    └── ROMs/
        └── example.zip
```

*The category names and example files above are illustrative.*

## ⚙️ How It Works

DIGITAL VAULT uses the public GitHub API to scan the repository and retrieve the available files.

1. The website queries the repository's Git tree.
2. It identifies the folders inside `descargas/`.
3. Each folder containing files becomes a category.
4. Files located directly inside each category are added to the catalog.
5. The website generates the category filters and download cards automatically.

**Important:** Only files directly inside each category folder are displayed. Nested folders are not scanned.

## ➕ Adding New Resources

To add a resource:

1. Open the repository on GitHub.
2. Navigate to the `descargas/` folder.
3. Open an existing category or create a new folder.
4. Upload your files directly into that folder.
5. Commit the changes.

The website will detect the new category or files automatically. No changes to `index.html` are required.

## 🛠️ Technologies

- HTML5
- CSS3
- JavaScript
- GitHub REST API
- GitHub Pages

## 🚀 Deployment

The website is hosted using **GitHub Pages**.

Repository: https://github.com/vhtforge/digitalvault

Website: https://vhtforge.github.io/digitalvault/

## 📌 Notes

- The repository must remain public for the website to access its files through the public GitHub API.
- GitHub API rate limits may apply.
- GitHub repository and file size limitations still apply.
- Empty folders are not detected because Git does not track empty directories.
- Only resources that are owned by the uploader, in the public domain, homebrew, or otherwise authorized for distribution should be published.

## 📄 License

Unless otherwise specified, the content of this repository is provided for personal archival and reference purposes. Individual files may have their own licenses or distribution terms.

---

**DIGITAL VAULT**  
*Preserving digital resources, one file at a time.*
