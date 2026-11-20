# KnowYourSpeed - Internet Speed Test

![KnowYourSpeed](frontend/images/logo-custom.svg)

A professional, self-hosted internet speed test website. Test download speed, upload speed, ping, and jitter with a beautiful modern interface.

## ✨ Features

- 🚀 **Fast & Accurate** - Professional speed testing algorithms
- 📊 **Download Speed** - Measure your download bandwidth
- 📤 **Upload Speed** - Test your upload capacity
- 📡 **Ping & Jitter** - Network latency measurements
- 🌍 **IP Detection** - Automatic geolocation with ISP info
- 🎨 **Modern UI** - Clean, responsive design
- 📱 **Mobile Friendly** - Works on all devices
- 🔒 **Privacy First** - Self-hosted, no data collection
- 🌐 **Multi-language Ready** - Easy to translate
- 📈 **Stability Test** - Extended latency monitoring

## 🎯 Demo

Test it yourself: [Live Demo](#) _(Add your deployed URL here)_

## 📦 Quick Start

### Requirements

- PHP 5.4+ (PHP 7.4+ recommended)
- Web server (Apache, Nginx, LiteSpeed)
- SSL certificate (Let's Encrypt recommended)
- Domain or subdomain

### Installation

1. **Download the code:**
   ```bash
   git clone https://github.com/yourusername/knowyourspeed.git
   cd knowyourspeed
   ```

2. **Upload to your web server:**
   - Via FTP, cPanel, or SCP
   - Upload all files to your web root (e.g., `/var/www/html/`)

3. **Set permissions:**
   ```bash
   chmod -R 755 backend/
   ```

4. **Configure your domain:**
   - Point your domain to your server
   - Enable SSL (Let's Encrypt)

5. **Visit your site:**
   ```
   https://yourdomain.com
   ```

That's it! 🎉

## 🚀 Deployment Options

### Option 1: Shared Hosting (Easiest)

1. Buy hosting with PHP support
2. Upload files via cPanel File Manager
3. Enable SSL (usually 1-click)
4. Done!

**Recommended:** Namecheap, Bluehost, Hostinger

### Option 2: VPS (Recommended)

**DigitalOcean Example:**

```bash
# 1. Create a droplet (Ubuntu 22.04)
# 2. SSH into your server
ssh root@your-server-ip

# 3. Install Apache + PHP
apt update
apt install -y apache2 php php-cli php-mbstring php-xml

# 4. Upload files
scp -r ./* root@your-server-ip:/var/www/html/

# 5. Install SSL
apt install -y certbot python3-certbot-apache
certbot --apache -d yourdomain.com

# 6. Done!
```

**Recommended:** DigitalOcean ($6/mo), Linode, Vultr, Hetzner

### Option 3: Docker

```bash
# Coming soon!
docker pull knowyourspeed/speedtest
docker run -p 80:80 knowyourspeed/speedtest
```

## ⚙️ Configuration

### Change UI Design

Edit `config.json`:
```json
{
  "useNewDesign": true    // true = Modern UI, false = Classic UI
}
```

### Adjust Test Duration

Edit `settings.json`:
```json
{
  "telemetry_level": "off",
  "time_dl_max": 15,      // Download test duration (seconds)
  "time_ul_max": 15       // Upload test duration (seconds)
}
```

### Enable Results Database (Optional)

1. Create MySQL database
2. Import `results/telemetry_mysql.sql`
3. Configure `results/telemetry_settings.php`
4. Set `"telemetry_level": "full"` in `settings.json`

## 🎨 Customization

### Change Logo

Replace `frontend/images/logo-custom.svg` with your own logo.

### Change Colors

Edit `frontend/styling/index.css`:
```css
:root {
  --primary-color: #your-color;
  --accent-color: #your-accent;
}
```

### Change Text

Edit `index-modern.html` or `index-classic.html` directly.

## 📊 How It Works

1. **Visitor opens your website**
2. **Clicks "Start Test"**
3. **JavaScript measures:**
   - Ping by timing HTTP requests
   - Download by fetching random data from `backend/garbage.php`
   - Upload by sending data to `backend/empty.php`
4. **Results display in real-time**

### Backend Endpoints

- `backend/garbage.php` - Generates random data for download test
- `backend/empty.php` - Receives data for upload/ping tests
- `backend/getIP.php` - Returns visitor's IP and geolocation

## 🌍 Server Requirements

### Minimum Specs

- **CPU:** 1 core
- **RAM:** 1GB
- **Bandwidth:** 50 Mbps
- **Storage:** 100MB

### Recommended Specs

- **CPU:** 2+ cores
- **RAM:** 2GB
- **Bandwidth:** 100+ Mbps (unmetered ideal)
- **Storage:** 500MB

**Note:** Server bandwidth affects maximum testable speeds!

## 📱 Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers
- ✅ Internet Explorer 11 (classic UI)

## 🔒 Privacy & Security

- ✅ **No tracking or analytics** (by default)
- ✅ **No external dependencies** (self-hosted)
- ✅ **No user data stored** (unless you enable telemetry)
- ✅ **Open source** - audit the code yourself
- ✅ **GDPR compliant** (when self-hosted)

## 🐛 Troubleshooting

### Start button doesn't work

- Check browser console (F12) for errors
- Verify PHP is installed: `php -v`
- Test backend: `https://yourdomain.com/backend/getIP.php`

### Tests show 0 Mbps

- Check server bandwidth isn't limited
- Verify PHP files have execute permissions
- Check that `backend/` folder is accessible

### Slow speeds even with fast connection

- Upgrade server bandwidth
- Choose server location closer to users
- Check for bandwidth throttling/limits

## 📈 Performance Tips

1. **Use a VPS** instead of shared hosting
2. **Choose server location** near your target audience
3. **Enable HTTP/2** for faster connections
4. **Use CDN** for static assets (optional)
5. **Optimize PHP** settings for larger uploads

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Development

```bash
# Clone the repo
git clone https://github.com/yourusername/knowyourspeed.git

# Test locally with PHP built-in server
cd knowyourspeed
php -S localhost:8000

# Open browser
open http://localhost:8000
```

### Based On

This project is built on [LibreSpeed](https://github.com/librespeed/speedtest) and rebranded/customized as KnowYourSpeed.

## 📄 License

Based on LibreSpeed - LGPL-3.0-or-later

Copyright (C) 2016-2024 Federico Dossena (LibreSpeed original)
Copyright (C) 2024 KnowYourSpeed (modifications and branding)

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Lesser General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

See [LICENSE](LICENSE) for details.

## 🙏 Credits

- Original LibreSpeed by [Federico Dossena](https://github.com/adolfintel)
- Icons and UI design customized for KnowYourSpeed
- Built with vanilla JavaScript, PHP, and love ❤️

## 📞 Support

- 🐛 **Bug Reports:** [GitHub Issues](https://github.com/yourusername/knowyourspeed/issues)
- 💬 **Questions:** [GitHub Discussions](https://github.com/yourusername/knowyourspeed/discussions)
- 📧 **Email:** your.email@example.com

## ⭐ Star Us!

If you find this useful, please give us a star on GitHub! ⭐

---

**Made with ❤️ for the open source community**

[Website](#) | [Demo](#) | [Documentation](#) | [GitHub](https://github.com/yourusername/knowyourspeed)
