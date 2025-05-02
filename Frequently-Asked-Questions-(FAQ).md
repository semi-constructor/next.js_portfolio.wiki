# ❓ Frequently Asked Questions (FAQ)

This page addresses common questions and issues related to the **Next.js Portfolio** project. If you have a question that's not covered here, feel free to open an issue or contribute to the Wiki.

---

### 🧩 General

**Q: What is the purpose of this portfolio?**

A: This portfolio is designed to showcase your projects, skills, and experiences using a modern, responsive design built with Next.js and Tailwind CSS.

**Q: Can I use this portfolio for commercial purposes?**

A: Yes, this project is open-source and free to use for both personal and commercial purposes.

---

### ⚙️ Setup & Configuration

**Q: How do I install the project?**

A: Follow these steps:

1. Clone the repository:

   ```bash
   git clone https://github.com/cptcr/next.js_portfolio.git
   cd next.js_portfolio
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Run the development server:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000/](http://localhost:3000) in your browser to view the portfolio.

**Q: Where can I configure my personal information?**

A: Personal details are typically stored in the `config/` directory, possibly in a file like `siteConfig.ts` or `siteConfig.js`. Update the fields in this file to reflect your information.

**Q: How do I add or modify projects?**

A: Projects are usually managed through a data file or CMS integration. Check the `app/projects/` directory or a relevant data file where project entries are defined. Add or modify project objects as needed.

---

### 🎨 Customization

**Q: How can I change the theme or styling?**

A: The project uses Tailwind CSS for styling. You can customize the theme by editing the `tailwind.config.js` file. For component-specific styles, modify the corresponding files in the `components/` directory.

**Q: How do I add new pages or sections?**

A: To add a new page:

1. Create a new file in the `app/` directory, e.g., `app/new-page/page.tsx`.
2. Define your component within this file.
3. The new page will be accessible at `/new-page`.

---

### 🚀 Deployment

**Q: How do I deploy the portfolio to [Vercel](https://vercel.com/)?**

A: Vercel is the recommended platform for deploying Next.js applications. Here's how:

1. Sign in to [Vercel](https://vercel.com/) with your GitHub account.
2. Import your `next.js_portfolio` repository.
3. Configure project settings if necessary.
4. Deploy the project.

For detailed instructions, refer to the Deployment page.

**Q: Can I deploy this portfolio to other platforms?**

A: Yes, you can deploy to other platforms like Netlify, GitHub Pages, or your own server. However, some configurations may be required. For example, deploying to GitHub Pages involves setting the `output` property to `"export"` in `next.config.js` and adjusting the `basePath` accordingly.&#x20;

---

### 🛠️ Troubleshooting

**Q: I get a 404 error when navigating to a new page. What should I do?**

A: Ensure that the new page file is correctly placed in the `app/` directory and that the filename matches the desired route. Also, verify that the component is properly exported.

**Q: Styles are not applying as expected. How can I fix this?**

A: Check the following:

* Ensure that Tailwind CSS is correctly configured in `tailwind.config.js`.
* Verify that the necessary classes are applied to your components.
* Make sure that the `postcss.config.js` file includes Tailwind CSS as a plugin.

---

If you have further questions or encounter issues, feel free to open an issue on the [[GitHub repository](https://github.com/cptcr/next.js_portfolio/issues)](https://github.com/cptcr/next.js_portfolio/issues) or contribute to this Wiki.

---
