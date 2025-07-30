# leask.org.uk - Jekyll Site

This is my personal website, converted from a static HTML site to use Jekyll for better content management and blogging capabilities.

## Features

- **Jekyll-powered**: Static site generation with Jekyll
- **Blog Ready**: Built-in blogging with markdown support
- **SEO Optimized**: Enhanced meta tags and structured data
- **Responsive Design**: Mobile-friendly layout
- **Clean URLs**: Pretty permalinks for better SEO

## Structure

```
├── _config.yml          # Jekyll configuration
├── _layouts/            # HTML layouts
│   ├── default.html     # Default page layout
│   └── post.html        # Blog post layout
├── _includes/           # Reusable components
│   ├── head.html        # Head section
│   ├── header.html      # Header section
│   └── footer.html      # Footer section
├── _posts/              # Blog posts (markdown)
├── assets/              # Static assets
│   ├── stylesheets/     # CSS files
│   ├── images/          # Images
│   └── favicon/         # Favicon files
├── index.md             # Homepage content
├── blog.md              # Blog listing page
└── Gemfile              # Ruby dependencies
```

## Getting Started

### Prerequisites

- Ruby (2.6 or higher)
- RubyGems
- Bundler

### Installation

1. Install dependencies:
   ```bash
   bundle install
   ```

2. Build the site:
   ```bash
   bundle exec jekyll build
   ```

3. Serve locally:
   ```bash
   bundle exec jekyll serve
   ```

4. Visit `http://localhost:4000` to view the site

### Development

- **Add a new page**: Create a markdown file in the root directory with front matter
- **Add a blog post**: Create a markdown file in `_posts/` with the format `YYYY-MM-DD-title.md`
- **Modify layouts**: Edit files in `_layouts/` directory
- **Update styles**: Modify `assets/stylesheets/style.css`

### Deployment

The site can be deployed to any static hosting service:

- **GitHub Pages**: Push to a repository and enable GitHub Pages
- **Netlify**: Connect your repository for automatic deployments
- **Vercel**: Import your repository for automatic deployments

## Configuration

Key settings in `_config.yml`:

- `title`: Site title
- `description`: Site description
- `url`: Site URL
- `author`: Author information
- `plugins`: Jekyll plugins

## Content Management

### Front Matter

All pages and posts use YAML front matter:

```yaml
---
layout: default
title: "Page Title"
description: "Page description"
---
```

### Blog Posts

Blog posts are stored in `_posts/` with the filename format:
`YYYY-MM-DD-title.md`

Example:
```yaml
---
layout: post
title: "My Blog Post"
date: 2024-12-19
description: "Post description"
categories: [general]
---
```

## License

This project is open source and available under the [MIT License](LICENSE). 