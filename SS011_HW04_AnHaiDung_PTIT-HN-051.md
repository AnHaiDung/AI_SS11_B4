BÀI LÀM BÀI 4: CHIẾN LƯỢC SINH DỮ LIỆU GIẢ LẬP & TEST CASE

1. Nội dung Mega-Prompt duy nhất sử dụng
```text
Bạn là một Senior QA Engineer kiêm Chuyên gia viết Unit Test trong ngôn ngữ Java.

Nhiệm vụ của bạn là sinh một bộ dữ liệu giả lập (Mock Data) dạng JSON và viết mã nguồn Unit Test bằng JUnit 5 cho phương thức login(String username, String password) thuộc class UserAuthentication. Vì hệ thống chưa có Database test, bạn cần giả định logic của hàm login() này dựa trên các kịch bản kiểm thử bên dưới.

Hãy thực hiện chuỗi tác vụ sau:

1. Sinh bộ dữ liệu Mock Data chuẩn JSON gồm đúng 5 đối tượng user đại diện cho 5 kịch bản kiểm thử:
   - Scenario 1: Thông tin đúng (Đăng nhập thành công).
   - Scenario 2: Sai mật khẩu (Đăng nhập thất bại).
   - Scenario 3: Tài khoản bị khóa (Đăng nhập thất bại và báo lỗi tài khoản bị khóa).
   - Scenario 4: Chứa mã độc SQL Injection ở trường username (Hệ thống phải xử lý an toàn, từ chối đăng nhập hoặc ném ngoại lệ bảo mật).
   - Scenario 5: Mật khẩu rỗng (Hệ thống báo lỗi dữ liệu không hợp lệ).

2. Sinh mã nguồn JUnit 5 bằng Java để đọc bộ dữ liệu JSON trên (hoặc giả lập việc map dữ liệu đó) và tiến hành assert các kịch bản test cho hàm login(). Yêu cầu viết code clean, rõ ràng, có giải thích các trường hợp kiểm thử (Edge Cases) bằng comment.

Chỉ trả về nội dung nằm trong 2 khối code block tương ứng (khối code JSON và khối code Java), không giải thích dông dài bên ngoài.

2. Bộ Mock Data (Định dạng JSON)
[
  {
    "scenario": "Scenario 1: Valid Credentials",
    "username": "admin_user",
    "password": "SafePassword123!",
    "expectedResult": "SUCCESS",
    "expectedException": null
  },
  {
    "scenario": "Scenario 2: Incorrect Password",
    "username": "admin_user",
    "password": "WrongPassword999",
    "expectedResult": "INVALID_CREDENTIALS",
    "expectedException": null
  },
  {
    "scenario": "Scenario 3: Account Locked",
    "username": "locked_user",
    "password": "CorrectPassword123!",
    "expectedResult": "ACCOUNT_LOCKED",
    "expectedException": "AccountLockedException"
  },
  {
    "scenario": "Scenario 4: SQL Injection Vulnerability Mitigation",
    "username": "admin' OR '1'='1",
    "password": "AnyPassword1",
    "expectedResult": "SECURITY_VIOLATION",
    "expectedException": "SecurityException"
  },
  {
    "scenario": "Scenario 5: Empty Password",
    "username": "regular_user",
    "password": "",
    "expectedResult": "BAD_REQUEST",
    "expectedException": "IllegalArgumentException"
  }
]


3. Mã nguồn JUnit 5 Test Case (Định dạng Java)
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

/**
 * Unit Test cho class UserAuthentication tập trung vào các kịch bản Edge Cases.
 * Logic hàm login(username, password) được giả định dựa trên yêu cầu nghiệp vụ hệ thống.
 */
class UserAuthenticationTest {

    private UserAuthentication authService;

    @BeforeEach
    void setUp() {
        // Khởi tạo đối tượng trước mỗi test case
        authService = new UserAuthentication();
    }

    @Test
    @DisplayName("Scenario 1: Đăng nhập thành công với thông tin hợp lệ")
    void testLogin_Success() {
        boolean result = authService.login("admin_user", "SafePassword123!");
        assertTrue(result, "Đăng nhập phải thành công khi username và password đều đúng.");
    }

    @Test
    @DisplayName("Scenario 2: Thất bại khi nhập sai mật khẩu")
    void testLogin_WrongPassword() {
        boolean result = authService.login("admin_user", "WrongPassword999");
        assertFalse(result, "Đăng nhập phải thất bại khi mật khẩu không trùng khớp.");
    }

    @Test
    @DisplayName("Scenario 3: Ném ngoại lệ khi tài khoản đang bị khóa")
    void testLogin_AccountLocked() {
        // Giả định 'locked_user' là tài khoản đang bị khóa trong hệ thống
        assertThrows(AccountLockedException.class, () -> {
            authService.login("locked_user", "CorrectPassword123!");
        }, "Hệ thống phải chặn và ném ra AccountLockedException đối với tài khoản bị khóa.");
    }

    @Test
    @DisplayName("Scenario 4: Chặn mã độc tấn công SQL Injection ở trường username")
    void testLogin_SqlInjectionAttack() {
        // Edge Case: Username chứa ký tự đặc biệt nguy hiểm cấu trúc SQL câu lệnh bẻ khóa
        String sqlInjectionInput = "admin' OR '1'='1";
        
        assertThrows(SecurityException.class, () -> {
            authService.login(sqlInjectionInput, "AnyPassword1");
        }, "Hệ thống bảo mật nghiêm ngặt phải phát hiện ký tự lạ và ném ra SecurityException.");
    }

    @Test
    @DisplayName("Scenario 5: Từ chối xử lý và ném ngoại lệ dữ liệu rỗng khi password trống")
    void testLogin_EmptyPassword() {
        // Edge Case: Người dùng cố tình hoặc quên không nhập mật khẩu đầu vào
        assertThrows(IllegalArgumentException.class, () -> {
            authService.login("regular_user", "");
        }, "Hệ thống phải chặn validation ngay lập tức và ném ra IllegalArgumentException.");
    }
}

// --- ĐOẠN CODE GIẢ ĐỊNH CẤU TRÚC LOGIC HÀM VÀ EXCEPTION ĐỂ UNIT TEST CHẠY ĐƯỢC ---
class UserAuthentication {
    public boolean login(String username, String password) {
        if (password == null || password.isEmpty()) {
            throw new IllegalArgumentException("Password không được để trống");
        }
        if (username.contains("'") || username.contains("OR")) {
            throw new SecurityException("Phát hiện nguy cơ tấn công SQL Injection!");
        }
        if ("locked_user".equals(username)) {
            throw new AccountLockedException("Tài khoản đã bị khóa.");
        }
        if ("admin_user".equals(username) && "SafePassword123!".equals(password)) {
            return true;
        }
        return false;
    }
}

class AccountLockedException extends RuntimeException {
    public AccountLockedException(String message) { super(message); }
}