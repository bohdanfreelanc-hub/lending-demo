[index.html](https://github.com/user-attachments/files/30952283/index.html)
```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Daily Grind Coffee</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f5eee3;
            color: #3b2a20;
        }

        header {
            background: #4b3024;
            color: #fffaf3;
            text-align: center;
            padding: 35px 20px;
        }

        header h1 {
            margin: 0;
            font-size: 34px;
        }

        header p {
            margin: 10px 0 0;
            color: #ddc8b2;
        }

        .menu {
            max-width: 950px;
            margin: 40px auto;
            padding: 0 20px;
        }

        .menu h2 {
            text-align: center;
            margin-bottom: 30px;
        }

        .coffee-list {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
        }

        .coffee {
            background: #fffaf4;
            width: 260px;
            padding: 25px;
            border-radius: 14px;
            text-align: center;
            box-shadow: 0 4px 12px rgba(60, 40, 20, 0.10);
        }

        .coffee h3 {
            margin-top: 0;
            font-size: 21px;
        }

        .coffee p {
            color: #766052;
            line-height: 1.5;
        }

        .price {
            font-size: 20px;
            font-weight: bold;
            margin: 18px 0;
        }

        button {
            background: #a66b42;
            color: white;
            border: none;
            padding: 11px 22px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 15px;
        }

        button:hover {
            background: #8e5835;
        }

        .order {
            background: #e4c9a8;
            max-width: 520px;
            margin: 45px auto 20px;
            padding: 25px;
            border-radius: 14px;
            text-align: center;
        }

        #orderText {
            font-size: 18px;
            margin-bottom: 20px;
        }

        footer {
            margin-top: 50px;
            text-align: center;
            padding: 25px;
            background: #4b3024;
            color: #ddc8b2;
        }
    </style>
</head>

<body>

    <header>
        <h1>☕ Daily Grind</h1>
        <p>Your neighborhood coffee spot</p>
    </header>

    <main class="menu">

        <h2>Our Coffee</h2>

        <div class="coffee-list">

            <div class="coffee">
                <h3>Americano</h3>
                <p>Rich espresso topped with hot water.</p>
                <div class="price">$3.00</div>

                <button onclick="order('Americano')">
                    Add to Order
                </button>
            </div>

            <div class="coffee">
                <h3>Latte</h3>
                <p>Smooth espresso with steamed milk and a light layer of foam.</p>
                <div class="price">$4.50</div>

                <button onclick="order('Latte')">
                    Add to Order
                </button>
            </div>

            <div class="coffee">
                <h3>Cappuccino</h3>
                <p>Bold espresso, steamed milk, and plenty of creamy foam.</p>
                <div class="price">$4.25</div>

                <button onclick="order('Cappuccino')">
                    Add to Order
                </button>
            </div>

            <div class="coffee">
                <h3>Cold Brew</h3>
                <p>Slow-steeped, smooth, refreshing, and served over ice.</p>
                <div class="price">$4.75</div>

                <button onclick="order('Cold Brew')">
                    Add to Order
                </button>
            </div>

            <div class="coffee">
                <h3>Mocha</h3>
                <p>Espresso, steamed milk, and chocolate for a sweet pick-me-up.</p>
                <div class="price">$5.00</div>

                <button onclick="order('Mocha')">
                    Add to Order
                </button>
            </div>

        </div>

        <div class="order">
            <div id="orderText">
                Your order is empty ☕
            </div>

            <button onclick="clearOrder()">
                Clear Order
            </button>
        </div>

    </main>

    <footer>
        © 2026 Daily Grind Coffee · Good coffee, good day.
    </footer>

    <script>
        function order(coffee) {
            document.getElementById("orderText").innerText =
                coffee + " has been added to your order ☕";
        }

        function clearOrder() {
            document.getElementById("orderText").innerText =
                "Your order is empty ☕";
        }
    </script>

</body>
