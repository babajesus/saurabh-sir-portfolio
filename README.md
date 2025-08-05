# Professional Tech Portfolio

A modern, responsive portfolio website designed for senior technology professionals with 25+ years of experience. This portfolio showcases expertise, includes a blog section, newsletter subscription, and motivational videos.

## Features

- **Professional Design**: Clean, modern interface with smooth animations
- **Responsive Layout**: Works perfectly on desktop, tablet, and mobile devices
- **Interactive Elements**: Smooth scrolling, hover effects, and animations
- **Blog Section**: Showcase your thoughts and expertise
- **Newsletter Integration**: Collect email subscriptions
- **Video Gallery**: Display motivational and educational content
- **Experience Timeline**: Visual representation of your career journey
- **Contact Information**: Multiple ways for visitors to reach you

## File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and responsive design
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## Quick Start

1. **Download/Clone** the files to your local machine
2. **Open** `index.html` in your web browser
3. **Customize** the content as needed (see customization guide below)

## Customization Guide

### Personal Information

Edit the following sections in `index.html`:

#### Hero Section (Lines 35-50)
```html
<h1>John Doe</h1>
<h2>Senior Technology Executive</h2>
<p>25+ years of experience driving innovation and digital transformation in the tech industry</p>
```

#### Profile Picture
Replace the profile picture URL in the hero section:
```html
<img src="YOUR_PROFILE_PICTURE_URL" alt="Your Name" class="profile-pic">
```

#### About Section (Lines 60-80)
Update the about text and skills to match your expertise:
```html
<p>Your personal description here...</p>
<div class="skill-tags">
    <span class="skill-tag">Your Skill 1</span>
    <span class="skill-tag">Your Skill 2</span>
    <!-- Add more skills -->
</div>
```

#### Experience Timeline (Lines 90-130)
Replace with your actual work experience:
```html
<div class="timeline-item">
    <div class="timeline-content">
        <h3>Your Job Title</h3>
        <h4>Company Name</h4>
        <p class="timeline-date">Year - Year</p>
        <p>Job description and achievements</p>
    </div>
</div>
```

#### Blog Posts (Lines 140-180)
Update with your actual blog content:
```html
<article class="blog-card">
    <div class="blog-image">
        <img src="BLOG_IMAGE_URL" alt="Blog Title">
    </div>
    <div class="blog-content">
        <h3>Your Blog Title</h3>
        <p>Blog description...</p>
        <a href="BLOG_LINK" class="read-more">Read More</a>
    </div>
</article>
```

#### Videos Section (Lines 200-240)
Replace with your actual video content:
```html
<div class="video-card">
    <div class="video-thumbnail">
        <img src="VIDEO_THUMBNAIL_URL" alt="Video Title">
        <div class="play-button">
            <i class="fas fa-play"></i>
        </div>
    </div>
    <div class="video-content">
        <h3>Your Video Title</h3>
        <p>Video description...</p>
    </div>
</div>
```

#### Contact Information (Lines 250-280)
Update with your actual contact details:
```html
<div class="contact-item">
    <i class="fas fa-envelope"></i>
    <div>
        <h3>Email</h3>
        <p>your.email@example.com</p>
    </div>
</div>
```

### Styling Customization

#### Colors
Edit the color scheme in `styles.css`:
- Primary Blue: `#2563eb`
- Secondary Blue: `#1d4ed8`
- Text Color: `#333`
- Background: `#f8fafc`

#### Fonts
The portfolio uses Inter font from Google Fonts. You can change it by:
1. Replacing the Google Fonts link in the HTML head
2. Updating the font-family in CSS

### Adding Real Video Functionality

To add actual video playback, replace the video card click handlers in `script.js`:

```javascript
// Replace the alert with actual video player
document.querySelectorAll('.play-button').forEach(button => {
    button.addEventListener('click', (e) => {
        e.preventDefault();
        const videoCard = button.closest('.video-card');
        const videoUrl = videoCard.dataset.videoUrl; // Add data-video-url attribute
        
        // Open video in modal or new window
        window.open(videoUrl, '_blank');
    });
});
```

Then add video URLs to your HTML:
```html
<div class="video-card" data-video-url="YOUR_VIDEO_URL">
    <!-- video content -->
</div>
```

### Newsletter Integration

To connect the newsletter to a real service (like Mailchimp, ConvertKit, etc.):

1. Replace the form action in the HTML
2. Update the JavaScript form handler to submit to your service
3. Add proper error handling and success messages

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Tips

1. **Optimize Images**: Compress profile picture and blog/video thumbnails
2. **Use WebP Format**: Convert images to WebP for better performance
3. **Minimize HTTP Requests**: Combine CSS/JS files if needed
4. **Enable Caching**: Set up proper cache headers on your web server

## Deployment

### GitHub Pages
1. Create a new repository
2. Upload all files
3. Go to Settings > Pages
4. Select source branch (usually main)
5. Your site will be available at `https://username.github.io/repository-name`

### Netlify
1. Drag and drop the folder to Netlify
2. Your site will be deployed instantly
3. Get a custom domain if needed

### Vercel
1. Connect your GitHub repository
2. Vercel will automatically deploy
3. Get a custom domain and SSL certificate

## Support

For customization help or questions:
- Check the HTML comments for guidance
- Review the CSS classes for styling options
- Test on different devices and browsers

## License

This portfolio template is free to use and modify for personal and commercial projects.

---

**Note**: Remember to replace all placeholder content (John Doe, sample text, images) with your actual information before publishing your portfolio. 