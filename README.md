# 🔐 Password Entropy Analyzer

> A lightweight, client-side security utility engineered to evaluate password strength using combinatorial information entropy models and real-time Regular Expression (`RegEx`) analysis.

---

## 🚀 Live Visual Demo

<img width="449" height="328" alt="Password Entropy Analyzer" src="[https://github.com/user-attachments/assets/a14d936a-c621-475f-b50f-97fb4b2b16e0](https://github.com/user-attachments/assets/a14d936a-c621-475f-b50f-97fb4b2b16e0)" />

---

## 🧠 Architectural Overview & Core Logic

Unlike basic password checkers that rely solely on static checkbox rules (e.g., requiring one capital letter), this tool uses **Combinatorial Entropy** to estimate the mathematical unpredictability of a password.

### 1️⃣ Dynamic Character Pool Evaluation ($R$)
The engine evaluates the input string at runtime using Regular Expressions (`RegEx`) to calculate the active character pool size ($R$):

* **Lowercase letters `[a-z]`** ➔ Adds `26` to the pool
* **Uppercase letters `[A-Z]`** ➔ Adds `26` to the pool
* **Numeric digits `[0-9]`** ➔ Adds `10` to the pool
* **Special characters/symbols `[^a-zA-Z0-9]`** ➔ Adds `32` to the pool

### 2️⃣ Information Entropy Calculation
Security score is computed in **bits** using the standard logarithmic entropy formula:

$$E = L \times \log_2(R)$$

*Where $L$ is the password length and $R$ is the detected character pool size.*

### 3️⃣ Brute-Force Time Complexity Estimation
To estimate resistance against offline attacks, the total search space ($R^L$) is divided by a baseline automated cluster running at **100 billion guesses per second**:

$$\text{Time to Crack} = \frac{R^L}{100{,}000{,}000{,}000}$$

---

## 🛠️ Tech Stack & Implementation Details

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | HTML5 | Semantic structural architecture |
| **Styling** | CSS3 | Dynamic UI states & smooth transitions |
| **Engine** | Vanilla JavaScript (ES6+) | Real-time entropy calculation & DOM updates |
| **Privacy** | Zero Dependencies | Client-side execution with no backend network calls |

---

## ⚡ Key Engineering Features

* **Real-Time Input Evaluation:** Updates entropy score, crack-time estimate, and visual strength meter instantaneously as the user types.
* **Entropy Bit Categorization:**
  * `Entropy < 28 bits` ➔ **Very Weak** (Immediate offline cracking risk)
  * `Entropy 28 – 39 bits` ➔ **Weak**
  * `Entropy 40 – 59 bits` ➔ **Medium Strength**
  * `Entropy ≥ 60 bits` ➔ **High Security**
* **Client-Side Sandbox Execution:** Runs strictly in the browser with no backend API or network transmission, keeping entered passwords local to the device.

---

## 📦 Local Installation & Quickstart

1. **Clone the repository:**
   ```bash
   git clone https://github.com/NehaShrivastava-Tech/Password-Entropy-Analyzer.git
   ```

2. **Navigate into the project directory:**
   ```bash
   cd Password-Entropy-Analyzer
   ```

3. **Launch the App:**
   Open `index.html` in your browser, or run it using the VS Code **Live Server** extension.
