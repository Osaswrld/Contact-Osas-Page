# Contact-Osas-Page

## Overview

This project is a simple, responsive contact page designed for "Osas". It features a hero section with a gradient background and overlaid image, a contact form for users to send messages, and a sidebar with social media links and additional information for existing users. The page is built using HTML, CSS, and Bootstrap for layout and styling, with Font Awesome icons for enhanced visuals.

The form is a static HTML template and does not include backend functionality for submission (e.g., no PHP, Node.js, or API integration). It serves as a frontend prototype that can be extended with server-side processing.

## Screenshot
![Project Screenshot](img/screenshot.png)

## Features

- **Hero Section**: Eye-catching header with a gradient background, overlaid image (`img/osas-contact-us.jpg`), and introductory text.
- **Contact Form**: Fields for name, email, and message, along with a privacy policy notice and submit button.
- **Social Links**: Quick access to email, Twitter, GitHub, LinkedIn, and Instagram profiles.
- **Back Button**: Allows users to navigate to the previous page using browser history.
- **Responsive Design**: Mobile-friendly layout using Bootstrap's grid system and media queries.
- **Additional Section**: Information for existing Osas users, with a link to "MyOsas" for instant chat support.

## Technologies Used

- **HTML5**: Structure of the page.
- **CSS3**: Custom styles for layout, colors, and effects (including gradients, shadows, and hover transitions).
- **Bootstrap 5.3.0**: For responsive grid, form components, and utilities (loaded via CDN).
- **Font Awesome 6.4.0**: Icons for social links and back button (loaded via CDN).
- **JavaScript**: Minimal usage via Bootstrap's bundle for potential interactive elements (loaded via CDN).

## Setup and Installation

No complex installation is required as this is a static web page. Follow these steps to run it locally:

1. **Clone or Download the Repository**:
   - If using Git: `git clone <repository-url>`
   - Alternatively, download the ZIP file and extract it.

2. **Add the Background Image**:
   - Place the image file `osas-contact-us.jpg` in an `img` folder at the root of the project. (The CSS references `url('img/osas-contact-us.jpg')`.)

3. **Open the Page**:
   - Double-click `index.html` to open it in your web browser.
   - Alternatively, use a local server like Live Server (VS Code extension) or Python's SimpleHTTPServer for a better development experience.

No dependencies need to be installed since all external libraries (Bootstrap, Font Awesome) are loaded via CDNs. Ensure you have an internet connection for the CDNs to load properly during development.

## Usage

- **Viewing the Page**: Open `index.html` in any modern web browser (Chrome, Firefox, Safari, etc.).
- **Customizing**:
  - Edit the HTML in `index.html` to change content, such as the hero text or social links.
  - Modify the inline `<style>` tag for custom CSS adjustments.
  - To make the form functional, add a `method="POST"` and `action="<your-backend-url>"` to the `<form>` tag, and implement server-side handling (e.g., via Formspree, Netlify Forms, or a custom API).
- **Testing Responsiveness**: Resize the browser window or use developer tools to simulate mobile devices.

## File Structure

```
.
├── index.html          # Main HTML file containing the page structure
├── img/                # Folder for images (add osas-contact-us.jpg here)
└── README.md           # This documentation file
```

## Limitations

- The form submission is not implemented; clicking "Submit" will do nothing without backend integration.
- The background image must be provided manually, as it's not included in the code.
- No JavaScript validation for form inputs; add custom scripts if needed.
- Privacy policy and "MyOsas" links are placeholders (`href="#"`); replace with actual URLs.

## Contributing

If you'd like to contribute:
1. Fork the repository.
2. Create a new branch (`git checkout -b feature-branch`).
3. Make your changes and commit (`git commit -m "Add feature"`).
4. Push to the branch (`git push origin feature-branch`).
5. Open a pull request.

## License

This project is open-source and available under the MIT License. Feel free to use, modify, and distribute it.

## Contact

For questions or feedback:
- Email: contact@osas.com
- Twitter: [@OsasWRLD](https://x.com/OsasWRLD)
- GitHub: [Osaswrld](https://github.com/Osaswrld)

Created on August 14, 2025.