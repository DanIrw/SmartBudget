
# SmartBudget

SmartBudget is a native Android budgeting utility application developed for the ICT602 Mobile Technology and Development individual assignment.

## 1. Project Overview

SmartBudget helps users manage their personal finances, monitor their spending and avoid exceeding their available budget. The application is designed mainly for university students who need a simple way to manage their daily expenses.

## 2. Application Features

- Home dashboard displaying the latest budget overview.
- Calculation of remaining budget.
- Calculation of daily spending limit.
- Projection of final spending.
- Budget status monitoring.
- Input validation and overspending warnings.
- Local calculation history with date and time.
- Clear history functionality.
- Share budget results using Android Share Intent.
- About screen with student information and GitHub repository link.
- Custom SmartBudget launcher icon.

## 3. Application Screens

| Screen | Description |
|---|---|
| Home | Displays the latest budget summary and spending progress. |
| Calculator | Accepts user inputs and calculates budget results. |
| History | Displays previously saved budget calculations. |
| About | Provides application information, student details and repository link. |

## 4. Calculation Rules

### Remaining Budget

Remaining Budget = Total Budget - Amount Spent

### Daily Spending Limit

Daily Spending Limit = Remaining Budget / Days Remaining

### Projected Final Spending

Projected Final Spending = Amount Spent + (Average Daily Spending x Days Remaining)

### Budget Status

- On Track: Projected spending does not exceed the total budget.
- Spending May Exceed Budget: Projected spending exceeds the total budget.
- Already Over Budget: Amount spent exceeds the total budget.

## 5. Technologies Used

- Android Studio
- Kotlin
- XML Layouts
- Material Design
- SharedPreferences
- JSON
- Android Intent
- Git and GitHub

## 6. Project Structure

- MainActivity.kt - Home dashboard and navigation.
- CalculatorActivity.kt - Budget calculations, input validation and result sharing.
- HistoryActivity.kt - Displays and manages saved calculations.
- AboutActivity.kt - Displays application and student information.
- BudgetHistory.kt - Handles local storage and retrieval.
- res/layout - Application screen layouts.
- res/drawable - Custom backgrounds and UI elements.
- res/values - String, color, dimension and theme resources.
- res/mipmap - Application launcher icons.

## 7. Installation and Setup

1. Clone or download this repository.
2. Open Android Studio.
3. Select Open and locate the SmartBudget project folder.
4. Allow Gradle synchronization to complete.
5. Connect an Android device with USB debugging enabled or configure an Android emulator.
6. Click Run to build and launch the application.

Repository URL:

https://github.com/DanIrw/SmartBudget

## 8. Application Testing

Eight manual test cases were conducted on a physical Android device.

| Test Category | Number of Tests | Passed |
|---|---:|---:|
| Normal | 4 | 4 |
| Boundary | 2 | 2 |
| Invalid | 2 | 2 |
| Total | 8 | 8 |

The tests covered budget calculations, overspending, decimal inputs, boundary values and invalid inputs.

Local storage and history retrieval were also tested.


## 9. Application Screenshots

### Home Dashboard

<img src="screenshots/home.png" width="280" alt="Home Dashboard">

### Budget Calculator

<img src="screenshots/calculator.png" width="280" alt="Budget Calculator">

### Calculation History

<img src="screenshots/history.png" width="280" alt="Calculation History">

### About Screen

<img src="screenshots/about.png" width="280" alt="About Screen">


## 10. Known Limitations

- The application stores data locally on the device.
- Cloud synchronization is not available.
- The application uses Malaysian Ringgit (RM).
- Spending information must be entered manually.
- Testing on additional screen sizes has not yet been completed.

## 11. Future Improvements

- Add expense categories.
- Introduce spending charts and financial summaries.
- Provide budget reminder notifications.
- Support multiple currencies.
- Introduce cloud backup and synchronization.

## 12. Developer Information

- Name: Danish Irwan Bin Mohd Azrul
- Student ID: 2025241482
- Group: CS2703B2
- Programme: CS270
- Course: ICT602

## 13. Copyright

© 2026 SmartBudget. All rights reserved.

This application was developed for academic purposes.
