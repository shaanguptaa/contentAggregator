<div align="center">

# 📚 Content Aggregator

![ContentAggregator Banner](https://github.com/shaanguptaa/contentAggregator/assets/84842443/ec86638e-c35c-49e4-bcac-84c08d7c5e53)

A Django-based web application that aggregates **News**, **Technology Articles**, and **Stock Market** information into a single dashboard using RSS feeds and external APIs.

[![Live Demo](https://img.shields.io/badge/🚀%20Live%20Demo-contentaggregator.onrender.com-success?style=for-the-badge)](https://contentaggregator.onrender.com)

![License](https://img.shields.io/github/license/shaanguptaa/contentAggregator?style=for-the-badge)
![GitHub Stars](https://img.shields.io/github/stars/shaanguptaa/contentAggregator?style=for-the-badge)
![GitHub Forks](https://img.shields.io/github/forks/shaanguptaa/contentAggregator?style=for-the-badge)
![Last Commit](https://img.shields.io/github/last-commit/shaanguptaa/contentAggregator?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python)
![Django](https://img.shields.io/badge/Django-3.2-092E20?style=for-the-badge&logo=django)

</div>

---

## 📖 About

**Content Aggregator** is a web application built with **Django** that collects content from multiple sources and presents it in one place. It provides users with the latest news, technology articles, and stock market updates through a clean and responsive interface.

---

## ✨ Features

- 📰 Latest News Feed
- 💻 Programming & Technology Articles
- 📈 NSE Top Gainers & Losers
- 📡 RSS Feed Integration
- ⚡ Fast and lightweight Django application
- 📱 Responsive user interface

---

## 🛠 Tech Stack

| Category | Technologies |
|----------|--------------|
| Backend | Django 3.2 |
| Language | Python |
| Frontend | HTML, CSS, JavaScript |
| Data Sources | RSS Feeds, External APIs |
| Deployment | Render |
| Server | Gunicorn |
| Static Files | WhiteNoise |

---

## 🚀 Live Demo

🔗 **https://contentaggregator.onrender.com**

---

## 📂 Project Structure

```text
contentAggregator/
│
├── contentAggregator/      # Django project configuration
├── news/                   # News module
├── tech/                   # Technology articles module
├── stocks/                 # Stock market module
├── static/                 # Static assets
├── manage.py
├── requirements.txt
└── README.md
```

---

# ⚙️ Getting Started

## 1. Clone the Repository

```bash
git clone https://github.com/shaanguptaa/contentAggregator.git
cd contentAggregator
```

## 2. Create a Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux/macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Create a `.env` File

Create a `.env` file in the project root.

```env
SECRET_KEY=your-secret-key
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
```

---

## 5. Apply Database Migrations

```bash
python manage.py migrate
```

---

## 6. Run the Development Server

```bash
python manage.py runserver
```

Open your browser and visit:

```
http://127.0.0.1:8000/
```

---

# 📸 Screenshots

### 🏠 Home

![Home](https://github.com/shaanguptaa/contentAggregator/assets/84842443/7653d1c0-5b9c-496d-99b8-8dee287edb2f)

---

### 📰 News

![News](https://github.com/shaanguptaa/contentAggregator/assets/84842443/aa61cbbd-8407-44cd-95b8-5abf55a6fda9)

---

### 💻 Technology

![Technology](https://github.com/shaanguptaa/contentAggregator/assets/84842443/c3f5d518-0e16-4c35-8d26-19ad7ba3daa7)

---

### 📈 Stocks

![Stocks](https://github.com/shaanguptaa/contentAggregator/assets/84842443/8fa379bf-ae41-4ac3-be50-77d24be97b1f)

---

# 🗺 Roadmap

- [x] News Feed
- [x] Technology Articles
- [x] RSS Feed Integration
- [x] Stock Market Dashboard
- [ ] Replace `nsetools` with a maintained alternative
- [ ] Search functionality
- [ ] Dark Mode
- [ ] Bookmark favorite articles
- [ ] Improve UI/UX

---

# ⚠ Known Issues

- The `nsetools` library is currently incompatible due to changes made by the NSE website.
- Stock market data may occasionally fail until the library is replaced.

---

# 🤝 Contributing

Contributions are welcome!

1. Fork this repository
2. Create your feature branch

```bash
git checkout -b feature/my-feature
```

3. Commit your changes

```bash
git commit -m "Add my feature"
```

4. Push to the branch

```bash
git push origin feature/my-feature
```

5. Open a Pull Request

---

# 📄 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for more information.

---

<div align="center">

### ⭐ If you found this project useful, consider giving it a star!

Made with ❤️ using Django

</div>