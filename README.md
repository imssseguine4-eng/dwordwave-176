
# ByteNote Blog - Static Supermarket Deals Hub

This is a fully static HTML and CSS blog created to demonstrate a clean, responsive, and SEO-friendly website structure. The content is focused on providing guides and tips for finding the best weekly supermarket deals, inspired by platforms like risij.co.za.

## Project Structure

- `index.html`: The main homepage.
- `offers.html`: A page showcasing all supermarket categories.
- `about.html`: Information about the blog's mission.
- `contact.html`: Contact information page.
- `styles.css`: A single CSS file containing all styles for the entire site. It uses a mobile-first approach.
- `/articles/`: A directory containing all individual blog post HTML files, organized by supermarket.

## Tech Stack

- **HTML5**: For semantic structure and content.
- **CSS3**: For all styling, layout, and responsiveness. Uses Flexbox and Grid.
- **No JavaScript**: This project is intentionally built without any JavaScript to ensure maximum performance and simplicity.

## Design Choices

- **Theme**: `ByteNote` (A dark, tech-oriented theme).
- **Font**: `Fira Code` (A clean, monospace font for a distinctive look).
- **Tone**: `Informative & Straightforward`.

## How to Deploy

This static website can be deployed for free on numerous platforms. Here’s how to do it with some popular services:

### 1. Netlify

1.  Sign up for a free Netlify account.
2.  Drag and drop the entire project folder (including all HTML files, the `articles` directory, and `styles.css`) into the Netlify "Sites" dashboard.
3.  Your site will be live in seconds!

### 2. Vercel

1.  Sign up for a free Vercel account.
2.  Install the Vercel CLI or connect your Git repository.
3.  If using the CLI, navigate to the project directory in your terminal and run `vercel`.
4.  Follow the prompts. Vercel will auto-detect the static nature and deploy it.

### 3. GitHub Pages

1.  Create a new repository on GitHub and upload all the files.
2.  Go to the repository's "Settings" tab.
3.  Scroll down to the "Pages" section.
4.  Under "Source," select the `main` (or `master`) branch and the `/ (root)` folder.
5.  Click "Save." Your site will be available at `https://<your-username>.github.io/<repository-name>/`.

### 4. Surge.sh

1.  Install the Surge CLI globally: `npm install -g surge`.
2.  Navigate to your project directory in the terminal.
3.  Run the command `surge`.
4.  Confirm the project path and choose a custom domain (e.g., `bytenote-blog.surge.sh`).
5.  Your site will be deployed instantly.

This project is a perfect example of a performant, secure, and easily maintainable static website.
