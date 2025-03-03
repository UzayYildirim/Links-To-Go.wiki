# Links To Go Wiki

<p align="center">
  <img src="https://i.ibb.co/21g826FC/Links-To-Go-Logo.png" alt="Links To Go Logo" width="300">
</p>

<p align="center">
Welcome to the Links To Go wiki! This guide will help you set up and customize your Links To Go page using the `config.js` file.
</p>

<p align="center">
  <img src="https://i.ibb.co/Gv8pnMmh/Links-To-Go-Demo.png" alt="Links To Go Demo" width="600">
</p>

## Index
- [What is Links To Go?](#what-is-links-to-go)
- [How to Set Up Your Profile](#how-to-set-up-your-profile)
  - [Basic Profile Settings](#basic-profile-settings)
  - [Description Box](#description-box)
  - [Footer (Bottom Text)](#footer-bottom-text)
- [Adding Your Links](#adding-your-links)
- [SEO (Search Engine Optimization)](#seo-search-engine-optimization)
- [Animations (Optional)](#animations-optional)
- [Typography (Optional)](#typography-optional)
- [License](#license)
- [Support](#support)

---

## What is Links To Go?
Links To Go is a simple and customizable **Link in Bio** tool. It helps you create a personal landing page with all your important links, making it easy to share them with others. Self-hosted and open-source.

The default config is designed to be used as a **Link in Bio** tool. However, it can be used as a general purpose landing page. Just edit the `config.js` file (JSON) to change the content and styles to your liking.

The default config is a great starting point for your own customizations. You can just edit the Profile and Links sections to change the contenta, and you're good to go. Further customizations are available in the `config.js` file, and are explained in the following sections.

---

## How to Set Up Your Profile
The `profile` section allows you to personalize your page with a title, profile picture, and bio.

### Basic Profile Settings
```js
profile: {
    title: "My Links", // Required: The main title of your page
    image: "", // Optional: Your profile image URL
    bio: "", // Optional: A short tagline about yourself
```
- **Title (Required):** This is the main heading of your page.
- **Image (Optional):** If you want a profile picture, add an image URL.
- **Bio (Optional):** A short description or tagline to introduce yourself.

### Description Box
```js
description: {
    text: "", // Optional: A short description about you or your page
    style: {
        enabled: true, // Enable or disable styling (Default: true)
        background: 'rgba(0, 0, 0, 0.2)',
        padding: '20px',
        borderRadius: '12px',
        backdropBlur: '10px',
        border: '1px solid rgba(255, 255, 255, 0.1)'
    }
}
```
- **Text (Optional):** A short paragraph about you.
- **Styling Options:** Customize the look of the description box.
  - `background`: Changes the background color.
  - `padding`: Adjusts spacing inside the box.
  - `borderRadius`: Rounds the corners.
  - `backdropBlur`: Adds a blur effect.
  - `border`: Adds a thin border around the box.

### Footer (Bottom Text)
```js
footer: {
    text: "", // Optional: A footer message (e.g., copyright info)
    style: {
        enabled: true, // Enable or disable footer styling (Default: true)
        opacity: 0.7,
        fontSize: '14px',
        marginTop: '40px'
    }
}
```
- **Text (Optional):** A small message at the bottom of the page.
- **Styling Options:** Customize the footer's opacity, size, and spacing.

---

## Adding Your Links
Your links will appear as buttons on your page. Add them inside the `links` section.

### Example Link Configuration
```js
links: [
    {
        title: "My Website", // Required: The text on the button
        description: "Visit my portfolio", // Optional: A short subtitle
        extend: "More about my work.", // Optional: Extra details (accordion style)
        urls: [
            { title: "Blog", url: "https://myblog.com" }, // Optional: Sub-links
            { title: "Shop", url: "https://myshop.com" }
        ],
        url: "https://example.com", // Optional: Main URL (if no sub-links)
        color: "#FF6B6B", // Optional: Button background color
        icon: "fas fa-link", // Optional: FontAwesome icon
        index: 1 // Required: Position in the list (1 = first button)
    }
]
```
- **Title (Required):** The main label of the button. Required for each button.
- **Description (Optional):** A subtitle below the title.
- **Extend (Optional):** Extra details shown when clicked.
- **URLs (Optional):** Add multiple sub-links instead of one main link. This feature is unavailable if the "url" option is used.
- **URL (Optional):** The main destination if there are no sub-links. This option is unavailable if the "urls" option is used.
- **Color (Optional):** Background color for the button. Leave blank for glassmorphism effect.
- **Icon (Optional):** A small icon next to the title. Use FontAwesome icon classes from [here](https://fontawesome.com/icons).
- **Index (Required):** The order in which the buttons appear. It is recommended to start from 1 and increment by 1 for each new button, but you can use any number. Required for each button.

---

## SEO (Search Engine Optimization)
Links To Go automatically generates SEO metadata based on your links, but you can customize it further.

```js
seo: {
    additionalKeywords: [], // Optional: Extra search keywords
    customDescription: "", // Optional: Custom SEO description
    images: { og: "", twitter: "" }, // Optional: Social media images
    social: { twitter: "" }, // Optional: Your Twitter username
    meta: [] // Optional: Extra meta tags
}
```
- **Additional Keywords (Optional):** Extra words to help search engines find your page.
- **Custom Description (Optional):** Overrides the automatically generated description.
- **Images (Optional):**
  - `og`: Image for sharing on Facebook.
  - `twitter`: Image for sharing on Twitter (X).
- **Social (Optional):** Your Twitter (X) handle.
- **Meta (Optional):** Add custom meta tags if needed.

---

## Animations (Optional)
You can add animations to different parts of your page.

### Available Animation Types
- `fade-in`, `slide-up`, `scale-in`, `zoom-in`, `rotate-in`, `flip-in`, `bounce-in`, `fade-out`, `slide-down`, `scale-out`, `zoom-out`, `rotate-out`, `flip-out`, `bounce-out`

### Example Animation Setup
```js
animations: {
    enabled: true, // Enable animations (Default: true)
    elements: {
        profile: { type: 'fade-in', duration: '1s', delay: '0.2s' },
        title: { type: 'slide-up', duration: '1s', delay: '0.4s' },
        bio: { type: 'slide-up', duration: '1s', delay: '0.6s' },
        description: { type: 'slide-up', duration: '1s', delay: '0.8s' },
        buttons: { type: 'scale-in', duration: '0.8s', staggerDelay: 0.2 }
    }
}
```

---

## Typography (Optional)
Typography settings allow you to customize the fonts and text appearance.  

### Example Typography Configuration  
```js
typography: {
    fontFamily: "Arial, sans-serif", // Sets the font family. You can use system fonts or Google Fonts.
    fontSize: "16px", // Default font size
    fontWeight: "normal", // Font weight (normal, bold, etc.)
    color: "#ffffff" // Default text color
}
```  
- **Font Family:** Defines the typeface used on your page. You can use system fonts, Google Fonts, or any other font you want that is imported.  
- **Font Size:** Adjusts the base text size. You can use `px`, `em`, `rem`, or `%` but it is recommended to use `px`.  
- **Font Weight:** Controls how bold or thin the text appears. Options include `normal`, `bold`, `lighter`, `bolder`, or numerical values like `400`, `700`, etc.  
- **Color:** Sets the default text color for your page. Use hex codes (e.g., `#ffffff`), RGB values, or color names.  

---

## License
Links To Go is an open-source project licensed under the **MIT License**. This means you are free to use, modify, and distribute it as long as you include the original license.

---

## Support

If you find this project helpful, please consider:
- Giving it a star ⭐
- [Buying me a coffee](https://buymeacoffee.com/uzayyildirim)
