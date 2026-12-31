# 🍔 Web-Based Food Ordering System
### Order Smart, Eat Fresh!

Welcome to the **Web-Based Food Ordering System**, a web application developed to simplify the food ordering process through a user-friendly online platform. The system allows customers to browse available food items, add their selections to a shopping cart, manage quantities, and review order details before checkout.

## ✨ Features

- 🍽️ **Food Browsing** – Explore available food items and their details.
- 🛒 **Shopping Cart Management** – Add food items, update quantities, remove individual items, and clear the cart.
- 📋 **Cart Overview** – View selected food items, prices, quantities, and subtotals.
- 💰 **Order Summary** – Calculate subtotal, estimated tax, delivery fee, and total amount.
- 🔐 **User Authentication** – Manage authenticated access to customer-related features.
- 📦 **Checkout Access** – Proceed from the shopping cart to the checkout process.
- 📱 **User-Friendly Interface** – Navigate the application through a web-based interface.

## 👨‍💻 Project Developer

This project was independently designed and developed as an individual software development project.

- **Developer:** Ravidu Miuranga
- **GitHub:** [Ravidu612](https://github.com/Ravidu612)

## 🚀 Tech Stack

- **Backend:** Java 21, Spring Boot 3.4.5
- **Frontend:** HTML, CSS, JavaScript, Thymeleaf, Bootstrap
- **Database:** MySQL
- **Security:** Spring Security
- **Data Access:** Spring Data JPA, Hibernate
- **Build Tool:** Apache Maven
- **Architecture:** Model-View-Controller (MVC)

## 📁 Project Structure

```text
web-based-food-ordering-system/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/foodie/app/
│       │       ├── config/
│       │       ├── controller/
│       │       ├── dto/
│       │       ├── entity/
│       │       ├── exception/
│       │       ├── repository/
│       │       ├── service/
│       │       └── FoodOrderingApplication.java
│       │
│       └── resources/
│           ├── static/
│           │   ├── css/
│           │   ├── images/
│           │   └── js/
│           └── templates/
│
├── pom.xml
├── .gitignore
└── README.md
```

## 🛒 Main Functionalities

### 1. Food Browsing
- Browse available food items.
- View food information and prices.
- Select food items for ordering.

### 2. Customer Cart Management
- Add selected food items to the shopping cart.
- View all items in the cart.
- Update item quantities.
- Remove individual cart items.
- Clear all items from the cart.
- View available stock information.

### 3. Order Summary
- Calculate the subtotal of selected items.
- Display estimated tax.
- Include the delivery fee.
- Calculate the final total amount.
- Continue to checkout.

### 4. User Authentication
- Support authenticated customer access.
- Retrieve the customer profile associated with the logged-in account.
- Protect customer cart operations through Spring Security.

## 🏗️ System Architecture

The application follows the **Model-View-Controller (MVC)** architectural pattern.

- **Model:** Entity classes represent the application's data.
- **View:** Thymeleaf templates display the user interface.
- **Controller:** Handles HTTP requests and coordinates application operations.
- **Service:** Contains business logic and application operations.
- **Repository:** Handles database access.
- **DTO:** Transfers data between application layers.

## 📸 Screenshots

Add screenshots of the application to the repository.

Suggested screenshot directory:

```text
docs/
└── screenshots/
    ├── home-page.png
    ├── food-menu.png
    └── shopping-cart.png
```

Once the screenshots are uploaded, display them using:

```markdown
### Home Page
![Home Page](docs/screenshots/home-page.png)

### Food Menu
![Food Menu](docs/screenshots/food-menu.png)

### Shopping Cart
![Shopping Cart](docs/screenshots/shopping-cart.png)
```

## ⚙️ Installation & Setup

### Prerequisites

Make sure the following software is installed:

- Java Development Kit (JDK) 21
- MySQL Server
- Apache Maven
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Ravidu612/web-based-food-ordering-system.git
```

Navigate to the project directory:

```bash
cd web-based-food-ordering-system
```

### 2. Configure the Database

Create a MySQL database and configure the connection details in:

```text
src/main/resources/application.properties
```

Update the database URL, username, and password according to your local MySQL configuration.

**Security Note:** Do not upload real database passwords, API keys, or other confidential information to the public repository.

### 3. Run the Application

Run the following command from the project root directory:

```bash
mvn spring-boot:run
```

Alternatively, build the application using:

```bash
mvn clean install
```

### 4. Access the Application

Open your web browser and visit:

```text
http://localhost:8080
```

## 🔗 Cart Management Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/cart` | View shopping cart |
| POST | `/cart/add` | Add food item |
| POST | `/cart/update` | Update item quantity |
| POST | `/cart/remove/{itemId}` | Remove cart item |
| POST | `/cart/clear` | Clear shopping cart |

## 🔮 Future Improvements

- Online payment gateway integration.
- Real-time order status tracking.
- Customer reviews and ratings.
- Email order confirmation notifications.
- Improved mobile responsiveness.
- Advanced food search and filtering.

## 🤝 License

This project was developed for educational and software development purposes. No specific open-source license has been declared.

## 📬 Contact

For questions, feedback, or project-related discussions, please visit the developer's GitHub profile:

[GitHub – Ravidu612](https://github.com/Ravidu612)

---

⭐ If you find this project interesting, feel free to explore the repository and its implementation.
