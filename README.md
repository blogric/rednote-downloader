# RedNote Video Downloader

Apna khud ka online RedNote video downloader — bilkul free, Railway pe deploy karein.

## Deploy on Railway (Free) — Step by Step

### Step 1: GitHub pe upload karein
1. GitHub.com pe jayen, login karein
2. "New repository" banayein — naam: `rednote-downloader`
3. Yeh saari files upload karein:
   - `app.py`
   - `requirements.txt`
   - `Procfile`
   - `railway.toml`
   - `static/index.html`

### Step 2: Railway pe deploy karein
1. **railway.app** pe jayen
2. "Start a New Project" click karein
3. "Deploy from GitHub repo" choose karein
4. Apna `rednote-downloader` repo select karein
5. Railway automatically detect karega aur deploy karega
6. 2-3 minute mein aapko ek URL milega jaise: `https://rednote-downloader-xxx.railway.app`

### Step 3: Use karein
- Woh URL open karein
- Links paste karein
- Download button dabayein
- Video seedha browser mein download ho jayegi!

## Free Tier Limits (Railway)
- $5 free credit per month
- 500MB RAM
- Enough for personal use

## Local mein chalane ke liye
```bash
pip install -r requirements.txt
python app.py
```
Phir browser mein: http://localhost:5000
