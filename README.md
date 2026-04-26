# 🎮 GEC Game Hub

An interactive vocabulary learning game for English learners. Built with pure HTML, CSS, and JavaScript.

## 📚 Features

- **Flashcard-based vocabulary learning** with English words, translations, and parts of speech
- **Multiple vocabulary topics** from reading passages
- **Supabase integration** for dynamic content management
- **Admin panel** for managing topics and words
- **Offline fallback** — works even without internet connection
- **Responsive design** — works on desktop and mobile

## 🚀 How to Use

### Option 1: Open directly
Simply open `WordsFromReadingPassages_v2_1.html` in any modern web browser.

### Option 2: Host on a web server
Upload all files to your web server (e.g., Nginx, Apache, or any static hosting).

```
your-server/
├── WordsFromReadingPassages_v2_1.html  (main game)
├── admin.html                          (admin panel)
└── Words from Reading.pdf              (source material)
```

### Option 3: Use with a simple local server
```bash
# Python
python -m http.server 8080

# Node.js
npx serve .
```

Then open `http://localhost:8080/WordsFromReadingPassages_v2_1.html`

## 🔧 Admin Panel

Access the admin panel at `admin.html` to manage vocabulary topics and words.

## 🛠 Tech Stack

- HTML5 / CSS3 / JavaScript (Vanilla)
- Supabase (Backend-as-a-Service)

## 📄 License

MIT
