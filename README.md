# AidMatch AI 🤝

### Connecting compassion with need, instantly.

AidMatch AI is a real-time web platform built to bridge the gap between donors offering help and recipients seeking it. This project was developed as a hackathon prototype to create a fully functional, transparent, and direct channel for community aid.



---

## ✨ Key Features

* **⚡ Real-time Dashboard:** A live dashboard that instantly updates with new donation offers and help requests without needing a page refresh.
* **📝 Simple Submission Forms:** Easy-to-use, intuitive forms for both donors ("I Want to Help") and recipients ("I Need Help").
* **🔗 Direct Connection:** Creates a transparent "marketplace" for aid, empowering individuals to make a direct impact in their community.
* **📱 Modern & Responsive:** A clean, mobile-friendly UI built with Tailwind CSS that works beautifully on any device.

---

## 🛠️ Built With

This project uses a modern, lightweight, and scalable tech stack:

* **Frontend:**
    * HTML5
    * [Tailwind CSS](https://tailwindcss.com/) - For rapid UI development.
    * JavaScript (ES6 Modules)
* **Backend:**
    * [Supabase](https://supabase.io/) - The open-source Firebase alternative.
        * **PostgreSQL Database** for data storage.
        * **Instant APIs** for seamless frontend-backend communication.
        * **Real-time Subscriptions** to power the live dashboard.

---

## 🚀 Live Demo

You can see a live demo of the project here:

**[LINK TO YOUR DEPLOYED APP]** (e.g., on Vercel, Netlify, or GitHub Pages)

---

## 🏁 Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

You'll need a free Supabase account to set up the backend database.

1.  **Sign up** at [supabase.com](https://supabase.com/).
2.  **Create a new project.**

### Installation

1.  **Clone the repo**
    ```sh
    git clone [https://github.com/your-username/aidmatch-ai.git](https://github.com/your-username/aidmatch-ai.git)
    ```
2.  **Set up Supabase Tables**
    * In your Supabase project dashboard, go to the `SQL Editor`.
    * Create two new tables, `donors` and `recipients`, with the following columns:
        * **donors**: `id` (int8), `created_at` (timestamptz), `name` (text), `location` (text), `aid_type` (text), `urgency` (text)
        * **recipients**: `id` (int8), `created_at` (timestamptz), `name` (text), `location` (text), `need_type` (text)
    * **Important:** Make sure to enable **Row Level Security (RLS)** on both tables and create policies that allow public inserts and reads if you want anyone to be able to use the forms.

3.  **Configure API Keys**
    * In the `index.html` file, find the `<script type="module">` tag at the bottom.
    * Replace the placeholder values for `supabaseUrl` and `supabaseKey` with your own API credentials from your Supabase project's settings (`Project Settings` > `API`).
    ```javascript
    const supabaseUrl = 'YOUR_SUPABASE_URL';
    const supabaseKey = 'YOUR_SUPABASE_ANON_KEY';
    ```

4.  **Run the Project**
    * Since this is a simple static project, you can just open the `index.html` file directly in your web browser.
    * For the best experience, use a tool like the **Live Server** extension in Visual Studio Code.
