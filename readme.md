# 🎞️ **Automated Viral Shorts Production with n8n + Hailuo AI**

> 🤖 *Create scroll-stopping short-form videos automatically using AI — ideal for YouTube Shorts, TikTok, and Reels.*

This automation workflow leverages **n8n**, **OpenAI**, **Cloudinary**, and **Hailuo AI** to **generate, design, and publish viral short-form videos** — fully automated.
Once set up, it can **run on a schedule**, generate creative prompts, produce AI images, convert them into stylized videos, upload assets to the cloud, and log everything in Google Sheets — no manual work required.

---

## 🚀 **Workflow Overview**

### ✅ **Automated Tasks**

* 🧠 **Prompt Generation** – Creates engaging visual or storytelling prompts using **OpenAI GPT models**.
* 🖼️ **AI Image Creation** – Generates stunning visuals from each prompt.
* 🎬 **Video Rendering** – Transforms images into cinematic clips with **Hailuo AI**.
* ☁️ **Cloud Storage** – Uploads all images to **Cloudinary** for reuse and CDN delivery.
* 📊 **Tracking & Analytics** – Logs every generated asset (prompt, image, video) in **Google Sheets**.

---

## 📌 **Workflow Breakdown**

### **1. Create Prompt**

* **Trigger:** Daily or hourly via Schedule Trigger
* **Action:**

  * Uses **OpenAI Chat Model** to generate creative content ideas
  * Passes structured prompts to the image generator

---

### **2. Generate Image**

* **Create Image:** Sends prompt to **OpenAI’s image generation endpoint**
* **Convert to File:** Transforms base64 output into usable file format
* **Upload to Cloudinary:** Stores and hosts images securely

---

### **3. Image → Video Conversion**

* **Render with Hailuo AI:** Converts generated image into an animated short clip
* **Wait Node:** Delays workflow (≈10 minutes) for render completion
* **Fetch Result:** Retrieves final video URL and metadata

---

### **4. Log & Store Results**

* **Save to Google Sheets:**

  * Appends video URL, image link, and prompt details
  * Useful for analytics, reposting, or training future content

---

## 🧠 **Tech Stack & Integrations**

| Tool              | Purpose                                   |
| ----------------- | ----------------------------------------- |
| **n8n**           | Workflow orchestration & automation logic |
| **OpenAI**        | Prompt + image generation                 |
| **Cloudinary**    | Image hosting & delivery                  |
| **Hailuo AI**     | Video rendering from images               |
| **Google Sheets** | Data logging & analytics                  |

---

## ⚙️ **Requirements**

* 🔑 OpenAI API Key
* ☁️ Cloudinary Account (API credentials)
* 🎥 Hailuo AI endpoint access
* 📗 Google Sheets integration
* 💻 Active n8n instance (Cloud or Self-Hosted)

---

## 💡 **Use Cases**

* 🚀 **Automated YouTube Shorts / TikTok content generation**
* 🎨 **AI-generated art or storytelling videos**
* 💬 **Quote or motivation video series for social media**
* 🧩 **Content pipeline automation for agencies & creators**

---

## 🌟 **Example Workflow Output**

> *“Every day, your AI video factory wakes up, creates 3 viral clips, uploads them, and tracks everything — hands-free.”*

