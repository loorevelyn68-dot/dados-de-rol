<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Dados - Versión 1</title>
</head>

<body>

<h1>🎲 Dados (v1: un dado de 6 caras)</h1>

<div id="resultado">?</div>

<button onclick="lanzar()">Lanzar dado</button>

<script>
function lanzar(){
const numero=Math.floor(Math.random()*6)+1;
document.getElementById("resultado").textContent=numero;
}
</script>

</body>
</html>
