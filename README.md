def generate_readme():
    readme_content = """# ☁️ Cloudwork Studio — Official Website

Welcome to the repository for the official website of **Cloudwork Studio**, an independent game development studio.

🌐 **Live Site:** [Cloudwork Studio on Wix](https://websitebyeek.wixsite.com/cloudwork-studio)

---

## 🎮 Released Titles
* **Tales of: Sena** — Our debut game, currently featured under our Games showcase.

---

## 🗂️ Website Structure & Navigation

The website is built on **Wix** and organized into the following pages and dropdown menus:

* **🏠 HOME**
  * Main landing page highlighting studio news and featured content.
* **🏢 About** *(About Us)*
  * Studio background, mission, and creative vision.
* **📰 News** *(News Tab)*
  * Announcements, development updates, and studio news.
* **🕹️ Games** *(Dropdown Menu)*
  * **Tales of: Sena** — Dedicated showcase page for our released game.
* **✉️ Contact** *(Contact Us)*
  * Integrated email contact form for inquiries, support, and feedback.
* **👥 The Team** *(Team)*
  * Meet the developers and creators behind Cloudwork Studio.
* **🌐 Socials & More**
  * Direct links to our official community channels:
    * YouTube
    * X (Twitter)
    * TikTok
    * Instagram
    * Discord

---

## 🛠️ Tech Stack & Platform
* **Platform:** Wix Website Builder
* **Documentation / Assets:** Managed via GitHub

---

## 📄 Policies & Footer Links
* Privacy Policy
* Accessibility Statement
* Terms & Conditions
* Refund Policy

---
© 2026 Cloudwork Studio. All Rights Reserved.
"""

    with open("README.md", "w", encoding="utf-8") as file:
        file.write(readme_content.strip() + "\n")
    
    print("Successfully generated README.md!")


if __name__ == "__main__":
    generate_readme()
