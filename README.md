import java.sql.*;
import java.util.Scanner;

public class ChuksKitchenApp {

    static final String URL = "jdbc:mysql://localhost:3306/chucks_kitchen";
    static final String USER = "root";
    static final String PASSWORD = ""; // put your MySQL password if you have one

    static Scanner scanner = new Scanner(System.in);
    static Connection conn;

    public static void main(String[] args) {

        try {
            conn = DriverManager.getConnection(URL, USER, PASSWORD);
            System.out.println("Connected to database successfully!");

            while (true) {
                System.out.println("\n==== CHUKS KITCHEN ====");
                System.out.println("1. Register User");
                System.out.println("2. Add Food");
                System.out.println("3. View Foods");
                System.out.println("4. Place Order");
                System.out.println("5. View Orders");
                System.out.println("6. Exit");
                System.out.print("Choose option: ");

                int choice = scanner.nextInt();
                scanner.nextLine();

                switch (choice) {
                    case 1 -> registerUser();
                    case 2 -> addFood();
                    case 3 -> viewFoods();
                    case 4 -> placeOrder();
                    case 5 -> viewOrders();
                    case 6 -> {
                        System.out.println("Goodbye!");
                        return;
                    }
                    default -> System.out.println("Invalid choice.");
                }
            }

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    // 
    REGISTER USER 
    static void registerUser() throws SQLException {
        System.out.print("Enter name: ");
        String name = scanner.nextLine();

        System.out.print("Enter email: ");
        String email = scanner.nextLine();

        String sql = "INSERT INTO users (name, email) VALUES (?, ?)";
        PreparedStatement stmt = conn.prepareStatement(sql);
        stmt.setString(1, name);
        stmt.setString(2, email);

        stmt.executeUpdate();
        System.out.println("User registered successfully!");
    }

    //  ADD FOOD 
    static void addFood() throws SQLException {
        System.out.print("Enter food name: ");
        String name = scanner.nextLine();

        System.out.print("Enter price: ");
        double price = scanner.nextDouble();
        scanner.nextLine();

        String sql = "INSERT INTO foods (name, price) VALUES (?, ?)";
        PreparedStatement stmt = conn.prepareStatement(sql);
        stmt.setString(1, name);
        stmt.setDouble(2, price);

        stmt.executeUpdate();
        System.out.println("Food added successfully!");
    }

    //  VIEW FOODS 
    static void viewFoods() throws SQLException {
        String sql = "SELECT * FROM foods WHERE available = TRUE";
        Statement stmt = conn.createStatement();
        ResultSet rs = stmt.executeQuery(sql);

        System.out.println("\nAvailable Foods:");
        while (rs.next()) {
            System.out.println(
                    rs.getLong("id") + " - " +
                    rs.getString("name") + " - $" +
                    rs.getDouble("price"));
        }
    }

    //  PLACE ORDER 
    static void placeOrder() throws SQLException {

        System.out.print("Enter User ID: ");
        int userId = scanner.nextInt();
        scanner.nextLine();

        // check user
        String checkUser = "SELECT * FROM users WHERE id = ?";
        PreparedStatement userStmt = conn.prepareStatement(checkUser);
        userStmt.setInt(1, userId);
        ResultSet userRs = userStmt.executeQuery();

        if (!userRs.next()) {
            System.out.println("User not found.");
            return;
        }

        // create order
        String createOrder = "INSERT INTO orders (user_id) VALUES (?)";
        PreparedStatement orderStmt = conn.prepareStatement(createOrder, Statement.RETURN_GENERATED_KEYS);
        orderStmt.setInt(1, userId);
        orderStmt.executeUpdate();

        ResultSet keys = orderStmt.getGeneratedKeys();
        keys.next();
        long orderId = keys.getLong(1);

        while (true) {
            System.out.print("Enter Food ID (0 to finish): ");
            long foodId = scanner.nextLong();
            scanner.nextLine();

            if (foodId == 0) break;

            String checkFood = "SELECT * FROM foods WHERE id = ? AND available = TRUE";
            PreparedStatement foodStmt = conn.prepareStatement(checkFood);
            foodStmt.setLong(1, foodId);
            ResultSet foodRs = foodStmt.executeQuery();

            if (!foodRs.next()) {
                System.out.println("Food not available.");
                continue;
            }

            String insertItem = "INSERT INTO order_items (order_id, food_id) VALUES (?, ?)";
            PreparedStatement itemStmt = conn.prepareStatement(insertItem);
            itemStmt.setLong(1, orderId);
            itemStmt.setLong(2, foodId);
            itemStmt.executeUpdate();

            System.out.println("Food added to order!");
        }

        System.out.println("Order placed successfully!");
    }

    // VIEW ORDERS 
    static void viewOrders() throws SQLException {

        String sql = """
                SELECT o.id AS order_id, u.name, f.name AS food_name
                FROM orders o
                JOIN users u ON o.user_id = u.id
                JOIN order_items oi ON o.id = oi.order_id
                JOIN foods f ON oi.food_id = f.id
                ORDER BY o.id
                """;

        Statement stmt = conn.createStatement();
        ResultSet rs = stmt.executeQuery(sql);

        System.out.println("\nOrders:");
        while (rs.next()) {
            System.out.println("Order #" + rs.getLong("order_id")
                    + " | User: " + rs.getString("name")
                    + " | Food: " + rs.getString("food_name"));
        }
    }
}
