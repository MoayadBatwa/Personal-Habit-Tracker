# Habit Checker ✅

Habit Checker is a Flutter application designed to help users build and track daily habits.  
The app allows users to create habits and mark daily completion using a clean and simple interface.

---

## 📖 Project Overview 

Project Name: Habit Checker

This app provides:

- 🔐 User Authentication (Login & Sign Up)
- 📝 Habit Management (Add & Delete habits)
- ✅ Daily Habit Tracking (Mark habits as completed)
- 📊 Progress Logging using Supabase database
- 🔗 Real-time data synced per user account

The app ensures each user has their own personalized habit tracker with secure authentication.

---

## 📱 App Flow

1. User opens the app
2. Signs up or logs in
3. Lands on Habits Screen
4. Adds a new habit (e.g. Drink water, Read, Walk)
5. Marks habit as completed daily using the checkbox
6. Data is stored and synced with Supabase

---

## 🧠 Features

- 🔐 Email & Password Authentication (Supabase Auth)
- 📝 Add new habits dynamically
- 🗑 Delete habits
- ✅ Daily completion tracking per habit
- 📊 Habit logs stored in database
- 🔄 Real-time data updates per user
- 📅 Habit History: tap a habit to view full daily logs (completed / not completed) for today and past dates
- 🧩 Clean Architecture (Data / Domain / Presentation)
- ⚡ State Management using Cubit

---

## 📸 Screenshots

<img width="1206" height="2622" alt="Simulator Screenshot - iPhone 17 - 2026-07-01 at 22 37 21" src="https://github.com/user-attachments/assets/522c19d9-23ee-44f9-9364-e31fd73f4f38" />

<img width="1206" height="2622" alt="Simulator Screenshot - iPhone 17 - 2026-07-01 at 22 37 26" src="https://github.com/user-attachments/assets/b2a6cdbe-ed33-4ea5-86c5-a84c36300a40" />

<img width="1206" height="2622" alt="Simulator Screenshot - iPhone 17 - 2026-07-01 at 22 37 32" src="https://github.com/user-attachments/assets/0760560f-e875-48af-8aa1-c03056668c7c" />

---

## 🗄 Database Structure (Supabase)

### 👤 profiles
- id (UUID, PK, FK → auth.users.id)
- username (Text)
- created_at (Timestamp)

---

### 📝 habits
- id (UUID, Primary Key)
- title (Text)
- user_id (UUID, FK → auth.users.id)
- created_at (Timestamp)

---

### 📊 habit_logs
- id (UUID, Primary Key)
- habit_id (UUID, FK → habits.id)
- log_date (Date)
- is_completed (Boolean, default: false)

---

## 📦 Packages Used

- flutter_bloc
- supabase_flutter
- get_it
- injectable
- equatable
- json_annotation
- freezed
- dio
- go_router
- any_image_view
- uuid
- lottie
- flutter_launcher_icons
