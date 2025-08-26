# 📱 ServiceLab – Mastering Android Services  

> A comprehensive Android project to **learn, practice, and master all types of Services** (`Started`, `Bound`, and `Foreground`) with **real-world use cases**.  
> Inspired by apps like WhatsApp, Spotify, Uber, and Google Maps.  

---

## 📌 Overview  

Android Services are essential for handling **background tasks**. But beginners often struggle with the differences between:  
- ✅ **Started Services** – "Fire and forget" background tasks.  
- ✅ **Bound Services** – Two-way communication between Activity & Service.  
- ✅ **Foreground Services** – Ongoing tasks with persistent notifications.  

This project combines **all three types** into **one complex learning app** with **real-world scenarios**.  

---

## 🎯 Learning Goals  

- Understand **when and why** to use each Service type.  
- Implement **real-world scenarios** (not just textbook demos).  
- Learn **Activity ↔ Service communication** (`bindService`, `Messenger`, callbacks).  
- Master **Foreground Notifications** for long-running tasks.  
- Explore **Service lifecycle** (`onCreate`, `onStartCommand`, `onBind`, `onDestroy`).  
- Visualize **differences between Service types** in one dashboard.  

---

## 📂 Project Structure  

```
ServiceLab/
├── MainMenuActivity  (Dashboard with ViewPager + BottomSheet)
├── services/
│    ├── started/     (Backup, Sync, Downloader…)
│    ├── bound/       (Music, Location, Chat…)
│    ├── foreground/  (Navigation, Music, Call…)
│    └── monitor/     (Lifecycle Logger)
├── utils/
│    └── NotificationHelper.java
├── res/
│    ├── layout/
│    └── drawable/
└── README.md

```

---

## 🖼️ Screens (Planned)

- **Main Dashboard** → ViewPager with 4 tabs (Started, Bound, Foreground, Monitor).  
- **Started Services Page** → Buttons to trigger background tasks (backup, sync, etc.).  
- **Bound Services Page** → Real-time updates (music control, location updates).  
- **Foreground Services Page** → Persistent notifications (maps nav, calls, file transfer).  
- **Service Monitor Page** → Logs lifecycle methods of each service.  

---

## 📑 Features  

### 🔹 1. Started Services Playground  
Tasks that **run in background** until finished or stopped.  
- WhatsApp-like **Backup Service**  
- News App **Offline Sync**  
- Expense Tracker **Auto-Uploader**  
- Image Compressor Service  
- Lesson Downloader  

---

### 🔹 2. Bound Services Playground  
Services that allow **two-way interaction** with Activities.  
- Spotify-like **Music Control**  
- Uber-like **Live Location Tracker**  
- Chat Messenger (send message, get reply)  
- Stock Market Price Updater  
- Weather Updates  

---

### 🔹 3. Foreground Services Playground  
Services that **must show ongoing notifications**.  
- Google Maps-style **Navigation**  
- Fitbit-like **Step Tracker**  
- WhatsApp-style **Call Service**  
- Spotify/YouTube Music **Media Controls**  
- File Transfer with progress bar  

---

### 🔹 4. Service Lifecycle Monitor  
- Logs `onCreate`, `onStartCommand`, `onBind`, `onUnbind`, `onDestroy`.  
- Shows which service is currently running.  
- Comparison table: Started vs Bound vs Foreground.  

---

## 🛠️ Tech Stack  

- **Language**: Java (Android)  
- **UI**: ViewPager + BottomSheet Navigation  
- **Database**: SQLite (for mock sync & offline data)  
- **Networking**: Retrofit/OkHttp (for fake API calls)  
- **Notifications**: Android NotificationManager  
- **Background Execution**: Services (not WorkManager, to stay focused on Services)  

---

## 🚀 How to Run  

1. Clone the repo:  
   ```bash
   git clone https://github.com/yourusername/ServiceLab.git
   cd ServiceLab
   ```

2. Open in **Android Studio**.
3. Run on emulator/physical device (Android 8+ recommended).

---

## 📊 Service Type Comparison

| Feature               | Started Service | Bound Service | Foreground Service          |
| --------------------- | --------------- | ------------- | --------------------------- |
| Background task       | ✅               | ✅             | ✅                           |
| Two-way communication | ❌               | ✅             | ✅ (via bind)                |
| Needs Notification    | ❌               | ❌             | ✅                           |
| Example Apps          | WhatsApp backup | Spotify, Uber | Google Maps, WhatsApp Calls |

---

## 📚 Future Enhancements

* 🔄 Add **WorkManager vs Service** comparison.
* 🌐 Add **real API integration** for weather/news.
* 🛡️ Add **permissions handling** for location & storage.
* 📈 Add **graphical charts** for service logs.

---

## 🤝 Contribution

Contributions are welcome!

* Fork this repo
* Create a feature branch
* Submit a PR with clear description

---

## 📜 License

MIT License © 2025 \[Thogaruchesti-hemanth]

---

## 🙌 Acknowledgements

Inspired by real-world apps:

* **WhatsApp** (Backup, Calls)
* **Spotify** (Music Controls)
* **Uber** (Live Location)
* **Google Maps** (Navigation)
* **Fitbit** (Step Tracking)

---
