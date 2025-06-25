Welcome to the JL-TSHIRTS wiki!
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>JL-TSHIRTS</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f0f4f8;
      margin: 0;
      padding: 0;
      color: #333;
    }

    header {
      background-color: #01579b;
      color: white;
      padding: 1em;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
    }

    .logo {
      font-size: 1.5em;
      font-weight: bold;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 1em;
      padding: 0;
      margin: 0;
    }

    nav a {
      color: white;
      text-decoration: none;
    }

    #hero {
      background: url('https://images.unsplash.com/photo-1512436991641-6745cdb1723f') no-repeat center center/cover;
      color: white;
      text-align: center;
      padding: 5em 1em;
    }

    .cta-button {
      background: #ffb300;
      color: black;
      padding: 0.7em 1.5em;
      text-decoration: none;
      border-radius: 5px;
      display: inline-block;
      margin-top: 1em;
    }

    section {
      padding: 2em;
      max-width: 1000px;
      margin: auto;
    }

    .productos {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .producto {
      background: white;
      padding: 15px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
      border: 2px solid #0288d1;
    }

    .producto img {
      width: 100%;
      height: 400px;
      object-fit: cover;
      border-radius: 10px;
    }

    .carrito-btn {
      position:fixed;
      top: 20px;
      right: 20px;
      background: #0277bd;
      color: white;
      padding: 10px;
      border-radius: 10px;
      cursor: pointer;
      z-index: 1000;
    }

    #carrito-modal {
      display: none;
      position:fixed;
      top: 70px;
      right: 20px;
      width: 320px;
      background: white;
      border: 2px solid #0288d1;
      border-radius: 10px;
      padding: 15px;
      box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);
      z-index: 999;
    }

    #carrito-lista li {
      margin-bottom: 10px;
      border-bottom: 1px solid #ccc;
      padding-bottom: 5px;
    }

    .eliminar-btn {
      background: #03a9f4;
      color: white;
      border: none;
      padding: 3px 8px;
      border-radius: 5px;
      cursor: pointer;
      float: right;
    }

    .total {
      font-weight: bold;
      margin-top: 10px;
      color: #00695c;
    }

    .metodo-pago {
      margin-top: 10px;
    }

    input, select, textarea, button {
      margin-top: 5px;
      width: 100%;
      padding: 5px;
      border-radius: 5px;
      border: 1px solid #90caf9;
    }

    h2 {
      color: #01579b;
    }

    blockquote {
      font-style: italic;
      background: #f1f1f1;
      padding: 1em;
      border-left: 5px solid #0288d1;
    }

    footer {
      background: #263238;
      color: white;
      text-align: center;
      padding: 1em;
    }

    footer a {
      color: #b3e5fc;
      text-decoration: none;
    }

    .contacto {
      font-size: 14px;
      text-align: center;
      color: #555;
    }

    .contacto a {
      color: #0288d1;
      text-decoration: none;
    }

    @media (max-width: 600px) {
      nav ul {
        flex-direction: column;
        align-items: center;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">JL-TSHIRTS</div>
    <nav>
      <ul>
        <li><a href="#hero">Inicio</a></li>
        <li><a href="#nosotros">Nosotros</a></li>
        <li><a href="#productos">Productos</a></li>
        <li><a href="#contacto">Contacto</a></li>
      </ul>
    </nav>
  </header>

  <div class="carrito-btn" onclick="toggleCarrito()">🛒 Carrito: <span id="carrito-contador">0</span></div>

  <section id="hero">
    <h1>Bienvenido a JL-TSHIRTS</h1>
    <p>Estilo único. Calidad garantizada.</p>
    <a href="#productos" class="cta-button">Ver productos</a>
  </section>

  <section id="nosotros">
    <h2>Sobre Nosotros</h2>
    <p>JL-TSHIRTS nace con la misión de ofrecer camisetas únicas con diseños creativos y materiales de alta calidad. Cada prenda está hecha pensando en el confort y estilo de nuestros clientes.</p>
  </section>

  <section id="productos">
    <h2>Catálogo de Productos</h2>
    <div class="productos" id="productos-container"></div>
  </section>

  <div id="carrito-modal">
    <h3>Carrito de Compras</h3>
    <ul id="carrito-lista"></ul>
    <div class="total">Total: $<span id="total-compra">0.00</span></div>
    <div class="metodo-pago">
      <label>Método de pago:</label>
      <select id="metodo-select" onchange="mostrarFormularioPago()">
        <option value="">Selecciona</option>
        <option value="tarjeta">Tarjeta</option>
        <option value="paypal">PayPal</option>
        <option value="efectivo">Efectivo</option>
      </select>
      <div id="formulario-tarjeta" style="display: none;">
        <label>Número de tarjeta:</label>
        <input type="text" placeholder="XXXX-XXXX-XXXX-XXXX" />
        <label>Nombre en tarjeta:</label>
        <input type="text" placeholder="Nombre completo" />
        <label>Fecha de expiración:</label>
        <input type="text" placeholder="MM/AA" />
        <label>CVC:</label>
        <input type="text" placeholder="CVC" />
      </div>
    </div>
  </div>

  <section>
    <h2>REFERENCIAS</h2>
    <blockquote>“Excelente calidad y entrega rápida. ¡Mis camisetas favoritas ahora!” – Karla M.</blockquote>
    <blockquote>“La entrega fue rapida y la tela es de buena calidad, al igual de muy comoda” – Emanuel R.</blockquote>
    <blockquote>“Excelente servicio, tiene muchos modelos disponobles y bonitos, le encantaron a mi pareja y ami!” – Selena S.</blockquote>
  </section>

  <section id="contacto">
    <h2>Contáctanos</h2>
    <div class="contacto">
      <p>📍 Dirección: Calle Morelos #148, Amealco De Bonfil, Querétaro</p>
      <p>📞 Teléfono: +52 448 183 9309</p>
      <p>📷 Instagram: <a href="https://www.instagram.com/_tshirts_jl" target="_blank">@_tshirts_jl</a></p>
    </div>
  </section>

  <footer>
    <p>&copy; 2025 JL-TSHIRTS. Todos los derechos reservados.</p>
  </footer>

  <script>
    const articulos = Array.from({ length: 12 }).map((_, i) => ({
      id: i + 1,
      codigo: `JLTSHIRT-${(i + 1).toString().padStart(4, '0')}`,
      nombre: `Camiseta #${i + 1}`,
      imagen: `IMG-20250529-WA00${i+5}.jpg`,
      precio: 280.0,
      colores: ["Negro", "Blanco", "Rojo", "Azul"],
      tallas: ["S", "M", "L", "XL"]
    }));

    const productosContainer = document.getElementById("productos-container");
    const carritoLista = document.getElementById("carrito-lista");
    const carritoContador = document.getElementById("carrito-contador");
    const totalCompra = document.getElementById("total-compra");
    const carritoModal = document.getElementById("carrito-modal");
    let carrito = [];

    articulos.forEach(art => {
      const div = document.createElement("div");
      div.className = "producto";
      div.innerHTML = `
        <img src="${art.imagen}" alt="${art.nombre}" />
        <h3>${art.nombre}</h3>
        <p><strong>Código:</strong> ${art.codigo}</p>
        <p>Precio: $${art.precio.toFixed(2)}</p>
        <label>Color:
          <select class="color-select">
            ${art.colores.map(c => `<option value="${c}">${c}</option>`).join('')}
          </select>
        </label>
        <label>Talla:
          <select class="talla-select">
            ${art.tallas.map(t => `<option value="${t}">${t}</option>`).join('')}
          </select>
        </label>
        <button onclick="agregarAlCarrito(${art.id}, this)">Añadir al carrito</button>
      `;
      productosContainer.appendChild(div);
    });

    function agregarAlCarrito(id, btn) {
      const productoDiv = btn.parentElement;
      const color = productoDiv.querySelector('.color-select').value;
      const talla = productoDiv.querySelector('.talla-select').value;
      const producto = articulos.find(p => p.id === id);
      carrito.push({ id, nombre: producto.nombre, precio: producto.precio, color, talla });
      actualizarCarrito();
    }

    function actualizarCarrito() {
      carritoLista.innerHTML = '';
      let total = 0;
      carrito.forEach((item, index) => {
        total += item.precio;
        const li = document.createElement("li");
        li.innerHTML = `${item.nombre} - $${item.precio.toFixed(2)} - ${item.color} - ${item.talla}
          <button class="eliminar-btn" onclick="eliminarDelCarrito(${index})">X</button>`;
        carritoLista.appendChild(li);
      });
      carritoContador.textContent = carrito.length;
      totalCompra.textContent = total.toFixed(2);
    }

    function eliminarDelCarrito(index) {
      carrito.splice(index, 1);
      actualizarCarrito();
    }

    function toggleCarrito() {
      carritoModal.style.display = carritoModal.style.display === 'block' ? 'none' : 'block';
    }

    function mostrarFormularioPago() {
      const metodo = document.getElementById("metodo-select").value;
      const form = document.getElementById("formulario-tarjeta");
      form.style.display = metodo === "tarjeta" ? "block" : "none";
    }
  </script>
</body>
</html>
