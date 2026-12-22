# autocad-volumes
Бесплатный плагин для AutoCAD Civil 3D 2020: картограммы земляных работ и расчет объемов. / Free open-source Civil 3D plugin for earthwork volume cartograms.

<div align="center">

# 📐 Civil 3D Kartogramma

**Бесплатная надстройка для AutoCAD Civil 3D 2020 — построение картограмм земляных работ**

![Status](https://img.shields.io/badge/status-planning-blue?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![Civil 3D](https://img.shields.io/badge/Civil_3D-2020-0696D7?style=for-the-badge&logo=autodesk&logoColor=white)
![C#](https://img.shields.io/badge/core-C%23_/.NET-239120?style=for-the-badge&logo=csharp&logoColor=white)

</div>

---

## 📝 Описание

**Civil 3D Kartogramma** — open-source надстройка для AutoCAD Civil 3D 2020, реализующая классический метод построения **картограмм земляных работ по квадратам сетки** (аналог функционала ПО КРЕДО).

Civil 3D отлично считает объёмы «между поверхностями», но классическую картограмму с красными отметками, линией нулевых работ и ведомостью объёмов по квадратам — штатными средствами сделать неудобно. Этот плагин закрывает эту нишу.

## ✨ Возможности (планируемые)

- 🟦 Автоматическое построение сетки квадратов заданного размера
- 📍 Интерполяция отметок существующего и проектного рельефа в узлах сетки
- 🔴 Расчёт **рабочих (красных) отметок** в каждом углу квадрата
- 📏 Построение **линии нулевых работ**
- 🧮 Подсчёт объёмов выемки и насыпи
- 📋 Оформление картограммы на чертеже
- 📤 Экспорт результатов в CSV / Excel

## 🏗 Архитектура

Плагин построен на **.NET API** AutoCAD Civil 3D:

- **C# (.NET Framework 4.8)** — основной язык (требование Civil 3D 2020)
- **AutoCAD .NET API** + **Civil 3D .NET API** — работа с поверхностями `TinSurface`, точками `CogoPoint`
- **Python** — прототипирование алгоритмов, тесты, визуализация

## 🗺 Дорожная карта

- [x] Инициализация репозитория
- [ ] Исследование Civil 3D .NET API
- [ ] Прототип алгоритма на Python
- [ ] Ядро на C# (`Kartogramma.Core`)
- [ ] Интеграция с Civil 3D API
- [ ] Команда `_KARTOGRAMMA` в AutoCAD
- [ ] Релиз **v0.1.0**

## 🚀 Установка

*(Будет заполнено после релиза v0.1.0)*

1. Скачать `.dll` из раздела Releases
2. В Civil 3D 2020 выполнить `NETLOAD`
3. Выбрать `Kartogramma.UI.dll`
4. Выполнить команду `KARTOGRAMMA`

## 📄 Лицензия

MIT License. Подробности в файле [LICENSE](LICENSE).