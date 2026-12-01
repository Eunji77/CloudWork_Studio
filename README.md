#include <iostream>
#include <fstream>
#include <string>

int main() {
    std::string readme_content = R"(# ☁️ Cloudwork Studio — Official Website (v2.0 Upgrade)

Welcome to the source repository for the **upgraded official website** of **Cloudwork Studio**, an independent game development studio.

This project is a ground-up, custom-coded rebuild designed to modernize, speed up, and replace our legacy Wix site (`https://wixsite.com`) with full code ownership, smoother navigation, and better performance.

---

## 🎮 Featured Title
* **Tales of: Sena** *(Released)* — Our debut game. Explore its dedicated showcase page for trailers, gameplay overviews, patch notes, and download links.

---

## ✨ What's New in This Upgrade
* **Custom Codebase:** Migrated away from Wix to a fast, responsive, and fully customizable web architecture.
* **Upgraded Dropdown Navigation:** Cleaner, keyboard-accessible multi-level menus for seamless browsing across desktop and mobile.
* **Dedicated Game & News Hubs:** Structured layouts for *Tales of: Sena* updates, devlogs, and future announcements.
* **Streamlined Contact System:** Built-in email contact form replacing basic static links.

---

## 🗂️ Site Architecture & Navigation

The upgraded site preserves and expands upon our core studio sections using interactive dropdown menus:

* **🏠 Home**
  * Hero showcase featuring *Tales of: Sena*, recent studio highlights, and quick-access links.
* **📰 News** *(Dropdown)*
  * Studio announcements, development logs, and patch notes.
* **🕹️ Games** *(Dropdown)*
  * **Tales of: Sena** — Dedicated page for our released game.
  * *Upcoming Titles* — Placeholder architecture ready for future releases.
* **🏢 About Us** *(Dropdown)*
  * Studio history, creative vision, and development philosophy.
* **👥 Team** *(Dropdown)*
  * Profiles, roles, and credits for the creators behind Cloudwork Studio.
* **🌐 Socials** *(Dropdown)*
  * Direct links to our official community platforms:
    * YouTube
    * X (Twitter)
    * TikTok
    * Instagram
    * Discord
* **✉️ Contact Us**
  * Integrated email contact form for player support, press inquiries, and business partnerships.

---

## 🛠️ Tech Stack
*(Update these placeholders with the exact stack powering your rebuild)*
* **Frontend:** HTML5, CSS3, JavaScript *(or React / Next.js / Vue)*
* **Styling:** Tailwind CSS / Custom CSS
* **Email Integration:** Formspree / EmailJS / Custom Backend
* **Hosting:** GitHub Pages / Vercel / Netlify

---

## 🚀 Local Setup & Development

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Navigate to the project directory:**
   ```bash
   cd cloudwork-studio-website
   ```
3. **Run locally:**
   * **Static HTML/CSS/JS:** Open `index.html` in your browser or use a live server extension.
   * **Node/Framework Project:**
     ```bash
     npm install
     npm run dev
     ```

---

## 📄 Policies & Legal
* Privacy Policy
* Accessibility Statement
* Terms & Conditions
* Refund Policy

---
© 2026 Cloudwork Studio. All Rights Reserved.
)";

    std::ofstream outfile("README.md");
    if (outfile.is_open()) {
        outfile << readme_content;
        outfile.close();
        std::cout << "Upgraded README.md generated successfully!" << std::endl;
    } else {
        std::cerr << "Error: Could not create README.md" << std::endl;
        return 1;
    }

    return 0;
}
