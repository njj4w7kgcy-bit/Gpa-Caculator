# Gpa-Caculator
Calculate your GPA
<!DOCTYPE html>
<html>
<head>
    <title>GPA Calculator</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 500px;
            margin: 40px auto;
            text-align: center;
        }
        input {
            width: 80px;
            padding: 5px;
            margin: 5px;
        }
        button {
            padding: 10px 20px;
            cursor: pointer;
        }
    </style>
</head>
<body>

<h1>GPA Calculator</h1>

<p>Enter your grades (0–100):</p>

<input type="number" id="g1">
<input type="number" id="g2">
<input type="number" id="g3">
<input type="number" id="g4">

<br><br>

<button onclick="calculateGPA()">Calculate GPA</button>

<h2 id="result"></h2>

<script>
function calculateGPA() {
    let grades = [
        Number(document.getElementById("g1").value),
        Number(document.getElementById("g2").value),
        Number(document.getElementById("g3").value),
        Number(document.getElementById("g4").value)
    ];

    let avg = grades.reduce((a,b)=>a+b,0) / grades.length;

    let gpa;

    if (avg >= 90) gpa = 4.0;
    else if (avg >= 80) gpa = 3.0;
    else if (avg >= 70) gpa = 2.0;
    else if (avg >= 60) gpa = 1.0;
    else gpa = 0.0;

    document.getElementById("result").innerText =
        "Estimated GPA: " + gpa.toFixed(1);
}
</script>

</body>
</html>