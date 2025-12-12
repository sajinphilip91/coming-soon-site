# Coming Soon Site

This is a simple "Coming Soon" page ready to deploy.

## 1. Add Your Image
1.  Copy your image file (e.g., `my-poster.png`) into this folder.
2.  Open `index.html`.
3.  Find the `<img>` tag and change the `src` to your filename:
    ```html
    <img src="my-poster.png" alt="Coming Soon">
    ```

## 2. Deploy to Vercel
The easiest way is to use the Vercel CLI.

1.  Open your terminal.
2.  Navigate to this folder:
    ```bash
    cd /Users/sajinphilip/Documents/Antigravity/coming-soon-site
    ```
3.  Run the deploy command (install it first if needed: `npm i -g vercel`):
    ```bash
    npx vercel
    ```
4.  Follow the prompts (hit Enter for default for most):
    - Set up and deploy? **Y**
    - Which scope? (Select your account)
    - Link to existing project? **N**
    - Project name? (e.g., `my-product-coming-soon`)
    - Directory? `./` (Just hit Enter)

Detailed instructions for connecting your domain are in the task confirmation.
