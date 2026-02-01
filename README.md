make the text for GitHub README.md

# SBI Account Balance Tracker

A simple Android app built in **Java (JDK 7)** using **AIDE PRO** that fetches your SBI account balance via SMS parsing and visualizes your financial history.

[
[
[

## ✨ Features

- **SMS Balance Fetching** - Automatically reads SBI account balance SMS messages
- **Balance History Graph** - Visual timeline of your account balance trends
- **Date Range Search** - Filter history by specific dates
- **SMS Import** - Import old SMS conversations for complete history
- **Excel Export** - Generate detailed reports exportable to Excel
- **Dark Mode UI** - Modern design with red accents & glassmorphism effects

## 📱 Screenshots

| Balance Graph | History Search | Excel Export |
|---------------|----------------|--------------|
|  |  |  |

## 🎯 Quick Demo
```
Fetch → Parse SMS → Generate Graph → Export Report
All from your latest SBI balance notifications!
```

## 📥 Download

Latest APK: [Download v1.0.0](https://github.com/yourusername/sbi-balance-tracker/releases/latest)

**Compatible with Android 4.1+ (API 16)**

## 🚀 Getting Started

### 📲 Install
1. Download the latest APK from [Releases](https://github.com/yourusername/sbi-balance-tracker/releases)
2. Enable "Install from unknown sources" in Android settings
3. Install and grant SMS permissions

### 🔧 Build Yourself
```
Requirements: AIDE PRO, JDK 7
1. Clone/Download this repo
2. Open in AIDE PRO
3. Build → Sign APK
4. Install on device
```

## 🎨 UI Design
```
Theme: Dark Mode + Red (#FF0000)
Effects: Glassmorphism (frosted glass overlays)
Layout: Material Design 2.0 principles
```

## 📋 Permissions Required
```
- SMS_READ: Parse balance notifications
- WRITE_EXTERNAL_STORAGE: Excel export
```

## 🛠️ Tech Stack
```
• Java (JDK 7 compatible)
• AIDE PRO (Mobile IDE)
• Android SDK API 16+
• Chart Libraries (Custom Canvas drawing)
• Apache POI (Excel generation)
```

## 📈 Sample Graph Output
```
Balance trends over time with:
- Daily/Weekly/Monthly views
- Positive/Negative change indicators
- Exportable data points
```

## 🔗 Exports Generated
```
Excel Report includes:
├── Account Summary
├── Transaction History
├── Monthly Trends
└── Balance Chart Data
```

## 📝 Usage Instructions

1. **First Launch**: Grant SMS read permission
2. **Auto Detection**: App scans recent SBI SMS automatically
3. **View Graph**: Tap graph to zoom/scroll through history
4. **Search**: Filter by date range (e.g., "Last 3 months")
5. **Import**: Select old SMS conversations for backfill
6. **Export**: Generate Excel report → Share via WhatsApp/Email

## ⚙️ Settings
```
• Auto-refresh interval
• Currency format (₹)
• Graph themes (Red/Dark)
• SMS keywords (customizable)
• Backup to Google Drive
```

## 🤝 Contributing
1. Fork the repository
2. Create feature branch (`git checkout -b feature/sms-parser`)
3. Commit changes (`git commit -m 'Add SMS parser'`)
4. Push to branch (`git push origin feature/sms-parser`)
5. Open Pull Request

## 📄 License
This project is licensed under MIT License - see [LICENSE](LICENSE) file.

## 🙏 Acknowledgments
- Built with **AIDE PRO** on mobile
- **SBI SMS format** documentation
- Android developers community

***

<div align="center">
Built with ❤️ for personal finance tracking<br>
<span style="font-size: 0.8em; opacity: 0.7;">
⭐ Star if this helps your SBI tracking!
</span>
</div>

