Steps:

Install MySQL Connector/J.

Load the JDBC driver.

Establish a connection using DriverManager.

Execute SQL queries using Statement or PreparedStatement.

Close the connection.

Example:
                                                                                                                                                                Connection conn = DriverManager.getConnection("jdbc:mysql://localhost:3306/school", "user", "password");
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery("SELECT * FROM students");
while (rs.next()) {
    System.out.println(rs.getString("name"));
}
conn.close();