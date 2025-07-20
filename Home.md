Welcome to the Blogger-sign-up-button- wiki!
# 🧠 Blogger Floating Subscribe Popup – Guide

Welcome to the **official wiki** for the Blogger Floating Subscribe Popup project. This guide walks you through how to install, configure, and customize the popup form for Blogger blogs.

---

## 📌 What Is This?

A lightweight, mobile-friendly **subscribe button** that floats on the screen and opens a **popup form**. It collects `Name` and `Email`, then stores the info in Firebase or sends an auto email via EmailJS.

---

## ✅ Features

- Floating "Subscribe" button on any Blogger post or page
- Name & Email input fields
- Firebase or EmailJS integration
- Optional auto email responder
- Fully compatible with Blogger
- Minimal design, clean CSS
- Mobile-first responsiveness

---

## 🚀 How To Use

### 🔹 Step 1: Copy the Code

Go to the [main repository](../) and copy everything in the `index.html`.

---

### 🔹 Step 2: Paste into Blogger

1. Go to your [Blogger Dashboard](https://www.blogger.com/)
2. Create a new **Page** or **Post**
3. Switch to the **HTML** tab
4. Paste the copied code
5. Replace any Firebase or EmailJS placeholders with your actual values

---

## 🔧 Configurations

### Option 1: Using Firebase Firestore

- Replace the Firebase config with yours
- The form will save data to `newsletter_subscribers` collection
- Firebase Auth not required

### Option 2: Using EmailJS (Auto Responder)

You’ll need:
- **User ID**
- **Service ID**
- **Template ID**

Steps:
1. Sign up at [EmailJS.com](https://emailjs.com)
2. Create a template like:
   ```text
   Hi {{name}}, thanks for subscribing to DKonsult updates!
