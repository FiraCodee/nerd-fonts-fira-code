========================================
   FIRA CODE WEBSITE - README
========================================

Project: Fira Code Multi-Page Website
Version: 1.0
Description: A professional, modern, responsive website for Fira Code font
Technologies: HTML5, CSS3, JavaScript (Vanilla)

========================================
📁 FILE STRUCTURE
========================================

Firacode4/
│
├── index.html          - Home page with hero section and features
├── about.html          - About page with mission and vision
├── contact.html        - Contact page with Google Form integration
├── download.html       - Download page with installation guides
├── style.css           - All styling and responsive design
├── script.js           - Interactive features and animations
└── README.txt          - This file (setup and customization guide)

========================================
🚀 HOW TO RUN LOCALLY
========================================

1. SIMPLE METHOD (Double-click):
   - Navigate to the project folder
   - Double-click on "index.html"
   - The website will open in your default browser

2. LOCAL SERVER METHOD (Recommended):
   
   Using Python:
   - Open terminal/command prompt in project folder
   - Python 3: python -m http.server 8000
   - Python 2: python -m SimpleHTTPServer 8000
   - Open browser: http://localhost:8000
   
   Using Node.js (http-server):
   - Install: npm install -g http-server
   - Run: http-server
   - Open browser: http://localhost:8080
   
   Using VS Code:
   - Install "Live Server" extension
   - Right-click on index.html
   - Select "Open with Live Server"

3. LIVE DEPLOYMENT:
   - Upload all files to your web hosting
   - Or use GitHub Pages / Netlify / Vercel for free hosting

========================================
🎨 CUSTOMIZATION GUIDE
========================================

1. CHANGING COLORS:
   Open "style.css" and edit the :root section (lines 1-15):
   
   --color-primary: #EEEEEE;      (Light gray background)
   --color-secondary: #F7F6F1;    (Off-white background)
   --color-light: #FFFFFF;        (White)
   --color-dark: #222222;         (Dark text/elements)
   --color-accent: #5a67d8;       (Primary accent color)
   --color-accent-hover: #4c51bf; (Accent hover state)

2. REPLACING GOOGLE FORM LINK:
   Open "contact.html" and find line with the form URL:
   
   <a href="YOUR_GOOGLE_FORM_URL_HERE" 
      class="btn-form" 
      target="_blank">
   
   Replace with your own Google Form URL

3. CHANGING GITHUB REPOSITORY:
   Find and replace ALL instances of:
   https://github.com/FiraCodee/FiraCode
   
   With your own GitHub repository URL in:
   - index.html
   - about.html
   - contact.html
   - download.html

4. UPDATING DOWNLOAD LINK:
   In "download.html", find:
   
   <a href="https://firacode.org/download/" 
      class="btn-download-primary">
   
   Replace with your download link

5. CHANGING OFFICIAL WEBSITE LINK:
   In "index.html", find the hero button:
   
   <a href="https://firacode.org/" 
      class="btn btn-primary" 
      target="_blank">Visit Official Site</a>
   
   Replace with your official website URL

6. EDITING KEYWORDS AND INTERNAL LINKS:
   In "index.html", locate these keyword links:
   
   - "fira code" → https://firacode.org/
   - "firacode nerd font vscode" → https://firacode.org/fira-code-nerd-font...
   - "fira code arch" → https://firacode.org/how-can-i-install-firacode-font/
   
   Replace URLs as needed, but keep the link text natural in content

7. CHANGING FONTS:
   In "style.css", edit font families:
   
   --font-primary: 'Inter', sans-serif;
   --font-heading: 'Poppins', sans-serif;
   
   Also update Google Fonts link in all HTML files (<head> section)

8. EDITING TEXT CONTENT:
   Open any HTML file and edit the text between tags:
   - <h1>, <h2>, <h3> for headings
   - <p> for paragraphs
   - <li> for list items

9. ADDING SOCIAL MEDIA LINKS:
   In footer section of all pages, add new social icons:
   
   <a href="YOUR_SOCIAL_URL" class="social-link">
       <svg><!-- Add your icon SVG --></svg>
   </a>

10. MODIFYING NAVIGATION:
    In all HTML files, edit the <nav> section:
    
    <li><a href="your-page.html" class="nav-link">Your Page</a></li>

========================================
📱 RESPONSIVE DESIGN
========================================

The website is fully responsive with breakpoints at:
- Desktop: 1200px and above
- Tablet: 768px - 992px
- Mobile: Below 768px
- Small Mobile: Below 480px

Mobile navigation automatically converts to hamburger menu.

========================================
✨ FEATURES INCLUDED
========================================

1. Smooth scroll navigation
2. Mobile-responsive hamburger menu
3. Fade-in animations on scroll
4. Hover effects on buttons and cards
5. Sticky navigation bar
6. Double-click to copy code blocks
7. Dynamic footer year
8. Parallax hero effect (subtle)
9. Cross-browser compatible
10. SEO-friendly semantic HTML

========================================
🔧 JAVASCRIPT FEATURES (script.js)
========================================

- Mobile menu toggle
- Navbar scroll effects
- Smooth scrolling
- Intersection Observer animations
- Copy code functionality
- Auto-update footer year
- Performance optimizations (debouncing)

========================================
🎯 SEO OPTIMIZATION
========================================

Each page includes:
- Meta description tags
- Semantic HTML5 elements
- Proper heading hierarchy
- Alt text ready for images
- Clean URL structure
- Internal linking with keywords

To improve SEO further:
1. Add more descriptive meta tags
2. Include Open Graph tags for social sharing
3. Add schema markup for rich snippets
4. Optimize images (add images and use alt tags)
5. Create a sitemap.xml
6. Add robots.txt

========================================
🌐 BROWSER COMPATIBILITY
========================================

Tested and compatible with:
✓ Chrome (latest)
✓ Firefox (latest)
✓ Safari (latest)
✓ Edge (latest)
✓ Opera (latest)

========================================
📝 NOTES & TIPS
========================================

1. Always test locally before deploying
2. Use browser DevTools to debug (F12)
3. Optimize images before adding (use WebP format)
4. Keep backup of original files before editing
5. Test on multiple devices and screen sizes
6. Validate HTML/CSS using W3C validators
7. Use HTTPS when deploying live
8. Enable browser caching for better performance

========================================
🐛 TROUBLESHOOTING
========================================

Problem: Navigation menu not opening on mobile
Solution: Check if script.js is loaded correctly

Problem: Styles not applying
Solution: Clear browser cache (Ctrl+F5)

Problem: Links not working
Solution: Verify file paths are correct and case-sensitive

Problem: Animations not working
Solution: Ensure JavaScript is enabled in browser

Problem: Google Form button not working
Solution: Check if URL is correct and not blocked by browser

========================================
📞 SUPPORT & CUSTOMIZATION
========================================

For additional customization or support:
1. Check browser console for errors (F12)
2. Use browser DevTools to inspect elements
3. Refer to CSS comments for guidance
4. Test changes incrementally

========================================
🎨 COLOR PALETTE REFERENCE
========================================

Primary Colors:
- #EEEEEE (Light Gray) - Backgrounds
- #F7F6F1 (Off-White) - Alternate backgrounds
- #FFFFFF (White) - Cards and highlights
- #222222 (Dark Gray) - Text and dark elements

Accent Colors:
- #5a67d8 (Blue) - Primary actions
- #4c51bf (Dark Blue) - Hover states
- #333333 (Gray) - Body text
- #666666 (Light Gray) - Secondary text

========================================
📄 LICENSE
========================================

This website template is provided as-is for the Fira Code project.
Feel free to modify and use as needed.

Fira Code font is licensed under the SIL Open Font License.

========================================
🎉 ENJOY YOUR NEW WEBSITE!
========================================

Thank you for using this template. 
We hope it serves your needs well!

For questions or issues, refer to the documentation above.

Last Updated: 2024
