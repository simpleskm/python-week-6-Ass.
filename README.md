# 🌍 Ubuntu-Inspired Image Fetcher  

> *"I am because we are"* – The Wisdom of Ubuntu  

This project is a simple yet powerful Python script that embodies the Ubuntu philosophy:  
- **Community**: Connecting to the global web to fetch shared images.  
- **Respect**: Handling errors gracefully when connections fail.  
- **Sharing**: Organizing images neatly in a dedicated folder.  
- **Practicality**: A useful everyday tool for managing downloads.  

---

## ✨ Features
- 📡 Fetches images from any given URL  
- 📂 Saves them into a folder named `Fetched_Images` (auto-created if missing)  
- 🖼️ Uses the filename from the URL, or generates a safe one if none is found  
- ⚠️ Gracefully handles HTTP errors and network issues  

---

## 🛠 Requirements
- Python 3.x  
- [Requests](https://pypi.org/project/requests/) library  

Install dependencies with:  
```bash
pip install requests
