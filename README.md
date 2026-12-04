# WordPress Multi-Page Website with Blog (autosonthego.com)

A custom multi-page WordPress website developed from scratch with a blog section, custom theme development, and Gutenberg editor enhancements.
This project includes full front-end implementation, dynamic content management with Custom Fields, and integration of Gravity Forms, Yoast SEO, and accessibility improvements.

---

## 🚀 Live Website

[https://www.autosonthego.com/](https://www.autosonthego.com/)

---

## 📸 Preview

➡️ [Homepage Screenshot](./screenshots/homepage-first-screen.png)

---

## 🎥 Demo Video

The demo video shows page structure, and interactions.

➡️ [Demo Video](./demo-video/autos-on-the-go.mp4)

---

## 📝 Project Description

A multi-page WordPress website with a blog for a US and Canada car shipper. I built a **custom WordPress theme from scratch** based on a Figma design.

**Front-end and theme**
- I wrote the HTML/CSS (SCSS)/JavaScript front-end and integrated it into WordPress as a custom theme.
- The site was inherited from a page-builder setup (WPBakery). I built my own theme instead of working inside the builder and took care not to break the existing inner pages.

**Content management**
- Dynamic content is managed with **Advanced Custom Fields**.
- I created **custom Gutenberg elements** and a **custom page template**, so editors manage page content in the Gutenberg editor while the design structure stays intact.
- Forms run on **Gravity Forms**, including a form in the homepage hero.

**SEO and accessibility**
- SEO is handled with **Yoast SEO**.
- Accessibility improvements use **Accessibility by UserWay**.

**SEO recovery after a redesign**

Months after the redesign, the new service pages were still not indexed by Google. I checked robots.txt, the sitemap, meta robots and canonical tags and found a mismatch: the sitemap listed **21 pages while the site had 31**.

- Root cause: when the service URLs moved under `/services/`, the old canonical URLs stayed in the database. Yoast read them and dropped those pages from the sitemap.
- Fix: I removed the stale canonicals, set the correct ones and added 301 redirects. All **31 pages** returned to the sitemap.
- I also found that the same video and call-to-action blocks repeated on every page, which slowed indexing of the new pages.

The website was also fully populated with content and tested across devices for responsiveness.

---

## 🛠️ Technologies Used

**Platform and theme**
* WordPress
* Custom Theme Development (built from a Figma design)
* Gutenberg Editor (custom elements and page template)

**Content and forms**
* Advanced Custom Fields
* Gravity Forms

**SEO and accessibility**
* Yoast SEO (sitemap, canonical URLs, 301 redirects)
* Accessibility by UserWay

**Front-end and back-end**
* HTML5
* CSS3 / SCSS
* JavaScript
* PHP

---

## ⭐ Key Features

**Theme and editing**
* Custom WordPress theme built from scratch from Figma
* Multi-page structure with a blog
* Custom Gutenberg elements and a custom page template, so content stays editable without breaking the design
* Advanced Custom Fields for dynamic content

**Forms, SEO and accessibility**
* Gravity Forms integration, including a hero form on the homepage
* Yoast SEO setup
* SEO recovery: stale canonical URLs removed, correct canonicals and 301 redirects set, sitemap restored from 21 to all 31 pages
* Accessibility improvements with UserWay

**Delivery**
* Fully responsive layout, tested across devices
* Full content population

---

## 📂 Included Files

This repository contains:

* Key files of the custom WordPress theme
* Front-end source files (CSS, JS, HTML parts)
* Screenshot of the website
* Demo video

> WordPress core files and plugins are not included.

---

## 📌 Notes

This project is part of my professional WordPress developer portfolio.
