# Ex.06 Design of a Standard Calculator

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Smart Calculator</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #667eea, #764ba2);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
}

.calculator {
    background: #222;
    width: 330px;
    padding: 25px;
    border-radius: 20px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.4);
}

h2 {
    color: white;
    text-align: center;
    margin-bottom: 20px;
}

.display {
    background: #eee;
    border-radius: 10px;
    padding: 15px;
    min-height: 85px;
    margin-bottom: 20px;
    text-align: right;
    overflow-wrap: anywhere;
}

#input {
    color: #666;
    font-size: 16px;
    min-height: 20px;
}

#result {
    color: #222;
    font-size: 28px;
    font-weight: bold;
    margin-top: 5px;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

button {
    height: 55px;
    border: none;
    border-radius: 10px;
    background: #444;
    color: white;
    font-size: 20px;
    cursor: pointer;
    transition: 0.2s;
}

button:hover {
    background: #666;
    transform: scale(1.04);
}

.operator {
    background: #ff9500;
}

.clear {
    background: #e74c3c;
}

.delete {
    background: #3498db;
}

.equal {
    background: #27ae60;
    grid-row: span 2;
    height: 120px;
}

.zero {
    grid-column: span 2;
}

button:active {
    transform: scale(0.95);
}

footer {
    color: #bbb;
    text-align: center;
    font-size: 11px;
    margin-top: 18px;
}
</style>
</head>

<body>

<div class="calculator">

    <h2>My Calculator</h2>

    <div class="display">
        <div id="input">0</div>
        <div id="result">0</div>
    </div>

    <div class="buttons">

        <button class="clear" onclick="clearAll()">C</button>
        <button class="delete" onclick="deleteLast()">DEL</button>
        <button class="operator" onclick="addOperator('÷')">÷</button>
        <button class="operator" onclick="addOperator('×')">×</button>

        <button onclick="addNumber('7')">7</button>
        <button onclick="addNumber('8')">8</button>
        <button onclick="addNumber('9')">9</button>
        <button class="operator" onclick="addOperator('−')">−</button>

        <button onclick="addNumber('4')">4</button>
        <button onclick="addNumber('5')">5</button>
        <button onclick="addNumber('6')">6</button>
        <button class="operator" onclick="addOperator('+')">+</button>

        <button onclick="addNumber('1')">1</button>
        <button onclick="addNumber('2')">2</button>
        <button onclick="addNumber('3')">3</button>
        <button class="equal" onclick="calculate(true)">=</button>

        <button class="zero" onclick="addNumber('0')">0</button>
        <button onclick="addDecimal()">.</button>

    </div>

    <footer>Designed using HTML, CSS & JavaScript</footer>

</div>

<script>

let expression = "";

const input = document.getElementById("input");
const result = document.getElementById("result");

function updateDisplay() {
    input.textContent = expression || "0";
}

function addNumber(number) {
    expression += number;
    updateDisplay();
    calculate(false);
}

function addDecimal() {
    const current = expression.split(/[+\−×÷]/).pop();

    if (!current.includes(".")) {
        expression += ".";
        updateDisplay();
        calculate(false);
    }
}

function addOperator(operator) {
    if (expression === "" && operator !== "−") return;

    if (/[+\−×÷.]$/.test(expression)) {
        expression = expression.slice(0, -1);
    }

    expression += operator;
    updateDisplay();
    result.textContent = "0";
}

function clearAll() {
    expression = "";
    input.textContent = "0";
    result.textContent = "0";
}

function deleteLast() {
    expression = expression.slice(0, -1);
    updateDisplay();
    calculate(false);
}

function calculate(finalAnswer = false) {
    try {
        if (!expression || /[+\−×÷.]$/.test(expression)) {
            if (finalAnswer) result.textContent = "Invalid Input";
            return;
        }

        let formatted = expression
            .replace(/×/g, "*")
            .replace(/÷/g, "/")
            .replace(/−/g, "-");

        if (!/^[0-9+\-*/.]+$/.test(formatted)) {
            throw new Error("Invalid Input");
        }

        // Safe arithmetic parser
        const tokens = formatted.match(
            /(?:\d+(?:\.\d*)?|\.\d+)|[+\-*/]/g
        );

        if (!tokens || tokens.join("") !== formatted) {
            throw new Error("Invalid Input");
        }

        let values = [];
        let operators = [];
        let expectNumber = true;

        for (let i = 0; i < tokens.length; i++) {
            let token = tokens[i];

            if (expectNumber) {
                if (token === "-" || token === "+") {
                    let sign = token === "-" ? -1 : 1;
                    i++;

                    if (i >= tokens.length ||
                        !/^(?:\d+(?:\.\d*)?|\.\d+)$/.test(tokens[i])) {
                        throw new Error("Invalid Input");
                    }

                    values.push(sign * Number(tokens[i]));
                } else if (/^(?:\d+(?:\.\d*)?|\.\d+)$/.test(token)) {
                    values.push(Number(token));
                } else {
                    throw new Error("Invalid Input");
                }

                expectNumber = false;
            } else {
                if (!["+", "-", "*", "/"].includes(token)) {
                    throw new Error("Invalid Input");
                }

                operators.push(token);
                expectNumber = true;
            }
        }

        if (expectNumber) throw new Error("Invalid Input");

        // Multiplication and division first
        for (let i = 0; i < operators.length;) {
            if (operators[i] === "*" || operators[i] === "/") {
                let a = values[i];
                let b = values[i + 1];

                if (operators[i] === "/" && b === 0) {
                    throw new Error("Cannot divide by zero");
                }

                let answer = operators[i] === "*" ? a * b : a / b;

                values.splice(i, 2, answer);
                operators.splice(i, 1);
            } else {
                i++;
            }
        }

        // Addition and subtraction
        let answer = values[0];

        for (let i = 0; i < operators.length; i++) {
            answer = operators[i] === "+"
                ? answer + values[i + 1]
                : answer - values[i + 1];
        }

        if (!Number.isFinite(answer)) {
            throw new Error("Invalid Result");
        }

        answer = Number(answer.toPrecision(12));
        result.textContent = answer;

        if (finalAnswer) {
            expression = String(answer);
            updateDisplay();
        }

    } catch (error) {
        resultDisplay.textContent = error.message;
    }
}

</script>

</body>
</html>
```

## OUTPUT:
https://r-saran-16.github.io/Calculator/
 
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
