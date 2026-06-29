# BÀI 2: Thiết kế Prompt gỡ lỗi từ Stack Trace

## 1. Nội dung Prompt gỡ lỗi

````text
Hãy đóng vai trò là Java Debugger chuyên nghiệp.

Tôi đang gặp lỗi khi chạy phương thức lưu giao dịch của SecureBank vào cơ sở dữ liệu quan hệ. Hệ thống bị sập và ném lỗi liên quan đến ràng buộc dữ liệu.

Hãy phân tích mã nguồn và Stack Trace dưới đây, sau đó:
1. Giải nghĩa thông báo lỗi.
2. Chỉ ra nguyên nhân gốc rễ (Root Cause).
3. Tối ưu lại hàm saveTransaction.
4. Bổ sung logic kiểm tra userId có tồn tại trong bảng users hay không trước khi insert.
5. Nếu userId không tồn tại, hãy ném ngoại lệ tùy chỉnh UserNotFoundException.
6. Không để cơ sở dữ liệu tự ném lỗi Foreign Key Constraint Violation.
7. Sử dụng PreparedStatement an toàn.
8. Dùng try-with-resources để đóng tài nguyên.
9. Xuất mã Java đã sửa gồm:
   - UserNotFoundException.java
   - TransactionRepository.java

Mã nguồn gây lỗi:

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation) dưới CSDL
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}
````

Stack Trace thực tế:

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214]
at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
at TransactionRepository.saveTransaction(TransactionRepository.java:13)
at Main.main(Main.java:10)
```

````

---

## 2. Minh chứng phản hồi AI

```text
[AI RESPONSE LOG - START]

## 1. Giải nghĩa lỗi

Lỗi xuất hiện là:

org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException

Thông báo chính:

Referential integrity constraint violation:
PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)

Điều này có nghĩa là chương trình đang cố insert một bản ghi vào bảng transactions với user_id = 99, nhưng trong bảng users không tồn tại user có id = 99.

Câu SQL gây lỗi:

INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)

Vị trí lỗi:

TransactionRepository.saveTransaction(TransactionRepository.java:13)

---

## 2. Nguyên nhân gốc rễ

Root Cause là phương thức saveTransaction đang insert trực tiếp giao dịch mà không kiểm tra userId có tồn tại trong bảng users hay không.

Do bảng transactions có khóa ngoại:

transactions.user_id -> users.id

nên khi user_id không tồn tại, cơ sở dữ liệu chặn insert và ném lỗi Foreign Key Constraint Violation.

---

## 3. Cách sửa

Cần sửa theo hướng:

1. Kiểm tra userId có tồn tại trong bảng users không.
2. Nếu không tồn tại, ném UserNotFoundException.
3. Nếu tồn tại, mới thực hiện INSERT vào bảng transactions.
4. Dùng try-with-resources để tự động đóng PreparedStatement và ResultSet.
5. Không để lỗi khóa ngoại xảy ra ở tầng database.

---

## UserNotFoundException.java

```java
public class UserNotFoundException extends Exception {

    public UserNotFoundException(Long userId) {
        super("User with id " + userId + " does not exist.");
    }
}
````

---

## TransactionRepository.java

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(String transactionId, Long userId, double amount)
            throws SQLException, UserNotFoundException {

        if (transactionId == null || transactionId.isBlank()) {
            throw new IllegalArgumentException("transactionId must not be null or blank.");
        }

        if (userId == null) {
            throw new IllegalArgumentException("userId must not be null.");
        }

        if (amount <= 0) {
            throw new IllegalArgumentException("amount must be greater than zero.");
        }

        if (!userExists(userId)) {
            throw new UserNotFoundException(userId);
        }

        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);
            ps.executeUpdate();
        }
    }

    private boolean userExists(Long userId) throws SQLException {
        String sql = "SELECT 1 FROM users WHERE id = ?";

        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setLong(1, userId);

            try (ResultSet rs = ps.executeQuery()) {
                return rs.next();
            }
        }
    }
}
```

---

## 4. Kết quả sau khi sửa

Nếu gọi:

```java
repository.saveTransaction("TXN001", 99L, 500000);
```

mà bảng users không có user id = 99, chương trình sẽ ném lỗi rõ ràng hơn:

```text
UserNotFoundException: User with id 99 does not exist.
```

Thay vì để cơ sở dữ liệu ném lỗi khó hiểu:

```text
JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation
```

Cách xử lý mới an toàn hơn vì lỗi được phát hiện ở tầng ứng dụng trước khi insert dữ liệu vào database.

[AI RESPONSE LOG - END]

```

---

## 3. Kết luận

Prompt trên hiệu quả vì cung cấp đầy đủ mã nguồn, Stack Trace, vai trò của AI, yêu cầu phân tích Root Cause và yêu cầu sửa code cụ thể. Phiên bản code đã sửa giúp kiểm tra `userId` trước khi insert, tránh lỗi khóa ngoại và thay bằng ngoại lệ tùy chỉnh `UserNotFoundException`.
```
