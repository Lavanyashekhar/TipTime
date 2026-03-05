TipTime – Jetpack Compose Tip Calculator
📱 Project Overview

TipTime is an Android Tip Calculator application built using Kotlin and Jetpack Compose with Material 3.
The app allows users to enter a bill amount, choose a tip percentage, optionally round up the tip, and instantly view the calculated result in formatted currency.

This project demonstrates modern Android UI development using declarative UI principles.

🏗️ Project Structure

The project follows a clean Android structure:

app
 ├── manifests
 ├── kotlin+java
 │     └── MainActivity.kt
 ├── res
 │     ├── drawable
 │     ├── mipmap
 │     ├── values
 │           ├── colors.xml
 │           ├── strings.xml
 │           └── themes.xml

MainActivity.kt → Contains UI layout and business logic

strings.xml → Stores all string resources

themes.xml / colors.xml → Defines Material 3 theme styling

🚀 Application Flow
1️⃣ User Inputs

Bill Amount (Numeric input field)

Tip Percentage (Numeric input field)

Round Up Tip (Switch toggle)

2️⃣ State Handling

The app uses:

var amountInput by remember { mutableStateOf("") }
var tipInput by remember { mutableStateOf("") }
var roundUp by remember { mutableStateOf(false) }

This ensures UI automatically updates when values change.

3️⃣ Tip Calculation Logic
tip = (tipPercent / 100) * amount

If "Round Up" is enabled → ceil() is used

Result is formatted using:

NumberFormat.getCurrencyInstance()
🎨 UI Components Used

Surface

Column

Row

Text

TextField

Switch

Icon

MaterialTheme

Scrollable layout using verticalScroll

🛠️ Technologies Used

Kotlin

Jetpack Compose

Material 3

Android Studio

State Management (remember, mutableStateOf)

Currency Formatting (NumberFormat)
