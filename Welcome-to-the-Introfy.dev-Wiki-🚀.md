
**Introfy.dev** is a modern, open-source landing page generator designed for software projects, teams, and developers who want to showcase their work professionally, quickly, and with SEO optimization.

---

## 📚 Wiki Index

- [What is Introfy?](#what-is-introfy)
- [Installation](#installation)
- [Configuration](#configuration)
- [Release Management](#release-management)
- [Customization & Themes](#customization--themes)
- [Adding Documentation Pages](#adding-documentation-pages)
- [FAQ](#faq)
- [Support](#support)
- [License](#license)

---

## What is Introfy?

Introfy lets you create modern, accessible, and responsive landing pages for open source projects without writing any HTML, CSS, or JavaScript. Everything is configured through a single file: `introfy.config.js`.

---

## Installation

1. **Clone the repository**
    ```bash
    git clone https://github.com/BottyIvan/introfy.git
    cd introfy
    ```

2. **Install dependencies**
    ```bash
    npm install
    ```

3. **Start the project locally**
    ```bash
    npm run dev
    ```

---

## Configuration

The main configuration is done via the [`introfy.config.js`](../blob/main/introfy.config.js) file.  
See the [Configuration Guide](howto) page for details on all available options.

---

## Release Management

Releases and changelogs are managed through the [`public/releases.json`](../blob/main/public/releases.json) file.  
Update this file to display new versions and main changes.

---

## Customization & Themes

- Change colors, logo, and navigation via the `theme` section in `introfy.config.js`.
- Supports light/dark mode and Bootstrap icons.

---

## Adding Documentation Pages

Add `.md` files to the `src/pages/` folder to create new documentation, policy, or guide pages.  
Pages are automatically imported and accessible via dynamic routing.

---

## FAQ

Check the [FAQ](documentation#faq) section for answers to the most common questions.

---

## Support

Need help?  
- Open an issue on [GitHub](https://github.com/BottyIvan/introfy/issues)
- See the [Support](legal/support) page

---

## License

This project is licensed under the MIT License.  
See the [License](legal/license) page for details.

