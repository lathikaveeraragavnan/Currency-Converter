Intern ID:CITS3168
[currency.html](https://github.com/user-attachments/files/29348542/currency.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Currency Converter</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    background:linear-gradient(135deg,#667eea,#764ba2);
}

.container{
    background:#fff;
    padding:30px;
    border-radius:15px;
    width:350px;
    box-shadow:0 5px 15px rgba(0,0,0,0.2);
}

h2{
    text-align:center;
    margin-bottom:20px;
}

input,select{
    width:100%;
    padding:10px;
    margin:10px 0;
    border:1px solid #ccc;
    border-radius:5px;
}

button{
    width:100%;
    padding:10px;
    background:#667eea;
    color:#fff;
    border:none;
    border-radius:5px;
    cursor:pointer;
    font-size:16px;
}

button:hover{
    background:#5563d6;
}

.result{
    margin-top:20px;
    text-align:center;
    font-size:20px;
    font-weight:bold;
}
</style>
</head>
<body>

<div class="container">
    <h2>Currency Converter</h2>

    <input type="number" id="amount" placeholder="Enter Amount">

    <select id="from">
        <option value="USD">USD</option>
        <option value="INR">INR</option>
        <option value="EUR">EUR</option>
        <option value="GBP">GBP</option>
        <option value="JPY">JPY</option>
    </select>

    <select id="to">
        <option value="INR">INR</option>
        <option value="USD">USD</option>
        <option value="EUR">EUR</option>
        <option value="GBP">GBP</option>
        <option value="JPY">JPY</option>
    </select>

    <button onclick="convertCurrency()">Convert</button>

    <div class="result" id="result"></div>
</div>

<script>
async function convertCurrency() {

    let amount = document.getElementById("amount").value;
    let from = document.getElementById("from").value;
    let to = document.getElementById("to").value;

    if(amount === ""){
        alert("Please enter an amount");
        return;
    }

    const url = `https://api.exchangerate-api.com/v4/latest/${from}`;

    try{
        const response = await fetch(url);
        const data = await response.json();

        const rate = data.rates[to];
        const converted = (amount * rate).toFixed(2);

        document.getElementById("result").innerHTML =
            `${amount} ${from} = ${converted} ${to}`;
    }
    catch(error){
        document.getElementById("result").innerHTML =
            "Error fetching exchange rates";
    }
}
</script>

</body>
</html>
  ![Uploading Screenshot 2026-06-25 213923.png…]()
![Uploading Screenshot 2026-06-25 213824.png…]()
