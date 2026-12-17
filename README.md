# Patungin

**Offline-first split bill app with receipt scanning.**

![Flutter](https://img.shields.io/badge/Flutter-1D4ED8?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-2563EB?style=for-the-badge&logo=dart&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3B82F6?style=for-the-badge&logo=sqlite&logoColor=white)
![ML Kit](https://img.shields.io/badge/ML_Kit-1E3A8A?style=for-the-badge&logo=google&logoColor=white)

<p align="center">
  <img src="assets/preview.png" alt="Patungin preview" width="280" />
</p>

## ✨ Key Features

- **Scan receipts** with on-device OCR, or enter items manually
- **Review and fix** items, with flags for uncertain text
- **Assign items** to people, with flexible portions (1×, 2×, and so on)
- **Split tax, service, and discounts** proportionally, down to the exact rupiah
- **Settle debts** and see who pays whom
- **Share the breakdown** as text or a PNG image

## 🛠 Tech Stack

- **App:** Flutter, Dart, Riverpod, go_router
- **Local data:** Drift (SQLite)
- **OCR:** Google ML Kit text recognition
- **Sharing:** share_plus

## 🚀 Getting Started

**Prerequisites:** Flutter SDK (stable). Android is the primary target.

```bash
git clone https://github.com/byluckyy17/Patungin.git
cd Patungin

flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter run
```

Money is stored and calculated as `int`. The app does not use `double` for currency.

## 🔗 Links

- **Repository:** [github.com/byluckyy17/Patungin](https://github.com/byluckyy17/Patungin)
- **Related projects:** [SakuSales](https://github.com/byluckyy17/SakuSales) · [Fintrack](https://github.com/byluckyy17/Fintrack) · [Cemiloo](https://github.com/byluckyy17/Cemiloo)
