<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Silog Ordering System</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #222;
        }

        /* HEADER */

        header {
            min-height: 130px;
            background:#3c2a20;
            display: flex;
            align-items: center;
            justify-content: space-around;
            padding: 20px;
            gap: 15px;
        }

        header button {
            width: 210px;
            height: 55px;
            border: none;
            background-color: #eee2c0;
            color: #222;
            font-family: Georgia, serif;
            font-size: 16px;
            cursor: pointer;
        }

        header button:hover,
        header button.active {
            background-color: white;
            color: brown;
        }

        /* PAGE SECTIONS */

        .page-section {
            display: none;
        }

        .page-section.active {
            display: block;
        }

        /* HOME PAGE */

        #homePage {
            min-height: 520px;
            background-color: #17212b;
            padding: 20px;
            text-align: center;
        }

        .cover-image {
            width: 100%;
            max-height: 900px;
            object-fit: contain;
            display: block;
            margin: auto;
        }

        /* CONTACT US PAGE */

        #contactPage {
            min-height: 520px;
            padding: 40px 20px;
            background-color: #17212b;
            color: white;
        }

        .contact-box {
            max-width: 650px;
            margin: auto;
            padding: 30px;
            background-color: #13af7b;
            border-radius: 12px;
            line-height: 2;
            text-align: center; 
        }

        .contact-box h1 {
            color: #ffd700;
            margin-top: 0;
        }

        .contact-box p {
            font-size: 17px;
        }

        /* MENU CONTAINER */

        .container {
            display: flex;
            height: 520px;
        }

        main {
            width: 80%;
            background-color:sienna;
            padding: 15px;
            overflow-y: auto;
        }

        .menu-title {
            background-color: #171c27;
            color: #f5a623;
            text-align: center;
            padding: 15px;
            font-size: 38px;
            font-weight: bold;
            margin-bottom: 10px;
        }

        .menu-title span {
            display: block;
            color: white;
            font-size: 15px;
            font-style: italic;
            margin-top: 5px;
        }

        .food-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 8px;
        }

        .food-card {
            background-color: #3c2a20;
            border: 2px solid #777;
            min-height: 180px;
            cursor: pointer;
            text-align: center;
            overflow: hidden;
        }

        .food-card:hover {
            border: 3px solid #ffd700;
        }

        .food-card img {
            width: 100%;
            height: 135px;
            object-fit: cover;
            display: block;
        }

        .food-name {
            background-color:lightsalmon;
            color: black;
            font-size: 20px;
            font-weight: bold;
            padding: 8px;
        }

        .food-price {
            color: white;
            background-color: #333;
            padding: 8px;
            font-size: 18px;
        }

        /* SELECT ORDER */

        aside {
            width: 20%;
            background-color:burlywood;
            padding: 20px;
            overflow-y: auto;
        }

        aside h2 {
            text-align: center;
            margin-top: 0;
            font-size: 22px;
        }

        .aside-button {
            width: 100%;
            height: 55px;
            margin-bottom: 15px;
            background-color: #eeeeee;
            border: 1px solid #999;
            font-family: Georgia, serif;
            font-size: 15px;
            cursor: pointer;
        }

        .aside-button:hover {
            background-color: white;
        }

        .aside-button.selected {
            background-color: #ffd700;
            border: 3px solid #222;
            font-weight: bold;
        }

        /* ORDER FOOTER */

        footer {
            min-height: 190px;
            background-color:saddlebrown;
            padding: 15px 25px;
            color:white;
        }

        .order-area {
            display: flex;
            gap: 20px;
            height: 100%;
        }

        .order-list {
            flex: 1;
            background-color:khaki;
            color: black;
            padding: 12px;
            border-radius: 5px;
            min-height: 150px;
        }

        .order-list h3 {
            margin-top: 0;
            text-align: center;
        }

        #orders {
            max-height: 100px;
            overflow-y: auto;
        }

        .order-item {
            display: flex;
            justify-content: space-between;
            padding: 5px 8px;
            border-bottom: 1px solid #ccc;
        }

        .total {
            text-align: right;
            font-size: 22px;
            font-weight: bold;
            margin-top: 8px;
        }

        .order-buttons {
            width: 230px;
            display: flex;
            flex-direction: column;
            gap: 10px;
            justify-content: center;
        }

        .order-buttons button {
            height: 42px;
            border: none;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
        }

        #addOrder {
            background-color: #27ae60;
            color: white;
        }

        #removeOrder {
            background-color: #f39c12;
            color: white;
        }

        #doneOrder {
            background-color: #3498db;
            color: white;
        }

        .order-buttons button:hover {
            opacity: 0.85;
        }

        /* NOTIFICATION */

        #message {
            position: fixed;
            top: 20px;
            right: 20px;
            background-color: #222;
            color: white;
            padding: 15px 20px;
            border-radius: 5px;
            display: none;
            z-index: 1000;
        }

        /* RESPONSIVE DESIGN */

        @media (max-width: 800px) {
            header {
                flex-wrap: wrap;
            }

            header button {
                width: 30%;
                min-width: 100px;
            }

            .container {
                height: auto;
                flex-direction: column;
            }

            main,
            aside {
                width: 100%;
            }

            .food-container {
                grid-template-columns: repeat(2, 1fr);
            }

            aside {
                display: grid;
                grid-template-columns: repeat(2, 1fr);
                gap: 8px;
            }

            aside h2 {
                grid-column: 1 / -1;
            }

            .aside-button {
                margin-bottom: 5px;
            }

            .order-area {
                flex-direction: column;
            }

            .order-buttons {
                width: 100%;
            }
        }

        @media (max-width: 450px) {
            .food-container {
                grid-template-columns: 1fr;
            }

            .menu-title {
                font-size: 30px;
            }

            .contact-box {
                padding: 20px 12px;
            }
        }
    </style>
</head>

<body>

    <!-- HEADER / NAVIGATION -->

    <header>
        <button onclick="showPage('menuPage')">MENU</button>
        <button class="active" onclick="showPage('homePage')">HOME</button>
        <button onclick="showPage('contactPage')">CONTACT US</button>
    </header>

    <!-- HOME PAGE -->

    <section id="homePage" class="page-section active">
        <img src="HOME.jpg"
             alt="Silog Ordering System Cover"
             class="cover-image">
    </section>

    <!-- CONTACT US PAGE -->

    <section id="contactPage" class="page-section">
        <div class="contact-box">

            <h1>CONTACT US</h1>

            <p> Welcome to Our  Calasan Silog Ordering System!</p>

            <p><strong>Business Name:</strong><br>
                Silog Ordering System</p>

            <p><strong>Address:</strong><br>
                Talisay City College</p>

            <p><strong>Contact Number:</strong><br>
                    09998197627</p>

            <p><strong>Email:</strong><br>
                johnmarkcasas44@gmail.com</p>

            <p>Thank you for visiting our website!</p>

        </div>
    </section>

    <!-- MENU PAGE -->

    <div id="menuPage" class="page-section">

        <div class="container">

            <main>

                <div class="menu-title">
                    SILOGS
                    <span>Classic Filipino Breakfast, Always a Good Idea!</span>
                </div>

                <div class="food-container">

                    <div class="food-card"
                         onclick="selectFood('Sisilog', 99)">
                        <img src="sisilog.jpg" alt="Sisilog">
                        <div class="food-name">SISILOG</div>
                        <div class="food-price">₱99</div>
                    </div>

                    <div class="food-card"
                         onclick="selectFood('Tocilog', 99)">
                        <img src="tocilog.jpg" alt="Tocilog">
                        <div class="food-name">TOCILOG</div>
                        <div class="food-price">₱99</div>
                    </div>

                    <div class="food-card"
                         onclick="selectFood('Porksilog', 99)">
                        <img src="porksilog.jpg" alt="Porksilog">
                        <div class="food-name">PORKSILOG</div>
                        <div class="food-price">₱99</div>
                    </div>

                    <div class="food-card"
                         onclick="selectFood('Tapsilog', 99)">
                        <img src="tapsilog.jpg" alt="Tapsilog">
                        <div class="food-name">TAPSILOG</div>
                        <div class="food-price">₱99</div>
                    </div>

                    <div class="food-card"
                         onclick="selectFood('Patsilog', 99)">
                        <img src="patsilog.jpg" alt="Patsilog">
                        <div class="food-name">PATSILOG</div>
                        <div class="food-price">₱99</div>
                    </div>

                    <div class="food-card"
                         onclick="selectFood('Tunasilog', 99)">
                        <img src="tunasilog.jpg" alt="Tunasilog">
                        <div class="food-name">TUNASILOG</div>
                        <div class="food-price">₱99</div>
                    </div>

                    <div class="food-card"
                         onclick="selectFood('Cornsilog', 99)">
                        <img src="cornsilog.jpg" alt="Cornsilog">
                        <div class="food-name">CORNSILOG</div>
                        <div class="food-price">₱99</div>
                    </div>

                </div>

            </main>

            <!-- SELECT ORDER -->

            <aside>

                <h2>SELECT ORDER</h2>

                <button class="aside-button"
                        onclick="selectFood('Sisilog', 99, this)">
                    Sisilog
                </button>

                <button class="aside-button"
                        onclick="selectFood('Tocilog', 99, this)">
                    Tocilog
                </button>

                <button class="aside-button"
                        onclick="selectFood('Porksilog', 99, this)">
                    Porksilog
                </button>

                <button class="aside-button"
                        onclick="selectFood('Tapsilog', 99, this)">
                    Tapsilog
                </button>

                <button class="aside-button"
                        onclick="selectFood('Patsilog', 99, this)">
                    Patsilog
                </button>

                <button class="aside-button"
                        onclick="selectFood('Tunasilog', 99, this)">
                    Tunasilog
                </button>

                <button class="aside-button"
                        onclick="selectFood('Cornsilog', 99, this)">
                    Cornsilog
                </button>

            </aside>

        </div>

        <!-- ORDER SUMMARY -->

        <footer>

            <div class="order-area">

                <div class="order-list">

                    <h3>YOUR ORDER</h3>

                    <div id="orders">
                        <p style="text-align:center;">
                            No order yet.
                        </p>
                    </div>

                    <div class="total">
                        Total: ₱<span id="total">0</span>
                    </div>

                </div>

                <div class="order-buttons">

                    <button id="addOrder" onclick="addOrder()">
                        ADD ORDER
                    </button>

                    <button id="removeOrder" onclick="removeOrder()">
                        REMOVE ORDER
                    </button>

                    <button id="doneOrder" onclick="doneOrder()">
                        DONE ORDER
                    </button>

                </div>

            </div>

        </footer>

    </div>

    <!-- MESSAGE -->

    <div id="message" role="status" aria-live="polite"></div>

    <script>
        let selectedFood = null;
        let selectedPrice = 0;
        let orders = [];

        /* NAVIGATION */

        function showPage(pageId) {
            document.querySelectorAll(".page-section").forEach(function(page) {
                page.classList.remove("active");
            });

            document.getElementById(pageId).classList.add("active");

            document.querySelectorAll("header button").forEach(function(button) {
                button.classList.remove("active");
            });

            document.querySelectorAll("header button").forEach(function(button) {
                if (
                    (pageId === "menuPage" && button.textContent.trim() === "MENU") ||
                    (pageId === "homePage" && button.textContent.trim() === "HOME") ||
                    (pageId === "contactPage" && button.textContent.trim() === "CONTACT US")
                ) {
                    button.classList.add("active");
                }
            });

            window.scrollTo({
                top: 0,
                behavior: "smooth"
            });
        }

        /* SELECT FOOD */

        function selectFood(name, price, button) {
            selectedFood = name;
            selectedPrice = price;

            let buttons = document.querySelectorAll(".aside-button");

            buttons.forEach(function(btn) {
                btn.classList.remove("selected");
            });

            if (button) {
                button.classList.add("selected");
            } else {
                buttons.forEach(function(btn) {
                    if (btn.textContent.trim() === name) {
                        btn.classList.add("selected");
                    }
                });
            }

            showMessage(name + " selected.");
        }

        /* ADD ORDER */

        function addOrder() {
            if (selectedFood === null) {
                showMessage("Please select an order first.");
                return;
            }

            orders.push({
                name: selectedFood,
                price: selectedPrice
            });

            updateOrders();
            showMessage(selectedFood + " added to your order.");
        }

        /* REMOVE ORDER */

        function removeOrder() {
            if (selectedFood === null) {
                showMessage("Please select the order you want to remove.");
                return;
            }

            let index = -1;

            for (let i = orders.length - 1; i >= 0; i--) {
                if (orders[i].name === selectedFood) {
                    index = i;
                    break;
                }
            }

            if (index !== -1) {
                orders.splice(index, 1);
                updateOrders();
                showMessage(selectedFood + " removed.");
            } else {
                showMessage(selectedFood + " is not in your order.");
            }
        }

        /* UPDATE ORDER LIST */

        function updateOrders() {
            let orderDiv = document.getElementById("orders");
            let total = 0;

            orderDiv.innerHTML = "";

            if (orders.length === 0) {
                orderDiv.innerHTML =
                    '<p style="text-align:center;">No order yet.</p>';
            } else {
                orders.forEach(function(order, index) {
                    total += order.price;

                    let item = document.createElement("div");
                    item.className = "order-item";

                    let nameSpan = document.createElement("span");
                    nameSpan.textContent = (index + 1) + ". " + order.name;

                    let priceSpan = document.createElement("span");
                    priceSpan.textContent = "₱" + order.price;

                    item.appendChild(nameSpan);
                    item.appendChild(priceSpan);
                    orderDiv.appendChild(item);
                });
            }

            document.getElementById("total").innerText = total;
        }

        /* DONE ORDER */

        function doneOrder() {
            if (orders.length === 0) {
                showMessage("There is no order yet.");
                return;
            }

            let total = 0;
            let orderText = "";

            orders.forEach(function(order) {
                total += order.price;

                orderText += order.name + " - ₱" + order.price + "\n";
            });

            alert(
                "ORDER COMPLETED!\n\n" +
                orderText +
                "\nTOTAL: ₱" + total
            );

            orders = [];
            selectedFood = null;
            selectedPrice = 0;

            document.querySelectorAll(".aside-button").forEach(function(btn) {
                btn.classList.remove("selected");
            });

            updateOrders();
        }

        /* MESSAGE */

        function showMessage(text) {
            let message = document.getElementById("message");

            message.innerText = text;
            message.style.display = "block";

            setTimeout(function() {
                message.style.display = "none";
            }, 1500);
        }
    </script>

</body>
</html>
