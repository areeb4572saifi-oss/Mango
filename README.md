 <!DOCTYPE html>  <html lang="en">  
<head>  
    <style>  
        body { margin: 0; background-color: #f7d9d9; display: flex; justify-content: center; align-items: center; height: 100vh; overflow: hidden; font-family: 'Arial', sans-serif; }  
        .card { width: 300px; height: 400px; background: white; border-radius: 15px; box-shadow: 0 10px 20px rgba(0,0,0,0.2); text-align: center; padding: 20px; position: relative; }  
        h1 { color: #ff6b6b; animation: pop 2s infinite; }  
        @keyframes pop { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.1); } }  
        .cake { font-size: 50px; }  
    </style>  
</head>  
<body>  
    <div class="card">  
        <h1>Happy Birthday!</h1>  
        <div class="cake">🎂</div>  
        <p>Scan to see your gift!</p>  
    </div>  
</body>  
</html>  
