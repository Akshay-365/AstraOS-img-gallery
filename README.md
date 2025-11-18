# 📸 Advanced Image Upload, Moderation & Gallery System  
A fully featured **FastAPI + Gradio** web application for uploading, moderating, organizing, and browsing images.  
The system includes **NSFW detection (Sightengine)**, automatic thumbnailing, analytics tracking, dynamic galleries with animations, and a beautiful PWA-enabled UI.

---

## 🚀 Features

### 🖼 Upload & Storage
- Upload **multiple images** at once  
- Choose between **Temporary** or **Permanent** storage  
- Auto-generate **thumbnails** and **100×100 previews**  
- Add **tags** to images  
- Smooth client-side preview thumbnails before upload  

### 🔞 NSFW Moderation (Sightengine)
Automatically detects:
- Nudity  
- Sexual activity  
- Suggestive or erotic content  

Any image flagged above threshold is **rejected** before saving.

### 📁 File Handling
- Stored under:
```

cloud_storage/
temp/
permanent/
thumbs/

````
- Unique filenames using UUID  
- PNG thumbnails using Pillow  

### 📊 Analytics Tracking
Each stored image includes:
- Views  
- Likes  
- Upload timestamp  
- File size  
- Tags  
- Thumbnail  
- Storage type  

A live dashboard displays **Top 5 most liked images**.

### 🖼️ Masonry Gallery Interface
Includes:
- Dynamic column masonry layout  
- Hover controls (download, share link, delete, like)  
- Smooth animations & fade-ins  
- Full-screen modal viewer with metadata  
- Clipboard integration for share links  

### 🧼 Deleting & Liking
Each image supports:
- ❤️ Like  
- 🗑️ Delete (removes file + thumbnail + analytics)  
- 🔗 Share link  
- ⬇ Download

### 📱 PWA Enabled
The app installs like a mobile application:
```python
gradio_app.pwa = True
````

---

## 🧱 Tech Stack

| Layer            | Technology                    |
| ---------------- | ----------------------------- |
| Backend          | **FastAPI**                   |
| Frontend UI      | **Gradio Blocks**             |
| Image Processing | **Pillow**                    |
| NSFW Moderation  | **Sightengine API**           |
| Web Serving      | **StaticFiles**               |
| File Operations  | Python `shutil`, `uuid`, `os` |

---

## 📁 Project Structure

```
project/
│
├── main.py                   # FastAPI + Gradio + Moderation logic
│
└── cloud_storage/
    ├── temp/                 # Temporary uploads
    ├── permanent/            # Permanent uploads
    └── thumbs/               # Auto-generated thumbnails
```

---

## 🔧 Environment Setup

### 1. Install Dependencies

```bash
pip install fastapi gradio pillow python-dotenv requests uvicorn
```

### 2. Add `.env`

Your `.env` file must include:

```
SIGHTENGINE_API_USER=xxxx
SIGHTENGINE_API_SECRET=xxxx
```

Sign up at **[https://sightengine.com/](https://sightengine.com/)** to obtain credentials.

---

## ▶️ Running the Server

Start the FastAPI server:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

Then open:

```
http://localhost:8000/gradio
```

---

## 🧩 How It Works

### Image Processing Pipeline

1. User uploads images
2. Optional preview thumbnails generated
3. Each image is sent to **Sightengine API**
4. If safe → image saved with UUID
5. Thumbnail generated
6. Analytics entry created
7. Masonry gallery refreshed

### Deleting Images

* Deletes image
* Deletes thumbnail
* Removes analytics record

### Analytics Engine

Built using:

```python
defaultdict(lambda: {"views": 0, "likes": 0, ...})
```

The top 5 most liked images are shown in a clean HTML list.

---

## ✨ UI Highlights

* Modern, animated gallery
* On-hover action buttons
* Smooth modal viewer
* Auto grid reflow
* Fully responsive:

  * 4 columns → desktop
  * 3 columns → laptop
  * 2 columns → tablet
  * 1 column → mobile

---

## 🧠 API Endpoints

### Root

Redirects to Gradio interface:

```
/
```

### Static Resources

```
/images/temp
/images/permanent
/images/thumbs
```

### Mounted Gradio App

```
/gradio
```

---

## 🛡 NSFW Moderation Logic

Rejects image when:

```python
nudity["none"] < 0.9
OR any(
    nudity[key] > 0.1
    for key in ["sexual_activity", "erotica", "suggestive", ...]
)
```

Accepted images are saved safely.

---

## ❤️ Contributing

PRs, issues, and suggestions are welcome!
This system is modular and easy to extend — feel free to add:

* User accounts
* Image tagging search
* Pagination
* Video support
* AI upscaling

---

## 📄 License

MIT License — free to use and modify.
