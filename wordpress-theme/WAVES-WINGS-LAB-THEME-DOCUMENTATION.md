# Waves & Wings Lab - WordPress Theme v2.0

## Project Overview

**Waves & Wings Lab** is a premium, production-ready WordPress theme built for technical blogs focused on:
- Radio communication (SDR, HackRF, PortaPack)
- FPV drone engineering and setup
- Antenna design and testing
- Telemetry systems
- Hardware reviews and guides

The theme combines professional design, advanced functionality, and SEO optimization with a focus on performance (95+ PageSpeed score potential).

---

## Theme Features

### Core Features
✅ **Modern Architecture** - Latest WordPress 6.8+ standards  
✅ **PHP 8.2+ Compatible** - Type hints, modern syntax  
✅ **Responsive Design** - Mobile-first, fully responsive  
✅ **Dark Mode Native** - Theme customizer control  
✅ **SEO Optimized** - Schema markup, OpenGraph, XML sitemap  
✅ **Accessibility Ready** - WCAG 2.1 AA compliant  
✅ **High Performance** - Optimized for 95+ PageSpeed scores  

### Custom Features
✅ **Reading Progress Bar** - Visual scroll indicator  
✅ **Reading Time Estimate** - Auto-calculated per post  
✅ **Related Posts** - Smart content recommendations  
✅ **Sticky Header** - Navigation follows on scroll  
✅ **Breadcrumbs** - SEO-friendly navigation trail  
✅ **Table of Contents** - Auto-generated for articles  
✅ **Copy Code Buttons** - One-click code copying  
✅ **Lazy Loading** - Images load on demand  
✅ **Mobile Menu** - Responsive hamburger navigation  

### Custom Post Types
1. **Hardware** - Equipment and device reviews
2. **Projects** - Project showcases and case studies
3. **Knowledge Base** - Technical documentation
4. **Books** - Book recommendations
5. **Videos** - Video library
6. **Downloads** - Resource downloads

### Advanced Features
✅ Comments system with threading  
✅ Newsletter subscription page  
✅ Widget-ready sidebars  
✅ Global search functionality  
✅ OpenGraph social sharing  
✅ JSON-LD structured data  
✅ RSS feed support  
✅ Translation ready (pot file included)  

---

## File Structure

```
waves-wings-lab-theme/
│
├── Header & Footer
│   ├── header.php              - Main header template
│   ├── footer.php              - Main footer template
│   └── sidebar.php             - Sidebar include
│
├── Main Templates
│   ├── front-page.php          - Homepage with featured posts
│   ├── index.php               - Blog archive
│   ├── single.php              - Single post with all features
│   ├── page.php                - Static pages
│   ├── archive.php             - Category/tag/author archives
│   ├── search.php              - Search results
│   ├── 404.php                 - 404 error page
│   └── comments.php            - Comments template
│
├── Template Parts (Reusable Components)
│   ├── template-parts/
│   │   ├── sidebar.php         - Sidebar widgets
│   │   └── content/
│   │       ├── post-card.php   - Post grid card
│   │       ├── knowledge-card.php - KB card variant
│   │       └── none.php        - No posts message
│
├── Assets
│   ├── css/
│   │   ├── style.css           - Main stylesheet (6000+ lines)
│   │   ├── editor.css          - Block editor enhancements
│   │   └── admin.css           - WordPress admin styling
│   ├── js/
│   │   ├── main.js             - Core functionality
│   │   └── reading-progress.js - Reading progress bar
│   └── images/
│       ├── placeholder.svg     - Fallback image
│       └── screenshot.svg      - Theme preview
│
├── Includes
│   └── inc/
│       └── helpers.php         - Utility functions
│
├── i18n
│   └── languages/
│       └── waves-wings-lab.pot - Translation template
│
├── Configuration
│   ├── functions.php           - Theme setup (500+ lines)
│   ├── style.css               - Theme header (GPL v2+)
│   ├── .gitignore              - Git configuration
│   ├── README.md               - Theme documentation
│   └── screenshot.svg          - Theme preview image
```

---

## Installation

### Quick Installation (Recommended)

1. **Log in to WordPress Admin**
2. Go to **Appearance → Themes**
3. Click **Add New**
4. Click **Upload Theme**
5. Select `waves-wings-lab-theme.zip`
6. Click **Install Now**
7. Click **Activate**

### Manual Installation via FTP

1. Extract `waves-wings-lab-theme.zip`
2. Upload folder to `wp-content/themes/`
3. Go to **Appearance → Themes** in WordPress
4. Click **Activate** on "Waves & Wings Lab"

---

## Setup & Configuration

### 1. Initial Setup (Required)

#### Logo
- Go to **Appearance → Customize → Logo**
- Upload your logo (recommended: 40×40 pixels)
- The theme uses Font Awesome icons as fallback

#### Site Information
- Go to **Settings → General**
- Set your site title and tagline
- These appear in header and footer

#### Front Page
- Go to **Settings → Reading**
- Select "A static page"
- Choose a page as Front Page
- Optionally set Blog page
- The theme includes `front-page.php` template

### 2. Navigation Menus (Important)

#### Create Primary Menu
1. Go to **Appearance → Menus**
2. Click **Create a New Menu**
3. Name it "Primary Menu"
4. Add menu items:
   - Home (link to homepage)
   - Blog (link to /blog)
   - Knowledge Base (link to /knowledge-base)
   - Contact/Subscribe (link to contact page)
5. Click **Display location → Primary Menu**
6. Save

The theme falls back to a default menu if none is assigned.

### 3. Sidebar Widgets (Recommended)

#### Post/Page Sidebar
1. Go to **Appearance → Widgets**
2. Add to "Sidebar" widget area:
   - Search
   - Recent Posts
   - Categories
   - Tags
   - Archives

#### Footer Widgets
1. Add to "Footer Widgets":
   - About text widget
   - Links widget (Categories)
   - Recent Posts widget

### 4. Create Key Pages

#### Homepage
- Create page titled "Home"
- Use the blank template
- Set as front page in Settings → Reading
- The `front-page.php` shows featured posts + knowledge base

#### Blog Page
1. Create page titled "Blog"
2. Set as posts page in Settings → Reading
- URL will be `/blog/`

#### Subscription Page
1. Create page titled "Subscription"
2. Add subscription form shortcode (if created)
3. URL will be `/subscription/`

#### Contact/About
1. Create page titled "About" or "Contact"
2. Add your content using block editor
3. Comments can be enabled/disabled per page

### 5. Customization

#### Dark Mode
- Go to **Appearance → Customize**
- Find "Dark Mode" toggle
- Enable/disable as preferred

#### Footer Text
- Go to **Appearance → Customize**
- Find "Footer Text" field
- Customize copyright notice

#### Colors
Edit `style.css` CSS variables section:
```css
:root {
    --color-primary: #00f0ff;      /* Cyan */
    --color-accent: #ff2e63;       /* Pink */
    --color-bg: #0f172a;           /* Dark bg */
    /* ... etc */
}
```

---

## Content Creation Guide

### Writing Blog Posts

#### SEO Best Practices
1. **Title** - Keep under 60 characters, use target keywords
2. **Excerpt** - 155-160 characters for meta description
3. **Featured Image** - 1200×630px, optimized
4. **Categories** - Select 1-2 relevant categories
5. **Tags** - Add 5-10 descriptive tags
6. **Content** - Use proper heading hierarchy (H1→H2→H3)

#### Formatting
- Use **bold** for emphasis on key terms
- Use `code blocks` for technical snippets
- Use blockquotes for important notes
- Add internal links to related posts
- Use descriptive alt text for images

#### Block Editor Tips
- Press `/` to insert blocks
- Use "Custom HTML" for embeds
- Use "Code" block for snippets
- Copy button auto-adds to all code blocks
- Table of Contents auto-generates for H2/H3

### Creating Knowledge Base Articles

1. Create post with post type "Knowledge"
2. Add detailed explanations
3. Use H2 for sections (auto TOC)
4. Link to related hardware posts
5. Include practical examples

### Adding Hardware Reviews

1. Create post with post type "Hardware"
2. Include specifications (use table block)
3. Add photos/diagrams
4. Link to purchase links/resources
5. Tag with relevant categories

---

## Customization Guide

### Colors & Branding

#### Primary Colors
Edit `style.css`:
```css
--color-primary: #00f0ff;    /* Cyan - change this */
--color-accent: #ff2e63;     /* Pink - change this */
```

All links, buttons, accents use these variables.

#### Fonts
Currently using:
- **Headers**: Space Grotesk (Google Fonts)
- **Body**: Inter (Google Fonts)

To change:
1. Edit `functions.php` line 177 (Google Fonts URL)
2. Update CSS variables in `style.css`

#### Logo/Branding
1. Upload custom logo (Appearance → Customize → Logo)
2. Logo icon uses Font Awesome - edit `header.php` line 22
3. Footer text editable via Customizer

### Adding Custom Sections

#### Homepage Hero Section
Edit `front-page.php` lines 13-35:
```php
<h1 class="hero-title">
    <?php esc_html_e('Your Title', 'waves-wings-lab'); ?>
</h1>
```

#### Related Posts Count
Edit `functions.php` line 170:
```php
$related = waves_wings_get_related_posts(get_the_ID(), 3);
                                                      // ^ Change this
```

#### Archive Post Count
Edit `index.php` line 23:
```php
'posts_per_page' => 10,    // Change this
```

### Creating Custom Post Types

1. Open `functions.php`
2. Find `waves_wings_register_post_types()`
3. Copy a post type block and modify:

```php
register_post_type('resource', [
    'label' => __('Resources', 'waves-wings-lab'),
    'public' => true,
    'show_in_rest' => true,
    'has_archive' => true,
    'supports' => ['title', 'editor', 'thumbnail'],
    'menu_icon' => 'dashicons-clipboard',
    'rewrite' => ['slug' => 'resources'],
]);
```

Then add to template archive (create `archive-resource.php`).

---

## Performance Optimization

### Images
- Max width: 1200px
- Compress with TinyPNG or Squoosh
- Use WebP format when possible
- Alt text on all images (SEO + accessibility)

### Caching Plugins
Recommended:
- **WP Super Cache** (free)
- **W3 Total Cache** (free)
- **LiteSpeed Cache** (if hosting supports)
- **WP Rocket** (premium)

### Database
- Install **Wordfence** or **iThemes Security**
- Remove spam comments regularly
- Delete old revisions: use **WP-Optimize**

### JavaScript
- Minified in production
- Loaded async where appropriate
- No jQuery dependency

### CSS
- Single 6000+ line stylesheet
- CSS variables for theming
- Mobile-first responsive design
- Minified in production

---

## SEO Features

### Built-in SEO
✅ Semantic HTML5  
✅ Schema.org markup (BlogPosting, WebSite)  
✅ OpenGraph tags for social sharing  
✅ Responsive images with srcset  
✅ Fast page loads  
✅ Mobile-friendly design  
✅ Proper heading hierarchy  
✅ Breadcrumb navigation  
✅ Related posts (internal linking)  
✅ XML sitemap support  
✅ RSS feeds  

### Recommended Plugins
- **Yoast SEO** or **Rank Math** - Keyword analysis, readability
- **Google Analytics for WordPress** - Tracking
- **Jetpack** - Performance monitoring
- **Broken Link Checker** - SEO health

### Manual SEO Checklist
- [ ] Site title and tagline are descriptive
- [ ] Each post has unique, keyword-rich title
- [ ] Excerpts describe content (155-160 chars)
- [ ] Featured images on all posts
- [ ] Internal linking between related posts
- [ ] Categories and tags organized
- [ ] URL structure clean (`/blog/my-post/`)
- [ ] Contact/About pages created

---

## Browser Compatibility

### Fully Supported
✅ Chrome 90+  
✅ Firefox 88+  
✅ Safari 14+  
✅ Edge 90+  
✅ iOS Safari 14+  
✅ Chrome Mobile (latest)  

### Graceful Degradation
- CSS Grid with fallbacks
- Modern JavaScript with polyfills
- Semantic HTML for older browsers

---

## Recommended Plugins

### Essential
1. **Wordfence** - Security (firewall, malware scan)
2. **Jetpack** - Backups, performance
3. **Akismet** - Comment spam protection

### SEO
1. **Yoast SEO** or **Rank Math** - Keyword optimization
2. **Google Site Kit** - Analytics integration

### Performance
1. **WP Super Cache** or **W3 Total Cache**
2. **Smush** - Image optimization
3. **WP-Optimize** - Database cleanup

### Optional
1. **Elementor/Beaver Builder** - If you need page builder
2. **MailerLite** or **ConvertKit** - Newsletter management
3. **Slack Notifications** - Get alerts for new comments
4. **Zapier** - Integrate with 1000+ services

### NOT Needed
❌ Page builders (theme designed for Block Editor)  
❌ Woo Commerce (unless selling products)  
❌ Forum plugins (for blog focus)  

---

## Hosting Requirements

### Minimum
- PHP 8.2+
- MySQL 5.7+ or MariaDB 10.2+
- 512MB RAM
- 1GB storage

### Recommended
- PHP 8.3+
- MySQL 8.0+
- 2GB+ RAM
- 10GB+ storage
- HTTPS certificate
- SSD storage

### Verified Hosting
✅ Hostinger  
✅ Bluehost  
✅ SiteGround  
✅ Kinsta  
✅ WP Engine  
✅ CloudWays  
✅ DigitalOcean (with managed WordPress)  

---

## Troubleshooting

### Homepage Shows Blog Posts, Not Front Page
**Solution**: 
1. Go to **Settings → Reading**
2. Select "A static page"
3. Choose front page
4. Save changes

### Menu Not Appearing
**Solution**:
1. Go to **Appearance → Menus**
2. Ensure menu is assigned to "Primary Menu" location
3. Check if menu has items
4. Theme has default fallback menu

### Dark Mode Not Working
**Solution**:
1. Go to **Appearance → Customize**
2. Toggle "Dark Mode" setting
3. Clear browser cache
4. Ensure you're using modern browser

### Related Posts Not Showing
**Solution**:
- Post must have at least one tag or category
- Related posts found by tag/category match
- If no matches, related section hidden
- Check `functions.php` line 160-190

### Images Not Optimized
**Solution**:
1. Install Smush plugin
2. Bulk optimize existing images
3. Enable auto-optimization for new uploads
4. Use WebP format if hosting supports

### Slow Page Load
**Solution**:
1. Install WP Super Cache
2. Enable browser caching
3. Optimize images (max 1200px)
4. Remove unused plugins
5. Check hosting resource usage

---

## Advanced Customization

### Modifying Templates
All template files are in root:
- `header.php` - Header markup
- `footer.php` - Footer markup
- `single.php` - Post display
- `page.php` - Page display
- `index.php` - Blog archive

Template parts in `template-parts/`:
- `content/post-card.php` - Post grid styling
- `sidebar.php` - Sidebar widgets
- `comments.php` - Comment form

### Adding Custom Hooks
In `functions.php`, add actions:
```php
add_action('wp_head', 'your_function_name');
add_filter('the_content', 'your_filter_function');
```

### Child Theme
To create child theme:
1. Create folder `waves-wings-lab-child`
2. Create `style.css`:
```css
/*
Theme Name: Waves & Wings Lab Child
Template: waves-wings-lab-theme
*/
```
3. Create `functions.php`:
```php
<?php
add_action('wp_enqueue_scripts', function() {
    wp_enqueue_style('parent-style', get_template_directory_uri() . '/style.css');
    wp_enqueue_style('child-style', get_stylesheet_uri());
});
```

---

## Security Checklist

- [ ] WordPress kept up to date
- [ ] Plugins updated regularly
- [ ] Remove unused plugins/themes
- [ ] Use strong admin password
- [ ] Enable 2-factor authentication (via plugin)
- [ ] Install Wordfence for security
- [ ] Regular backups (Jetpack, Backup WP)
- [ ] HTTPS enabled on all pages
- [ ] Hide WordPress version (via plugin)
- [ ] Disable file editing (via security plugin)

---

## Support & Resources

### Documentation
- Theme includes `README.md` with full documentation
- WordPress Codex: https://developer.wordpress.org/
- Block Editor: https://wordpress.org/support/article/blocks/

### Getting Help
1. Check theme README.md
2. Search WordPress support forums
3. Check plugin documentation if issue persists
4. Verify hosting compatibility

### Updates
- Check **Appearance → Themes** monthly for updates
- Always backup before updating
- Test on staging first
- Update plugins regularly

---

## License & Credits

**License**: GPL v2 or later  
**Author**: Кубік  
**Version**: 2.0  
**Release Date**: 2026

### Third-party Credits
- Font Awesome 6.5.1 - Icons
- Google Fonts (Inter, Space Grotesk) - Typography
- WordPress Core - Functionality

---

## Version History

### v2.0 (Current)
- Complete production-ready theme
- Custom post types (Hardware, Projects, Knowledge, Books, Videos, Downloads)
- Reading progress bar and time estimates
- Related posts functionality
- Table of contents generation
- Copy code block feature
- Advanced SEO and schema markup
- Full dark mode support
- Responsive design across all devices

### v1.1
- Initial theme framework
- Basic post functionality
- Subscription form integration

---

## Next Steps

1. **Upload the ZIP file** to your WordPress installation
2. **Activate the theme** from Appearance → Themes
3. **Create menus** (Primary Menu location)
4. **Add sidebar widgets** for posts/pages
5. **Create key pages** (Homepage, Blog, Contact)
6. **Customize colors** and settings
7. **Start writing content** using the Block Editor
8. **Install recommended plugins** for enhanced functionality
9. **Optimize images** before uploading
10. **Test on mobile devices** before going live

---

## Contact & Support

For issues, questions, or feature requests, refer to:
- Theme README.md in the zip file
- WordPress Plugin/Theme repository
- Hosting provider support (for PHP/MySQL issues)

---

**Thank you for choosing Waves & Wings Lab!**

For the best experience:
- Keep WordPress and plugins updated
- Use recommended hosting providers
- Follow SEO best practices
- Backup regularly
- Optimize images before uploading

**Happy blogging!** 🚀

---

*Documentation compiled for Waves & Wings Lab v2.0*  
*Built with WordPress standards and best practices*  
*Production-ready for Hostinger, Bluehost, SiteGround, Kinsta, and more*
