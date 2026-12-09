## HTML
```
<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tarja de membre de la yakuza</title>
    <link rel="stylesheet" href="CSS PERSONAJE LM_Iker Burgos.css.css">
</head>
<body>

    <div class="card">
        <img src="https://www.gamerguides.com/assets/media/15/33657/mg_resort_inn_majima_result-53e8d4ae.png" alt="Foto Goro Majima" class="profile-img">
        
        <h1 class="name">Goro Majima</h1>
        <p class="role">CEO de Majima Construction</p>
        
        <div class="bio">
            <p>Antic membre del clan Tojo. Conegut com "El gos boig de Shimano". Va prendre part en la dissolució del clan Tojo.</p>
        </div>

        <div class="stats">
            <div class="stat-item"><strong>Alias:</strong> Mad Dog of Shimano</div>
            <div class="stat-item"><strong>Alias:</strong> Hannya-Man</div>
            <div class="stat-item"><strong>Alias:</strong> Goromi</div>
        </div>

        <a href="#" class="btn-contact">Segur que vols contactar?</a>
    </div>

</body>
</html>
```

## CSS
```
body {
margin: 0;
padding: 30px;
background-color: #111820;
font-family: Arial, Helvetica, sans-serif;
display: flex;
justify-content: center;
align-items: center;
min-height: 100vh;
box-sizing: border-box;
}

.card {
width: 380px;
max-width: 100%;
background: linear-gradient(180deg, #1c2834, #354655);
border: 2px solid #536474;
border-radius: 35px;
padding: 40px 30px;
text-align: center;
color: white;
box-shadow: 0 0 15px rgba(0, 0, 0, 0.5);
box-sizing: border-box;
}

.card img {
width: 140px;
height: 140px;
object-fit: cover;
border-radius: 50%;
border: 5px solid #2196f3;
margin-bottom: 30px;
}

.name {
color: #42b6ff;
font-size: 32px;
font-weight: bold;
margin: 20px 0;
}

.role {
color: #c7cbd0;
font-size: 20px;
font-style: italic;
margin-bottom: 40px;
}
.bio {
font-size: 16px;
line-height: 1.6;
margin-bottom: 35px;
}
.stats {
display: flex;
justify-content: space-between;
align-items: flex-start;
gap: 10px;
border-top: 1px solid #71808e;
padding-top: 25px;
margin-bottom: 35px;
}
.stat-item {
flex: 1;
font-size: 15px;
line-height: 1.5;
text-align: center;
}
.stat-item strong {
color: white;
}

.btn-contact {
display: inline-block;
background-color: #39d353;
color: white;
text-decoration: none;
font-size: 18px;
font-weight: bold;
padding: 16px 25px;
border-radius: 50px;
transition: 0.3s;
}
.btn-contact:hover {
background-color: #2bbd46;
transform: scale(1.05);
}

@media (max-width: 480px) {
body {
padding: 15px;
}
.card {
padding: 30px 20px;
}
.name {
font-size: 28px;
}
.stats {
gap: 5px;
}
.stat-item {
font-size: 13px;
}
.btn-contact {
font-size: 15px;
padding: 14px 20px;
}
}
```
