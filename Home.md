Welcome to the prac10 wiki!
<!DOCTYPE html>
<html lang="en">
<head>
 <meta charset="UTF-8">
 <meta name="viewport" content="width=device-width, initial-scale=1.0">
 <title>Online Vehicle Shop</title>
 <style>
 body {
 font-family: Arial, sans-serif;
 margin: 0;
 padding: 0;
 background-color: #f4f4f4;
 }
 header {
 background: #333;
 color: #fff;
 padding: 10px 0;
 text-align: center;
 }
 nav ul {
 list-style: none;
 padding: 0;
 }
 nav ul li {
 display: inline;
 margin: 0 15px;
 }
 nav ul li a {
 color: #fff;
 text-decoration: none;
 }
 main {
 padding: 20px;
 }
 section {
 margin: 20px 0;
 }
 .vehicle {
 background: #fff;
 border: 1px solid #ddd;
 border-radius: 5px;
 padding: 15px;
 margin: 10px 0;
 text-align: center;
 }
 .vehicle img {
 max-width: 100%;
 height: auto;
 border-radius: 5px;
 }
 button {
 background: #28a745;
 color: #fff;
 border: none;
 padding: 10px 15px;
 cursor: pointer;
 border-radius: 5px;
 }
 button:hover {
 background: #218838;
 }
 footer {
 text-align: center;
 padding: 20px;
 background: #333;
 color: #fff;
 }
 </style>
</head>
<body>
 <header>
 <h1>Online Vehicle Shop</h1>
 <nav>
 <ul>
 <li><a href="#cars">Cars</a></li>
 <li><a href="#bikes">Bikes</a></li>
 <li><a href="#trucks">Trucks</a></li>
 </ul>
 </nav>
 </header>
 <main>
 <section id="cars">
 <h2>Cars</h2>
 <div class="vehicle" data-price="20000">
 <img src="c1.jpg" alt="Car Model A">
 <h3>Car Model A</h3>
 <p>Price: Rs20,000</p>
 <button class="buy-btn">Buy Now</button>
 </div>
 <div class="vehicle" data-price="25000">
 <img src="c2.jpg" alt="Car Model B">
 <h3>Car Model B</h3>
 <p>Price: Rs25,000</p>
 <button class="buy-btn">Buy Now</button>
 </div>
 </section>
 <section id="bikes">
 <h2>Bikes</h2>
 <div class="vehicle" data-price="15000">
 <img src="b1.jpg" alt="Bike Model A">
 <h3>Bike Model A</h3>
 <p>Price: Rs15,000</p>
 <button class="buy-btn">Buy Now</button>
 </div>
 <div class="vehicle" data-price="18000">
 <img src="b2.jpg" alt="Bike Model B">
 <h3>Bike Model B</h3>
 <p>Price: Rs18,000</p>
 <button class="buy-btn">Buy Now</button>
 </div>
 </section>
 <section id="trucks">
 <h2>Trucks</h2>
 <div class="vehicle" data-price="30000">
 <img src="t1.jpg" alt="Truck Model A">
 <h3>Truck Model A</h3>
 <p>Price: Rs30,000</p>
 <button class="buy-btn">Buy Now</button>
 </div>
 <div class="vehicle" data-price="35000">
 <img src="t2.jpg" alt="Truck Model B">
 <h3>Truck Model B</h3>
 <p>Price: Rs35,000</p>
 <button class="buy-btn">Buy Now</button>
 </div>
 </section>
 </main>
 <footer>
 <p>&copy; 2024 Online Vehicle Shop</p>
 </footer>
 <script>
 document.addEventListener('DOMContentLoaded', () => {
 const buyButtons = document.querySelectorAll('.buy-btn');
 buyButtons.forEach(button => {
 button.addEventListener('click', () => {
 const vehicle = button.parentElement;
 const model = vehicle.querySelector('h3').innerText;
 const price = vehicle.dataset.price;
 alert(`You have purchased ${model} for $${price}.`);
 });
 });
 });
 </script>
</body>
</html>