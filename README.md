# 21days.github.io
Give date of 21 days later
<!DOCTYPE html>
<html>
<head>
    <title>21-Day Calculator</title>
</head>
<body>
    <h2>21-Day Date Calculator</h2>

    <input type="text" id="dateInput" placeholder="Enter a date">
    <button onclick="calculate()">Calculate</button>

    <p id="result"></p>

    <script>
        function calculate() {
            const input = document.getElementById("dateInput").value;

            const date = new Date(input);

            if (isNaN(date)) {
                document.getElementById("result").innerText =
                    "Invalid date";
                return;
            }

            date.setDate(date.getDate() + 21);

            document.getElementById("result").innerText =
                date.toDateString();
        }
    </script>
</body>
</html>
