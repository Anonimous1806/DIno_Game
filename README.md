<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Jogo do dino</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="game">
    <div class="dino"></div>
    <div class="cacto"></div>
    <audio controls>
      <source src="music.mp3" type="audio/mp3">
    </audio>
    <span class="score"></span>
    <script>
      var velocidade = 10;

      function aumentarvelocidade() {
        velocidade += 1
      }

      setInterval(aumentarvelocidade,1000);
    </script>
  </div>

  <script src="script.js"></script>
</body>
</html>
