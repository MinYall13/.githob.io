# .githob.io
Let ppl rate your fit!
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Y2K Fit Rating 💿✨</title>
  <style>
    body {
      font-family: 'Arial', sans-serif;
      background-color: #fff0f5;
      padding: 2em;
    }
    h1 {
      color: #ff69b4;
      text-align: center;
    }
    .form-section, .gallery {
      margin: 2em 0;
    }
    .card {
      background: white;
      padding: 1em;
      border: 2px dashed #ffb6c1;
      margin-bottom: 1em;
    }
    .preview-img {
      max-width: 100%;
      height: auto;
    }
    .rating span {
      cursor: pointer;
      font-size: 1.2em;
      margin-right: 10px;
    }
  </style>
</head>
<body>

  <h1>Rate My Y2K Fit 💿✨</h1>

  <div class="form-section">
    <input type="text" id="userName" placeholder="Your name"><br><br>
    <textarea id="fitDesc" placeholder="Describe your fit..."></textarea><br><br>
    <input type="file" id="fitImage"><br><br>
    <button onclick="uploadFit()">Post Your Fit</button>
  </div>

  <div class="gallery" id="gallery">
    <!-- Outfits will appear here -->
  </div>

  <script>
    function uploadFit() {
      const name = document.getElementById('userName').value;
      const desc = document.getElementById('fitDesc').value;
      const image = document.getElementById('fitImage').files[0];

      if (!name || !desc || !image) {
        alert("Please fill out everything!");
        return;
      }

      const reader = new FileReader();
      reader.onload = function(e) {
        const card = document.createElement('div');
        card.className = 'card';
        card.innerHTML = `
          <h3>${name}</h3>
          <img class="preview-img" src="${e.target.result}">
          <p>${desc}</p>
          <div class="rating">
            Rate this fit:
            <span onclick="this.innerText='🔥'">⭐</span>
            <span onclick="this.innerText='💖'">❤️</span>
            <span onclick="this.innerText='🌈'">💫</span>
          </div>
        `;
        document.getElementById('gallery').prepend(card);
      };
      reader.readAsDataURL(image);
    }
  </script>

</body>
</html>

