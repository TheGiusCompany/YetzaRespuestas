<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Purple Answers</title>

<style>
body{
    margin:0;
    font-family: Arial, Helvetica, sans-serif;
    background:#0f0f0f;
    color:#eaeaea;
}

header{
    background:#1a001f;
    padding:15px 30px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    box-shadow:0 0 10px #000;
}

.logo{
    font-size:22px;
    font-weight:bold;
    color:#c77dff;
}

button{
    background:#7b2cbf;
    border:none;
    padding:10px 15px;
    border-radius:6px;
    color:white;
    cursor:pointer;
}

button:hover{
    background:#9d4edd;
}

.container{
    width:80%;
    margin:auto;
    margin-top:30px;
}

.ask-box{
    background:#1a1a1a;
    padding:20px;
    border-radius:10px;
    margin-bottom:25px;
}

input, textarea{
    width:100%;
    background:#0f0f0f;
    border:1px solid #333;
    padding:10px;
    margin-top:10px;
    border-radius:6px;
    color:white;
}

.question{
    background:#1a1a1a;
    padding:18px;
    border-radius:10px;
    margin-bottom:15px;
    transition:0.2s;
}

.question:hover{
    border:1px solid #7b2cbf;
}

.title{
    font-size:18px;
    color:#c77dff;
}

.meta{
    font-size:13px;
    color:#aaa;
    margin-top:5px;
}

.answer-btn{
    margin-top:10px;
}
</style>
</head>

<body>

<header>
<div class="logo">Purple Answers</div>
<button>Iniciar sesión</button>
</header>

<div class="container">

<div class="ask-box">
<h2>Haz una pregunta</h2>
<input type="text" placeholder="Escribe tu pregunta">
<textarea rows="3" placeholder="Describe tu pregunta..."></textarea>
<br><br>
<button>Publicar pregunta</button>
</div>

<div class="question">
<div class="title">¿Cómo aprender programación rápido?</div>
<div class="meta">Preguntado hace 2 horas</div>
<button class="answer-btn">Responder</button>
</div>

<div class="question">
<div class="title">¿Cuál es el mejor lenguaje para empezar?</div>
<div class="meta">Preguntado ayer</div>
<button class="answer-btn">Responder</button>
</div>

<div class="question">
<div class="title">¿Cómo mejorar en matemáticas?</div>
<div class="meta">Preguntado hace 3 días</div>
<button class="answer-btn">Responder</button>
</div>

</div>

</body>
</html>
