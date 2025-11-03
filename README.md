import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

public class FetchEmployee {
    public static void main(String[] args) {
        String url      = "jdbc:mysql://localhost:3306/yourDatabase?useSSL=false&serverTimezone=UTC";
        String user     = "yourUsername";
        String password = "yourPassword";

        try {
            // Optional: Class.forName("com.mysql.cj.jdbc.Driver");
            Connection conn = DriverManager.getConnection(url, user, password);
            Statement  stmt = conn.createStatement();
            String sql     = "SELECT EmpID, Name, Salary FROM Employee";
            ResultSet rs   = stmt.executeQuery(sql);

            System.out.println("EmpID | Name       | Salary");
            System.out.println("-----------------------------");
            while (rs.next()) {
                int    empId  = rs.getInt("EmpID");
                String name  = rs.getString("Name");
                double salary= rs.getDouble("Salary");
                System.out.printf("%5d | %-10s | %.2f%n", empId, name, salary);
            }

            rs.close();
            stmt.close();
            conn.close();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
import java.sql.*;
import java.util.Scanner;

public class ProductCRUD {
    private static final String URL      = "jdbc:mysql://localhost:3306/yourDatabase?useSSL=false&serverTimezone=UTC";
    private static final String USER     = "yourUsername";
    private static final String PASSWORD = "yourPassword";

    public static void main(String[] args) {
        try (Connection conn = DriverManager.getConnection(URL, USER, PASSWORD);
             Scanner    sc   = new Scanner(System.in)) {
            conn.setAutoCommit(false);
            boolean looping = true;

            while (looping) {
                System.out.println("\n--- Product Menu ---");
                System.out.println("1. Create a product");
                System.out.println("2. Read all products");
                System.out.println("3. Update a product");
                System.out.println("4. Delete a product");
                System.out.println("5. Exit");
                System.out.print("Choose: ");
                int choice = sc.nextInt();

                try {
                    switch (choice) {
                        case 1 -> createProduct(conn, sc);
                        case 2 -> readProducts(conn);
                        case 3 -> updateProduct(conn, sc);
                        case 4 -> deleteProduct(conn, sc);
                        case 5 -> {
                            looping = false;
                            break;
                        }
                        default -> System.out.println("Invalid choice");
                    }
                    conn.commit();
                } catch (SQLException ex) {
                    System.out.println("Error occurred, rolling back");
                    conn.rollback();
                    ex.printStackTrace();
                }
            }

        } catch (SQLException ex) {
            ex.printStackTrace();
        }
    }

    private static void createProduct(Connection conn, Scanner sc) throws SQLException {
        System.out.print("Enter ProductName: ");
        String name = sc.next();
        System.out.print("Enter Price: ");
        double price = sc.nextDouble();
        System.out.print("Enter Quantity: ");
        int qty = sc.nextInt();

        String sql = "INSERT INTO Product (ProductName, Price, Quantity) VALUES (?, ?, ?)";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, name);
            ps.setDouble(2, price);
            ps.setInt(3, qty);
            int rows = ps.executeUpdate();
            System.out.println(rows + " product(s) created.");
        }
    }

    private static void readProducts(Connection conn) throws SQLException {
        String sql = "SELECT ProductID, ProductName, Price, Quantity FROM Product";
        try (Statement stmt = conn.createStatement();
             ResultSet rs   = stmt.executeQuery(sql)) {
            System.out.println("ID | Name         | Price   | Quantity");
            System.out.println("------------------------------------------");
            while (rs.next()) {
                int    id   = rs.getInt("ProductID");
                String name= rs.getString("ProductName");
                double price = rs.getDouble("Price");
                int    qty   = rs.getInt("Quantity");
                System.out.printf("%2d | %-12s | %7.2f | %8d%n", id, name, price, qty);
            }
        }
    }

    private static void updateProduct(Connection conn, Scanner sc) throws SQLException {
        System.out.print("Enter ProductID to update: ");
        int id = sc.nextInt();
        System.out.print("Enter new Price: ");
        double price = sc.nextDouble();
        System.out.print("Enter new Quantity: ");
        int qty = sc.nextInt();

        String sql = "UPDATE Product SET Price = ?, Quantity = ? WHERE ProductID = ?";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setDouble(1, price);
            ps.setInt(2, qty);
            ps.setInt(3, id);
            int rows = ps.executeUpdate();
            System.out.println(rows + " product(s) updated.");
        }
    }

    private static void deleteProduct(Connection conn, Scanner sc) throws SQLException {
        System.out.print("Enter ProductID to delete: ");
        int id = sc.nextInt();

        String sql = "DELETE FROM Product WHERE ProductID = ?";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, id);
            int rows = ps.executeUpdate();
            System.out.println(rows + " product(s) deleted.");
        }
    }
}
import java.sql.*;
import java.util.Scanner;

public class ProductCRUD {
    private static final String URL      = "jdbc:mysql://localhost:3306/yourDatabase?useSSL=false&serverTimezone=UTC";
    private static final String USER     = "yourUsername";
    private static final String PASSWORD = "yourPassword";

    public static void main(String[] args) {
        try (Connection conn = DriverManager.getConnection(URL, USER, PASSWORD);
             Scanner    sc   = new Scanner(System.in)) {
            conn.setAutoCommit(false);
            boolean looping = true;

            while (looping) {
                System.out.println("\n--- Product Menu ---");
                System.out.println("1. Create a product");
                System.out.println("2. Read all products");
                System.out.println("3. Update a product");
                System.out.println("4. Delete a product");
                System.out.println("5. Exit");
                System.out.print("Choose: ");
                int choice = sc.nextInt();

                try {
                    switch (choice) {
                        case 1 -> createProduct(conn, sc);
                        case 2 -> readProducts(conn);
                        case 3 -> updateProduct(conn, sc);
                        case 4 -> deleteProduct(conn, sc);
                        case 5 -> {
                            looping = false;
                            break;
                        }
                        default -> System.out.println("Invalid choice");
                    }
                    conn.commit();
                } catch (SQLException ex) {
                    System.out.println("Error occurred, rolling back");
                    conn.rollback();
                    ex.printStackTrace();
                }
            }

        } catch (SQLException ex) {
            ex.printStackTrace();
        }
    }

    private static void createProduct(Connection conn, Scanner sc) throws SQLException {
        System.out.print("Enter ProductName: ");
        String name = sc.next();
        System.out.print("Enter Price: ");
        double price = sc.nextDouble();
        System.out.print("Enter Quantity: ");
        int qty = sc.nextInt();

        String sql = "INSERT INTO Product (ProductName, Price, Quantity) VALUES (?, ?, ?)";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, name);
            ps.setDouble(2, price);
            ps.setInt(3, qty);
            int rows = ps.executeUpdate();
            System.out.println(rows + " product(s) created.");
        }
    }

    private static void readProducts(Connection conn) throws SQLException {
        String sql = "SELECT ProductID, ProductName, Price, Quantity FROM Product";
        try (Statement stmt = conn.createStatement();
             ResultSet rs   = stmt.executeQuery(sql)) {
            System.out.println("ID | Name         | Price   | Quantity");
            System.out.println("------------------------------------------");
            while (rs.next()) {
                int    id   = rs.getInt("ProductID");
                String name= rs.getString("ProductName");
                double price = rs.getDouble("Price");
                int    qty   = rs.getInt("Quantity");
                System.out.printf("%2d | %-12s | %7.2f | %8d%n", id, name, price, qty);
            }
        }
    }

    private static void updateProduct(Connection conn, Scanner sc) throws SQLException {
        System.out.print("Enter ProductID to update: ");
        int id = sc.nextInt();
        System.out.print("Enter new Price: ");
        double price = sc.nextDouble();
        System.out.print("Enter new Quantity: ");
        int qty = sc.nextInt();

        String sql = "UPDATE Product SET Price = ?, Quantity = ? WHERE ProductID = ?";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setDouble(1, price);
            ps.setInt(2, qty);
            ps.setInt(3, id);
            int rows = ps.executeUpdate();
            System.out.println(rows + " product(s) updated.");
        }
    }

    private static void deleteProduct(Connection conn, Scanner sc) throws SQLException {
        System.out.print("Enter ProductID to delete: ");
        int id = sc.nextInt();

        String sql = "DELETE FROM Product WHERE ProductID = ?";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, id);
            int rows = ps.executeUpdate();
            System.out.println(rows + " product(s) deleted.");
        }
    }
}
public class Student {
    private int    studentId;
    private String name;
    private String department;
    private double marks;

    // Constructors, getters & setters
    public Student() {}

    public Student(int studentId, String name, String department, double marks) {
        this.studentId  = studentId;
        this.name       = name;
        this.department = department;
        this.marks      = marks;
    }

    public int getStudentId()   { return studentId;    }
    public void setStudentId(int studentId) { this.studentId = studentId; }

    public String getName()     { return name;         }
    public void setName(String name) { this.name = name; }

    public String getDepartment() { return department; }
    public void setDepartment(String department) { this.department = department; }

    public double getMarks()       { return marks;      }
    public void setMarks(double marks)   { this.marks = marks;   }
}
import java.sql.*;
import java.util.ArrayList;
import java.util.List;

public class StudentController {
    private static final String URL      = "jdbc:mysql://localhost:3306/yourDatabase?useSSL=false&serverTimezone=UTC";
    private static final String USER     = "yourUsername";
    private static final String PASSWORD = "yourPassword";

    public StudentController() {
        try {
            // Optional: Class.forName("com.mysql.cj.jdbc.Driver");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    private Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }

    public List<Student> getAllStudents() throws SQLException {
        List<Student> list = new ArrayList<>();
        String sql = "SELECT StudentID, Name, Department, Marks FROM Student";
        try (Connection conn = getConnection();
             Statement  stmt = conn.createStatement();
             ResultSet  rs   = stmt.executeQuery(sql)) {
            while (rs.next()) {
                Student s = new Student();
                s.setStudentId(rs.getInt("StudentID"));
                s.setName(rs.getString("Name"));
                s.setDepartment(rs.getString("Department"));
                s.setMarks(rs.getDouble("Marks"));
                list.add(s);
            }
        }
        return list;
    }

    public boolean addStudent(Student s) throws SQLException {
        String sql = "INSERT INTO Student (Name, Department, Marks) VALUES (?, ?, ?)";
        try (Connection conn = getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, s.getName());
            ps.setString(2, s.getDepartment());
            ps.setDouble(3, s.getMarks());
            return ps.executeUpdate() == 1;
        }
    }

    public boolean updateStudent(Student s) throws SQLException {
        String sql = "UPDATE Student SET Name = ?, Department = ?, Marks = ? WHERE StudentID = ?";
        try (Connection conn = getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, s.getName());
            ps.setString(2, s.getDepartment());
            ps.setDouble(3, s.getMarks());
            ps.setInt(4, s.getStudentId());
            return ps.executeUpdate() == 1;
        }
    }

    public boolean deleteStudent(int studentId) throws SQLException {
        String sql = "DELETE FROM Student WHERE StudentID = ?";
        try (Connection conn = getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, studentId);
            return ps.executeUpdate() == 1;
        }
    }
}
import java.util.List;
import java.util.Scanner;

public class StudentView {
    private final StudentController controller = new StudentController();
    private final Scanner sc = new Scanner(System.in);

    public void showMenu() {
        while (true) {
            System.out.println("\n--- Student Management ---");
            System.out.println("1. Add Student");
            System.out.println("2. View All Students");
            System.out.println("3. Update Student");
            System.out.println("4. Delete Student");
            System.out.println("5. Exit");
            System.out.print("Choose: ");
            int choice = sc.nextInt();
            sc.nextLine(); // consume newline

            try {
                switch (choice) {
                    case 1 -> addStudent();
                    case 2 -> viewAll();
                    case 3 -> updateStudent();
                    case 4 -> deleteStudent();
                    case 5 -> {
                        System.out.println("Exiting...");
                        return;
                    }
                    default -> System.out.println("Invalid choice");
                }
            } catch (Exception e) {
                System.out.println("Error: " + e.getMessage());
            }
        }
    }

    private void addStudent() throws Exception {
        System.out.print("Name: ");
        String name = sc.nextLine();
        System.out.print("Department: ");
        String dept = sc.nextLine();
        System.out.print("Marks: ");
        double marks = sc.nextDouble();
        sc.nextLine();

        Student s = new Student(0, name, dept, marks);
        if (controller.addStudent(s)) {
            System.out.println("Student added.");
        } else {
            System.out.println("Failed to add student.");
        }
    }

    private void viewAll() throws Exception {
        List<Student> list = controller.getAllStudents();
        System.out.println("ID | Name        | Department   | Marks");
        System.out.println("-------------------------------------------");
        for (Student s : list) {
            System.out.printf("%2d | %-12s | %-12s | %.2f%n",
                s.getStudentId(), s.getName(), s.getDepartment(), s.getMarks());
        }
    }

    private void updateStudent() throws Exception {
        System.out.print("Enter StudentID to update: ");
        int id = sc.nextInt();
        sc.nextLine();
        System.out.print("New Name: ");
        String name = sc.nextLine();
        System.out.print("New Department: ");
        String dept = sc.nextLine();
        System.out.print("New Marks: ");
        double marks = sc.nextDouble();
        sc.nextLine();

        Student s = new Student(id, name, dept, marks);
        if (controller.updateStudent(s)) {
            System.out.println("Student updated.");
        } else {
            System.out.println("Failed to update.");
        }
    }

    private void deleteStudent() throws Exception {
        System.out.print("Enter StudentID to delete: ");
        int id = sc.nextInt();
        sc.nextLine();
        if (controller.deleteStudent(id)) {
            System.out.println("Student deleted.");
        } else {
            System.out.println("Failed to delete.");
        }
    }
}
