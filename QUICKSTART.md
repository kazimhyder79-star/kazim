# Quick Start Guide - Battle Arena 🎮

Get your multiplayer battle game running in **5 minutes**!

## ⚡ Super Quick Start (Windows/Mac/Linux)

### 1. Download & Install Node.js
- Go to nodejs.org
- Download LTS version
- Install it
- Verify: Open terminal and type `node --version`

### 2. Download Battle Arena
```bash
# Download from GitHub
git clone https://github.com/your-username/battle-arena.git
cd battle-arena
```

### 3. Install & Run
```bash
# Install dependencies (one time only)
npm install

# Start the game server
npm start
```

**That's it!** 🎉

### 4. Open in Browser
- Open Chrome/Safari: `http://localhost:3000`
- You should see the game menu!

---

## 🎮 Play Your First Game

### On Same Computer (2 Browser Tabs)

**Tab 1:**
1. Click "Play Now"
2. Enter your name
3. Select Male or Female
4. Click "Create Room"
5. Copy the room code

**Tab 2:**
1. Open `http://localhost:3000` in new tab
2. Click "Play Now"
3. Enter different name
4. Select gender
5. Click "Join Room"
6. Paste the room code
7. Click "Ready to Battle"

**Back to Tab 1:**
- Click "START BATTLE" button
- Both players tap as fast as they can!

---

## 📱 Play on Mobile (Same Network)

### Get Your Computer's IP

**Windows:**
```cmd
ipconfig
# Look for IPv4 Address (like 192.168.1.100)
```

**Mac/Linux:**
```bash
ifconfig
# Look for inet address
```

### On Phone Browser
- Go to: `http://YOUR_IP:3000`
- Example: `http://192.168.1.100:3000`
- Play the game!

---

## 🎨 Add Your Logo

### Method 1: Simple URL
1. Go to Settings (⚙️ button on main menu)
2. Paste your logo URL
3. Click "Update Logo"

**Where to get URL:**
- Upload to imgur.com (free)
- Copy the direct image link
- Paste in game

### Method 2: Upload File
1. Go to Settings
2. Click "Upload Logo"
3. Choose your image file
4. Done! It's saved locally

---

## 🔧 Customization

### Change Game Speed

Open `public/game.js` and find:
```javascript
const CONFIG = {
    baseDamage: 10,    // Increase for harder hits
    gameTimer: 60,     // Change to 30, 60, 90 seconds
    // ... other settings
};
```

Change the numbers and save!

### Change Colors

Open `public/styles.css` and find:
```css
:root {
    --primary-color: #ff3333;      /* Red - change to #0099ff for blue, etc */
    --secondary-color: #00d4ff;    /* Cyan */
    --accent-color: #ffaa00;       /* Orange */
}
```

### Change Button Size

In `public/styles.css`, find `.attack-button`:
```css
.attack-button {
    width: 200px;    /* Change this number */
    height: 200px;   /* And this one */
}
```

---

## 🚀 Deploy Online (So Friends Can Play!)

### Easiest: Heroku (5 minutes)

1. Go to heroku.com and create account (free)
2. Download Heroku CLI
3. Run these commands:
```bash
heroku login
heroku create my-battle-game
git push heroku main
heroku open
```

**Your game is now online!** Share the URL with friends.

### Free Alternative: Replit

1. Go to replit.com
2. Click "Create" 
3. Choose "Import from GitHub"
4. Paste your GitHub repo URL
5. Click "Run"

Instant online game!

---

## ❌ Common Problems & Solutions

### Problem: "Cannot find module 'express'"
**Solution:**
```bash
npm install
# Run this command to fix it
```

### Problem: "Port 3000 already in use"
**Solution (Windows):**
```cmd
netstat -ano | findstr :3000
taskkill /PID 12345 /F
```

**Solution (Mac/Linux):**
```bash
lsof -ti:3000 | xargs kill -9
npm start
```

### Problem: Game doesn't load
**Solution:**
- Make sure terminal shows: "Battle Arena Server running on port 3000"
- Try refreshing browser (Ctrl+R or Cmd+R)
- Clear browser cache (Ctrl+Shift+Delete)
- Try different browser

### Problem: Can't join on mobile
**Solution:**
- Make sure phone on same WiFi as computer
- Use actual IP, not "localhost"
- Check firewall isn't blocking port 3000

---

## 📊 Game Rules (Quick Reference)

| Item | Details |
|------|---------|
| Battle Duration | 60 seconds |
| Starting Health | 100 HP |
| Damage Per Tap | 10 damage |
| Win Condition | Opponent reaches 0 HP OR highest score at timeout |
| Max Powerups | 3 on screen |
| Powerup Types | ⚡ Speed Boost, 🛡️ Shield, 2️⃣ Double Damage |

---

## 🎯 Next Steps

✅ **Week 1:** Get game running locally
✅ **Week 2:** Customize logo and colors
✅ **Week 3:** Deploy online (Heroku/Replit)
✅ **Week 4:** Share with friends and collect feedback

---

## 💡 Pro Tips

1. **Test on Multiple Devices** - Game works best on modern browsers
2. **Use Same WiFi** - Mobile testing works better on same network
3. **Watch the Logs** - Terminal shows what's happening: `npm start`
4. **Screen Sharing** - Share terminal screen to see errors
5. **Mobile Browser** - Chrome Mobile or Safari Mobile work best

---

## 🆘 Still Stuck?

### Check These Files
- `server.js` - Backend code
- `public/game.js` - Game logic
- `public/styles.css` - Visual styles
- `package.json` - Dependencies

### Debug Mode
Add this to `public/game.js` for console logs:
```javascript
console.log('Game state:', gameState);
console.log('Players:', gameState.players);
console.log('Socket connected:', gameState.socket.connected);
```

Then open browser console (F12) to see logs.

---

## 📞 Quick Links

- **Node.js Download:** nodejs.org
- **Heroku:** heroku.com
- **Replit:** replit.com
- **GitHub:** github.com

---

**You're all set! Have fun battling! 🎮⚔️**

Questions? Start here → README.md
Deploy help? Check → SETUP_GUIDE.md
