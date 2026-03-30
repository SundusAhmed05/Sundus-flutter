## Project Title
BlueSky Energy — Electricity Monitoring Mobile Application


## Research Problem
How can electricity customers easily track and monitor their energy consumption and expenses without needing to contact their provider or wait for a monthly bill? Many customers have no real-time visibility into how much electricity they are using or how much it is costing them. This project addresses that problem by providing a dedicated mobile app for BlueSky Energy customers to monitor their usage and expenses at any time.


## Motivation
This project is important because it gives electricity customers full visibility and control over their energy consumption. By allowing users to monitor their kilowatt usage and expenses directly from their phone, the app helps customers make smarter energy decisions, avoid unexpected bills, and better manage their household or business costs. It modernises the relationship between BlueSky Energy and its customers through a simple and accessible digital experience.


## Control Flow
1. User opens the BlueSky Energy app on their Android device
2. User is presented with the home dashboard
3. Dashboard displays current electricity usage in kilowatts (kWh)
4. Dashboard displays current expenses and cost breakdown
5. User can monitor usage over time (daily, weekly, monthly)
6. User can view detailed expense reports
7. App updates data in real time to reflect current consumption


## Implementation Strategy

### Code Structure
| File / Folder | Description |
|------|-------------|
| lib/main.dart | Entry point of the Flutter application |
| lib/screens/ | All app screens (dashboard, usage, expenses) |
| lib/widgets/ | Reusable UI components |
| pubspec.yaml | App dependencies and configuration |

### Modules & Logic
- **Flutter** — Cross-framework used to build the Android app UI
- **Dart** — Programming language used for all app logic
- **Dashboard Module** — Displays real-time kilowatt usage and cost summary
- **Usage Monitor** — Tracks and visualises electricity consumption over time
- **Expense Tracker** — Shows cost breakdown and billing information

### Key Features
- Real-time electricity usage monitoring in kilowatts (kWh)
- Expense tracking and cost breakdown
- Daily, weekly, and monthly usage reports
- Clean and modern UI designed for BlueSky Energy customers
- Android platform support
