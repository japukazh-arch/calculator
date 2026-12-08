# EX NO 06 - JavaScript Calculator
## Date: 08/12/2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM

```
//simple_calc.html

<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>
    <style>
        body {
            margin: 0;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .calc {
            width: 280px;
            margin: 100px auto;
            padding: 20px;
            border: 1.5px solid #333;
            background-color: #fff;
            border-radius: 10px;
            text-align: center;
        }

        h1 {
            text-align: center;
            font-size: 24px;
        }

        #cal {
            width: 95%;
            height: 40px;
            margin-bottom: 10px;
            font-size: 20px;
            text-align: right;
        }

        input[type="button"] {
            width: 60px;
            height: 50px;
            margin: 3px;
            font-size: 18px;
            cursor: pointer;
        }

        input[value="="] {
            background-color: green;
        }

        input[value="C"] {
            background-color: red;
        }

    </style>
</head>
<body>

    <h1>PUKAZH GNANA VAENDHAR J (26019545)</h1>
    <h2>Simple Calculator</h2>

    <div class="calc">
        <input type="text" id="cal" readonly>

        <div>
            <input type="button" value="1" onclick="cal.value+='1'">
            <input type="button" value="2" onclick="cal.value+='2'">
            <input type="button" value="3" onclick="cal.value+='3'">
            <input type="button" value="+" onclick="cal.value+='+'">
        </div>

        <div>
            <input type="button" value="4" onclick="cal.value+='4'">
            <input type="button" value="5" onclick="cal.value+='5'">
            <input type="button" value="6" onclick="cal.value+='6'">
            <input type="button" value="-" onclick="cal.value+='-'">
        </div>

        <div>
            <input type="button" value="7" onclick="cal.value+='7'">
            <input type="button" value="8" onclick="cal.value+='8'">
            <input type="button" value="9" onclick="cal.value+='9'">
            <input type="button" value="*" onclick="cal.value+='*'">
        </div>

        <div>
            <input type="button" value="0" onclick="cal.value+='0'">
            <input type="button" value="=" onclick="cal.value=eval(cal.value)">
            <input type="button" value="C" onclick="cal.value=''">
            <input type="button" value="/" onclick="cal.value+='/'">
        </div>
    </div>

</body>
</html>
```

## OUTPUT

<img width="1920" height="1080" alt="Screenshot (72)" src="https://github.com/user-attachments/assets/c26529e1-78df-4e0e-a537-4c66ed611293" />

<img width="1920" height="1080" alt="Screenshot (73)" src="https://github.com/user-attachments/assets/a6db9d27-cbe7-415f-b4b9-f6d9efc80210" />

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
