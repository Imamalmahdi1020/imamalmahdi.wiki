<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Subscribe My YouTube Channel</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f4;
      margin: 0;
      padding: 0;
      text-align: center;
    }
    .banner {
      background-image: url('https://i.imgur.com/DoY3d4Z.jpg'); /* তুমি চাইলে নিজের ব্যানার দিতে পারো */
      background-size: cover;
      background-position: center;
      height: 200px;
    }
    h1 {
      margin-top: 20px;
      color: #333;
    }
    .btn {
      display: inline-block;
      margin: 15px;
      padding: 10px 20px;
      background: #e74c3c;
      color: white;
      text-decoration: none;
      border-radius: 5px;
      font-size: 16px;
    }
    .btn:hover {
      background: #c0392b;
    }
    .video-list {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 20px;
      margin-top: 30px;
    }
    .video-list iframe {
      width: 300px;
      height: 170px;
      border: none;
    }
    @media (max-width: 600px) {
      .video-list iframe {
        width: 100%;
      }
    }
  </style>
</head>
<body>

  <div class="banner"></div>

  <h1>Welcome to My YouTube Channel!</h1>

  <a class="btn" href="https://youtube.com/@badboys.10?si=zxBiG3y_50fnvaF1" target="_blank">Subscribe on YouTube</a>
  <a class="btn" href="https://www.facebook.com/profile.php?id=61561972394774" target="_blank">Follow on Facebook</a>

  <div class="video-list">
    <iframe src="https://www.youtube.com/embed/xitJ8k-yqlY" allowfullscreen></iframe>
    <iframe src="https://www.youtube.com/embed/Di4Y7Yd9ZFU" allowfullscreen></iframe>
    <iframe src="https://www.youtube.com/embed/lR4f5sE08HQ" allowfullscreen></iframe>
    <iframe src="https://www.youtube.com/embed/SzOS30sJwl0" allowfullscreen></iframe>
  </div>

</body>
</html>
