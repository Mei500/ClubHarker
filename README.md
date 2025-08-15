# ClubHarker - Fun, simple static site (independent high school project)

## Overview
ClubHarker is a lightweight, static web platform designed to aggregate and showcase posts from various Harker School clubs and organizations in one centralized location. The project aims to solve the common problem of community members having to follow dozens of different accounts or potentially missing important updates about school activities.

## 🌟 Features

- **Centralized Content Hub**: Access posts from multiple Harker clubs and organizations in a single location
- **Simple Directory**: Easy navigation to find specific club information
- **Club Spotlights**: Featured highlights of notable club activities and achievements
- **Mobile-Responsive Design**: Optimized viewing experience across different devices
- **Pagination**: Easily navigate through multiple posts

## 📚 Technologies

This project intentionally uses a lightweight, simple technology stack for maximum accessibility and ease of hosting:

- HTML5
- CSS3
- Vanilla JavaScript
- Designed for free hosting (e.g., Cloudflare R2 object storage)

No complex build tools or heavy frameworks are required, making the site fast to load and simple to maintain.

## 🔧 Setup Instructions

1. Clone or download this repository to your local machine
2. Open `home.html` in any modern web browser to view the site locally
3. Note the comment in `main.css` about background image URLs for local vs. remote environments
4. Populate your own content shortCodes in `contentcore.js` before deploying

```
/*
  The background-image URL requires the leading "/" for rendering from R2 (remote storage).
  However, the leading "/" must be removed for rendering on local environments.
*/
```

## 🌐 Deployment

For deploying this static site on Cloudflare:

1. Refer to the included `recipe_cf.txt` file for step-by-step instructions on:
   - Setting up DNS on Cloudflare
   - Creating and connecting R2 storage buckets
   - Configuring page redirects (from domain.com to domain.com/home.html)
   - Setting up SSL/TLS certificates
   - Managing email routing

The deployment process is designed to be simple and cost-effective, leveraging Cloudflare's R2 object storage for hosting static content. Nice bonus is that hosting static site on Cloudflare R2 has automatic visitor analytics.

## 📱 Usage

- Navigate between main sections using the navigation bar
- Browse club posts using the pagination controls
- Visit the directory to find specific clubs
- Check out spotlighted clubs and events

## 🚀 Future Improvements (while keeping site static/simple)

- Refine JavaScript code for improved robustness
- Add metadata (eg, caption text) to the content shortCodes
- Add search functionality to easily find specific clubs or posts (based on above metadata)
- Implement content filtering options
- Enhance accessibility features

## 📬 Contact

For questions or suggestions, contact: hello@clubharker.com

---

*Go Eagles!*