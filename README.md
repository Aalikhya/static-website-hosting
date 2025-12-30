# AWS Project 2: High-Performance Static Web Hosting

This project demonstrates a professional-grade static website deployment using **Amazon S3** for storage and **Amazon CloudFront** for global content delivery.

## 🚀 Live Demo
**URL:** [https://d2ywxn6bewc8us.cloudfront.net/](https://d2ywxn6bewc8us.cloudfront.net/)

## 🛠️ Architecture
I implemented a secure and fast hosting solution using the following AWS services:
- **Amazon S3:** Used as the "Origin" server to store the website assets (HTML, CSS, JS).
- **Amazon CloudFront:** Acted as the CDN to cache content at edge locations globally, reducing latency and providing HTTPS security.
- **IAM (Identity and Access Management):** Configured permissions to allow CloudFront to access the S3 bucket safely.

## ✨ Key Features
- **HTTPS Enabled:** Secured the site with SSL/TLS via CloudFront's default certificate.
- **Global Caching:** Optimized for speed by serving content from the nearest AWS Edge Location.
- **Cost Efficiency:** Reduced S3 data transfer costs by using CloudFront's caching mechanism.

## 📂 Project Structure
static-web-hosting/
├─ frontend/         # HTML, CSS, JS files
├─ screenshots/      # Screenshots of app
└─ README.md         # This file

## 🧠 Lessons Learned
1. **CDN vs Origin:** Understanding that S3 holds the files, but CloudFront delivers them to the user.
2. **Cache Invalidations:** Learning how to clear the CloudFront cache when I push updates to the website.
3. **Security Best Practices:** How to keep an S3 bucket private while still allowing CloudFront to serve the files.

## ⚙️ Setup
To prepare the environment for this static site, the following steps were taken:

1. **S3 Bucket Creation:** Created a unique bucket (e.g., `my-project-storage`) and enabled **Static Website Hosting**.
2. **Permissions:** - Unchecked "Block all public access" to allow the website to be visible.
   - Applied a **Bucket Policy** to allow `s3:GetObject` permissions for everyone.
3. **CloudFront Distribution:**
   - Set the S3 bucket as the **Origin**.
   - Configured **Viewer Protocol Policy** to "Redirect HTTP to HTTPS" for security.

## 🚀 Deployment
I used the following workflow to deploy the latest version of the site:

1. **Local Development:** Updated HTML/CSS files on my local machine.
2. **S3 Upload:** - *Manual:* Uploaded files via the AWS S3 Console.
3. **Cache Invalidation:** Because CloudFront caches files, I created an **Invalidation** in the CloudFront console using the path `/*` to ensure the new version of the site appeared immediately.
4. **Git Version Control:** Pushed all changes to GitHub to maintain a history of the project.


## 📸 Screenshots

![bucket policy](screenshots/bucket-policy.png)
![enabling static website hosting](screenshots/enable-web-hosting.png)
![uploading object](screenshots/objects.png)
![Login Page](screenshots/dashboard.png)


## 🖥️ Usage
You can interact with this project in two ways:

### View the Live Site
Simply visit the CloudFront URL to see the high-performance hosted version:
👉 [https://d2ywxn6bewc8us.cloudfront.net/](https://d2ywxn6bewc8us.cloudfront.net/)

### Run Locally
If you want to view the source code or run it on your own machine:
1. Clone the repository: `git clone https://github.com/Aalikhya/static-website-hosting.git`
2. Navigate to the folder: `cd static-website-hosting`
3. Open `index.html` in any web browser.




