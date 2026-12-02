# dados-de-rol
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Dados - Versión 1</title>

<style>
:root{
--fondo:#f7f3ee;
--tarjeta:#fffdfa;
--texto:#4a4540;
--acento:#b08d74;
--linea:#e8e0d6;
}

body{
font-family:Georgia,"Times New Roman",serif;
background:var(--fondo);
color:var(--texto);
max-width:420px;
margin:40px auto;
padding:0 20px;
text-align:center;
}

#resultado{
width:130px;
height:130px;
margin:28px auto;
display:flex;
align-items:center;
justify-content:center;
font-size:3.4rem;
color:var(--acento);
background:var(--tarjeta);
border:1px solid var(--linea);
border-radius:24px;
}

button{
padding:10px 18px;
cursor:pointer;
}

a{
color:var(--acento);
text-decoration:none;
}
</style>
</head>

<body>

<h1>🎲 Dados (v1: un dado de 6 caras)</h1>

<div id="resultado">?</div>

<button onclick="lanzar()">Lanzar dado</button>

<nav>
<a href="pagina2.html">Ir a versión 2 →</a>
</nav>

<script>
function lanzar(){
const numero=Math.floor(Math.random()*6)+1;
document.getElementById("resultado").textContent=numero;
}
</script>

</body>
</html>
