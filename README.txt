Sugar & Whisk Baking Co. - Static Website

This folder is a ready-to-deploy static site. Fast, simple, zero backend.
Host it on Netlify for free, then connect your custom domain.

Deploy steps:
1) Go to https://app.netlify.com and create an account.
2) Click Add new site - Deploy manually - drag and drop this folder.
3) After deploy succeeds, go to Site settings - Domain management - Add custom domain.
4) Point your registrar DNS to Netlify (CNAME) and verify.
5) Done.

Edit content:
- index.html contains all sections and copy.
- styles.css handles styles.
- script.js is minimal JS.
- Replace images in assets/images with your own photos, keeping the same filenames:
  gallery-1.jpg, gallery-2.jpg, gallery-3.jpg, gallery-4.jpg, gallery-5.jpg, gallery-6.jpg
- Update links for Google Forms:
  - Cakepop of the Month: replace CAKEPOP_FORM_ID in the href.
  - Custom orders and Order now buttons: replace YOUR_FORM_ID with your actual Google Form ID.
- Update contact info in the Contact section:
  - Email, phone, Instagram

Optional:
- The contact form uses Netlify forms with data-netlify=true - submissions will be captured in your Netlify dashboard, no code changes required.
- For SEO, adjust the <title> and meta description in index.html.

Branding:
- Colors and typography are set in styles.css. Fonts load from Google Fonts: Inter and Playfair Display.
