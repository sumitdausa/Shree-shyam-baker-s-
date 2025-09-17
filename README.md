# Shree-shyam-baker-s-
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Shree Shyam Baker's</title>
  <style>
    body { font-family: Arial, sans-serif; margin:0; padding:0; background:#fff5e6; }
    header { background:#ff704d; color:white; padding:20px; text-align:center; }
    header img { width:80px; border-radius:50%; vertical-align:middle; }
    nav { display:flex; justify-content:center; gap:20px; margin-top:10px; flex-wrap:wrap; }
    nav a { color:white; text-decoration:none; font-weight:bold; }
    section { padding:20px; }
    h2 { color:#ff704d; text-align:center; margin-bottom:20px; }
    .items { display:flex; flex-wrap:wrap; gap:20px; justify-content:center; }
    .item { background:white; padding:15px; border-radius:10px; width:200px; box-shadow:0 0 10px rgba(0,0,0,0.1); text-align:center; }
    .item h3 { margin-top:0; color:#ff704d; }
    form { max-width:500px; margin:auto; background:white; padding:20px; border-radius:10px; box-shadow:0 0 10px rgba(0,0,0,0.1); }
    input, textarea, button { width:100%; padding:10px; margin:5px 0; border-radius:5px; border:1px solid #ccc; }
    button { background:#ff704d; color:white; border:none; cursor:pointer; font-size:16px; }
    button:hover { background:#e65c3c; }
    footer { background:#ff704d; color:white; text-align:center; padding:10px; margin-top:20px; }
    ul { padding-left:20px; }
  </style>
</head>
<body>

<header>
  <img src="logo.jpg" alt="Shree Shyam Logo">
  <h1>Shree Shyam Baker's</h1>
  <nav>
    <a href="#menu">Menu</a>
    <a href="#order">Order Now</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section id="menu">
  <h2>Our Items</h2>
  <div class="items">
    <div class="item">
      <h3>Cake</h3>
      <p>Chocolate, Vanilla, Strawberry</p>
    </div>
    <div class="item">
      <h3>Biscuits</h3>
      <p>Butter, Chocolate Chips, Namkeen</p>
    </div>
    <div class="item">
      <h3>Birthday Party Items</h3>
      <p>Candles, Party Popper, Decorations</p>
    </div>
    <div class="item">
      <h3>Candies</h3>
      <p>Assorted</p>
    </div>
  </div>
</section>

<section id="order">
  <h2>Place Your Order</h2>
  <form id="orderForm">
    <input type="text" id="name" placeholder="आपका नाम" required>
    <input type="tel" id="phone" placeholder="फोन नंबर" required>
    <textarea id="items" placeholder="क्या ऑर्डर करना है?" required></textarea>
    <button type="submit">ऑर्डर करें (Pickup & COD)</button>
  </form>
</section>

<section id="contact">
  <h2>Contact Us</h2>
  <p>Phone/WhatsApp: 9772437277</p>
  <h3>Special Offers:</h3>
  <ul>
    <li>🎂 Birthday Cake पर 10% off</li>
    <li>🍪 5 Biscuits मुफ्त on 500₹ order</li>
    <li>🎉 Party items combo offer available</li>
  </ul>
</section>

<footer>
  &copy; 2025 Shree Shyam Baker's | Designed with ❤️
</footer>

<script>
  const whatsappNumber = "919772437277"; // 91 + phone number
  document.getElementById('orderForm').addEventListener('submit', function(e){
    e.preventDefault();
    const name = document.getElementById('name').value;
    const phone = document.getElementById('phone').value;
    const items = document.getElementById('items').value;

    const message = `नमस्ते Shree Shyam Baker's! मेरा नाम ${name} है. मेरा फोन नंबर ${phone} है. मेरा ऑर्डर: ${items}`;
    const url = `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(message)}`;

    window.open(url, '_blank'); // WhatsApp open in new tab/app
    this.reset();
  });
</script>

</body>
</html>
