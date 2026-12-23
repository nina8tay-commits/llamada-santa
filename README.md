# llamada-santa
llamada con santa 
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Habla con Santa 🎅</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            min-height: 100vh;
            font-family: Georgia, serif;
            background: linear-gradient(180deg, #071d18, #123b2d, #071d18);
            color: white;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
        }

        .pantalla {
            width: 90%;
            max-width: 420px;
            padding: 30px 20px;
            border: 2px solid #d5ad58;
            border-radius: 25px;
            background: rgba(0, 0, 0, 0.35);
            box-shadow: 0 0 30px #d5ad5855;
        }

        h1 {
            color: #f5d78e;
            font-size: 34px;
        }

        .santa {
            font-size: 100px;
            margin: 20px 0;
        }

        p {
            font-size: 18px;
            line-height: 1.5;
        }

        button {
            background: #a51f2b;
            color: white;
            border: 2px solid #e7c36e;
            border-radius: 30px;
            padding: 15px 28px;
            font-size: 18px;
            cursor: pointer;
        }

        button:hover {
            background: #c52d3b;
        }

        #estado {
            color: #f5d78e;
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <main class="pantalla">
        <h1>🎄 La casa de Santa 🎄</h1>

        <div class="santa">🎅</div>

        <h2>¡Ho, ho, ho!</h2>

        <p>
            ¡Hola, pequeño! Santa tiene una sorpresa
            especial para ti.
        </p>

        <button onclick="iniciarLlamada()">
            📞 Hablar con Santa
        </button>

        <p id="estado">
            Santa está esperando tu llamada...
        </p>
    </main>

    <script>
        function iniciarLlamada() {
            document.getElementById("estado").textContent =
                "🎅 ¡Santa está preparando su llamada!";
        }
    </script>

</body>
</html>