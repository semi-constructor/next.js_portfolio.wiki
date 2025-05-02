# 🎨 Customization Guide

This guide will help you personalize your Next.js Portfolio by modifying content, styles, and configurations.

---

### 1. 🧾 Update Personal Information

Your personal details are likely stored in the `config/` directory, possibly in a file like `siteConfig.ts` or `siteConfig.js`. Look for entries such as:

```ts
export const siteConfig = {
  name: "Your Name",
  title: "Frontend Developer",
  email: "you@example.com",
  socialLinks: {
    github: "https://github.com/yourusername",
    linkedin: "https://linkedin.com/in/yourusername"
  }
};
```

Update these fields with your own information to reflect your personal branding.

---

### 2. 📁 Edit Projects and Blog Content

Your projects and blog posts might be managed through the `app/` directory:

* **Projects**: Check for a file like `app/projects/page.tsx` or a similar path. You can add or modify project entries there.
* **Blog Posts**: Look for a `app/blog/` directory containing individual post files. Edit these files to update your blog content.

If your project uses a CMS or a headless CMS like Contentful or Sanity, refer to their respective configurations in the `lib/` or `config/` directories.

---

### 3. 🎨 Customize Styles

Your project utilizes Tailwind CSS, with configurations found in:

* `tailwind.config.js`: Modify this file to customize your theme, colors, fonts, and other Tailwind settings.
* `postcss.config.js`: Adjust PostCSS plugins if needed.

To change specific styles:

* Edit the corresponding components in the `components/` directory.
* Update global styles in the `styles/` directory if it exists.

---

### 4. 🌗 Theme Settings

If your portfolio supports light/dark mode toggling:

* Check for a theme context or provider in the `components/` directory, possibly named `ThemeProvider.tsx` or similar.
* Modify the default theme or toggle behavior as desired.

---

### 5. 📝 Update Page Content

Static pages like About, Contact, or Resume are typically located in the `app/` directory:

* `app/about/page.tsx`
* `app/contact/page.tsx`
* `app/resume/page.tsx`

Edit these files to update the content of your respective pages.

---

### 6. 🌐 Update Metadata & SEO

SEO configurations are often managed in the `next.config.js` file or within individual page components using the `<Head>` component:

```tsx
import Head from 'next/head';

<Head>
  <title>Your Name | Portfolio</title>
  <meta name="description" content="Portfolio of Your Name, a frontend developer." />
</Head>
```

Ensure each page has appropriate titles and meta descriptions for better SEO.

---

### 7. 📤 [Deployment](https://chatgpt.com/c/Deployment) Settings

Once customization is complete, you can deploy your portfolio:

* **Vercel**: Ideal for Next.js applications. Connect your GitHub repository and follow the deployment steps.
* **Other Platforms**: Refer to their documentation for deploying Next.js applications.

For detailed deployment instructions, proceed to the [Deployment](Deployment) page.
