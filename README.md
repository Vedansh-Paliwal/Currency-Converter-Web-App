# 💱 Currency Converter (HTML, CSS, JavaScript)

A simple and clean **Currency Converter** web app built using **HTML, CSS, and JavaScript**.  
It uses a **public, free currency API** to fetch real-time exchange rates and updates flags automatically based on selected currencies.

---

## 🚀 Features

- Convert any currency to another in real-time  
- Automatically fetches **live exchange rates**  
- Dropdowns filled dynamically using a currency–country mapping  
- Flag updates instantly when selecting currencies  
- Input validation (minimum amount = 1)  
- Clean and responsive UI  

---

## 🔗 API Used

This project uses the free public API: https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest


No API key required.  
This API is provided openly via jsDelivr and maintained by **Fawaz Ahmed**.

---

## 🧠 How It Works

- On page load, JavaScript fills both dropdowns using `countryList`
- When the user selects a currency, its corresponding flag updates automatically
- When the user clicks **Get Exchange Rate**:
  1. The app fetches JSON from the public API  
  2. Extracts the conversion rate  
  3. Calculates the final amount  
  4. Displays the result as:  
     ```
     100 USD = 8330.45 INR
     ```

---

## 📁 Project Structure

📦 Currency-Converter
┣ 📜 index.html
┣ 📜 style.css
┣ 📜 app.js
┗ 📜 codes.js (currency → country code mapping)

---

## 🛠 Technologies Used

- **HTML**  
- **CSS**  
- **JavaScript (fetch API)**  

---

## ▶️ How to Run

1. Clone or download the project  
2. Open `index.html` in your browser  
3. Enter an amount and convert between currencies  

---

## 🙌 Credits

The currency API is powered by **@fawazahmed0**  
GitHub: https://github.com/fawazahmed0/currency-api  

The project UI and JavaScript logic are created entirely by **me**.

---

Enjoy converting currencies! 🌍