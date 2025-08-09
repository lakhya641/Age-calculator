
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Beautiful Age Calculator</title>
<style>
    body {
        font-family: Arial, sans-serif;
        background: linear-gradient(to bottom, #dff9fb, #c7ecee);
        margin: 0;
        padding: 0;
        overflow-x: hidden;
    }

    /* Tree on left */
    .tree {
        position: fixed;
        left: 20px;
        bottom: 0;
        width: 150px;
        height: auto;
        z-index: 1;
    }

    /* Petal styles */
    .petal {
        position: fixed;
        top: -20px;
        background: pink;
        border-radius: 50%;
        width: 15px;
        height: 15px;
        opacity: 0.8;
        animation: fall linear infinite;
        z-index: 0;
    }

    @keyframes fall {
        0% {
            transform: translateY(0) rotate(0deg);
            opacity: 1;
        }
        100% {
            transform: translateY(100vh) rotate(360deg);
            opacity: 0.3;
        }
    }

    /* Age calculator box */
    .container {
        background: rgba(255, 255, 255, 0.9);
        padding: 20px;
        border-radius: 15px;
        width: 320px;
        text-align: center;
        margin: 80px auto;
        box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        position: relative;
        z-index: 2;
    }

    input, button {
        margin-top: 10px;
        padding: 10px;
        width: 90%;
        border-radius: 5px;
        border: 1px solid #ccc;
        font-size: 16px;
    }

    button {
        background-color: #ff7675;
        color: white;
        border: none;
        cursor: pointer;
    }

    button:hover {
        background-color: #e84393;
    }
</style>
</head>
<body>

<!-- Tree image -->
<img src="https://i.ibb.co/8m9zPjV/tree.png" alt="Tree" class="tree">

<!-- Age calculator box -->
<div class="container">
    <h2>🌸 Age Calculator 🌸</h2>
    <p>Enter your date of birth:</p>
    <input type="date" id="dob">
    <button onclick="calculateAge()">Calculate Age</button>
    <h3 id="result"></h3>
</div>

<script>
    // Falling petals effect
    function createPetal() {
        const petal = document.createElement('div');
        petal.classList.add('petal');
        document.body.appendChild(petal);

        // Random position & animation
        petal.style.left = Math.random() * window.innerWidth + 'px';
        petal.style.animationDuration = (Math.random() * 3 + 2) + 's';
        petal.style.background = ['pink', '#ffb6c1', '#ffc0cb'][Math.floor(Math.random()*3)];

        setTimeout(() => {
            petal.remove();
        }, 5000);
    }

    setInterval(createPetal, 300);

    // Age calculation
    function calculateAge() {
        let dob = document.getElementById('dob').value;
        if (!dob) {
            document.getElementById('result').innerText = "Please select a date.";
            return;
        }
        let birthDate = new Date(dob);
        let today = new Date();
        let age = today.getFullYear() - birthDate.getFullYear();
        let monthDiff = today.getMonth() - birthDate.getMonth();

        if (monthDiff < 0 || (monthDiff === 0 && today.getDate() < birthDate.getDate())) {
            age--;
        }

        document.getElementById('result').innerText = `You are ${age} years old.`;
    }
</script>

</body>
</html>
