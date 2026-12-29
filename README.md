<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Selamat Menyambut Ramadhan</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
    }

    body {
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: #080d2c;
      font-family: Georgia, "Times New Roman", serif;
    }

    .poster {
      position: relative;
      width: min(90vw, 1080px);
      aspect-ratio: 4 / 5;
      overflow: hidden;
      background: #1b2354;
      border: 12px solid #d6b15c;
    }

    .poster img {
      width: 100%;
      height: 100%;
      display: block;
      object-fit: cover;
    }

    .overlay {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      align-items: center;
      padding: 9%;
      text-align: center;
      color: white;
      background: linear-gradient(
        to bottom,
        rgba(8, 13, 44, 0.05),
        rgba(8, 13, 44, 0.85)
      );
    }

    h1 {
      font-size: clamp(38px, 7vw, 82px);
      margin-bottom: 12px;
      color: #f7d77a;
    }

    p {
      max-width: 700px;
      font-size: clamp(16px, 2.5vw, 30px);
      line-height: 1.5;
    }
  </style>
</head>
<body>
  <div class="poster">
    <img src="gambar.jpg" alt="Suasana Ramadhan">

    <div class="overlay">
      <h1>Ramadhan Kareem</h1>
      <p>Bulannya berkah, ketenangan, dan kebersamaan.</p>
    </div>
  </div>
</body>
</html>
