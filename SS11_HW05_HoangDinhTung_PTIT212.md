# Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

## 1. Thiết kế luồng (What & Why)

Đầu tiên, hệ thống cần chuẩn hóa quy trình tính toán để bóc tách các tham số cần thiết từ yêu cầu thô của Ban giám đốc TechShop.

- **Input (Đầu vào):**
  - `totalAmount` (double): Tổng giá trị đơn hàng thực tế đã giao dịch (VNĐ).
  - `isWeekend` (boolean): Trạng thái kiểm tra xem thời điểm phát sinh có rơi vào cuối tuần hay không.
  - `isVip` (boolean): Khách hàng có phải là hạng VIP hay không.
- **Output (Đầu ra):**
  - Số nguyên `int` đại diện cho điểm Loyalty Points được cấp (điểm thưởng không có chữ số thập phân, phần dư sẽ bị bãi bỏ bằng cách làm tròn xuống).

**📌 Sơ Đồ Luồng Xử Lý Nghiệp Vụ (ASCII Diagram):**

```text
[Input Data: Amount, isWeekend, isVip]
        |
        v
[Validation Layer] ----> (Nếu Amount < 0 -> Ném ngoại lệ hợp lệ - Exception)
        |
        +---> Bước 1: Tính điểm cơ bản (Base Points)
        |       |_ Base Points = floor(totalAmount / 100,000)
        |
        +---> Bước 2: Kiểm tra sự kiện cuối tuần (Weekend Bonus)
        |       |_ Nếu isWeekend == true -> Points = Base Points * 2
        |
        +---> Bước 3: Kiểm tra hạng thẻ (VIP Bonus)
        |       |_ Nếu isVip == true -> Final Points = Points + (Points * 20%)
        |
        v
[Output: Final Loyalty Points kiểu int nguyên]
```

## 2. Xây dựng Workflow / Mega-Prompt

Chuỗi lệnh (Prompt) trọn gói để yêu cầu AI sinh mã nguồn chuẩn Production, kèm Javadoc và Unit Test bao phủ toàn diện:

```markdown
Act as a Senior AI Solution Architect và Java Tech Lead.
Nhiệm vụ: Hiện thực hóa cấu trúc module "Loyalty Points" (Tính điểm thưởng) cho TechShop đạt tiêu chuẩn Production bao gồm: Mã nguồn logic Java, Javadoc giải nghĩa và Bộ Unit Test có độ bao phủ code (Coverage) cao nhất.
Ngữ cảnh nghiệp vụ: Ban Giám Đốc muốn tung tính năng tính điểm thưởng dựa vào giá trị thanh toán của đơn hàng đợt Sale cuối tuần. Hệ thống cần tính toán số điểm phát hành bảo đảm 3 quy tắc nghiệp vụ sau:

1. Base Point: Cứ tiêu 100,000 VNĐ thì được nhận 1 điểm thưởng (làm tròn xuống).
2. Weekend Bonus: Mua hàng vào cuối tuần (Thứ 7, CN) thì tổng số điểm nhận được nhân lên gấp đôi.
3. VIP Bonus: Khách hàng VIP luôn được cộng thêm 20% vào số điểm (áp dụng trên quỹ điểm thừa kế sau khi đã tính các ưu đãi ở trên), làm tròn xuống thành số nguyên.

Ràng buộc kỹ thuật:

- Viết 1 class `LoyaltyPointService` chứa phương thức `calculatePoints(double amount, boolean isWeekend, boolean isVip)`. Nếu amount < 0, ném ra ngoại lệ `IllegalArgumentException`.
- Hàm cần có Javadoc đầy đủ chuẩn hóa mô tả params, return, và @throws exception. Thêm inline comment giải thích nghiệp vụ tại từng bước nhân thưởng.
- Viết 1 class `LoyaltyPointServiceTest` bằng thư viện JUnit 5, bao phủ các trường hợp (Edge Cases): giá trị âm, dưới 100k, đúng 100k, ngày thường, cuối tuần, VIP, VIP + cuối tuần. Trừ giá trị âm quăng Exception thì tất cả hàm Test phải assert trả đúng mốc giá trị.

Định dạng: Phản hồi bằng 2 code block Java (1 chứa mã nguồn chính, 1 chứa file Unit test), hoàn toàn không giải thích lôi thôi thêm bằng văn bản thường.
```

## 3. Kiểm chứng thực tế (AI Text Log Simulation)

_Dưới đây là kết quả AI sinh ra khi chạy Mega-Prompt trên:_

**AI RESPONSE:**

```java
    /**
     * Dịch vụ tính toán điểm thưởng Loyalty Points cho khách hàng của TechShop.
     */
    public class LoyaltyPointService {

        /**
         * Tính số điểm thưởng dựa trên giá trị đơn hàng, thời điểm cuối tuần và phân hạng khách hàng VIP.
         *
         * @param amount    Tổng giá trị đơn hàng toán (VNĐ). Không được âm.
         * @param isWeekend Trạng thái hóa đơn có phát sinh vào cuối tuần không.
         * @param isVip     Trạng thái khách hàng kiểm tra xem có phải là thẻ VIP không.
         * @return int      Tổng số điểm thưởng nguyên sau khi tính toán.
         * @throws IllegalArgumentException nếu giá trị đơn hàng nhỏ hơn 0.
         */
        public int calculatePoints(double amount, boolean isWeekend, boolean isVip) {
            if (amount < 0) {
                throw new IllegalArgumentException("Giá trị đơn hàng thu về không được âm.");
            }

            // Bước 1: Tính điểm cơ bản (1 điểm cho mỗi 100,000 VNĐ)
            int points = (int) (amount / 100000);

            // Nếu không đạt cấu hình tối thiểu để có điểm, kết thúc sớm để tiết kiệm tài nguyên
            if (points == 0) {
                return 0;
            }

            // Bước 2: Nhân đôi điểm nếu sự kiện thanh toán vào cuối tuần
            if (isWeekend) {
                points *= 2;
            }

            // Bước 3: Cộng dồn thêm 20% tổng điểm nếu khách hàng thuộc nhóm VIP đặc biệt
            if (isVip) {
                points += (int) (points * 0.2); // Làm tròn xuống đối với số thập phân dôi ra (Ép kiểu int)
            }

            return points;
        }
    }
```

```java
    import org.junit.jupiter.api.BeforeEach;
    import org.junit.jupiter.api.DisplayName;
    import org.junit.jupiter.api.Test;
    import static org.junit.jupiter.api.Assertions.assertEquals;
    import static org.junit.jupiter.api.Assertions.assertThrows;

    public class LoyaltyPointServiceTest {

        private LoyaltyPointService pointService;

        @BeforeEach
        void setUp() {
            pointService = new LoyaltyPointService();
        }

        @Test
        @DisplayName("Kiểm tra ngoại lệ: Đơn hàng âm -> Ném IllegalArgumentException")
        void testCalculatePointsWithNegativeAmount() {
            assertThrows(IllegalArgumentException.class, () -> {
                pointService.calculatePoints(-50000, false, false);
            });
        }

        @Test
        @DisplayName("Kiểm tra Boundary: Đơn hàng dưới 100k -> Trả về 0 điểm")
        void testCalculatePointsBelow100k() {
            assertEquals(0, pointService.calculatePoints(99000, true, true));
        }

        @Test
        @DisplayName("Kiểm tra Boundary: Đơn hàng cơ bản đúng 100k -> 1 điểm")
        void testCalculatePointsExactly100k() {
            assertEquals(1, pointService.calculatePoints(100000, false, false));
        }

        @Test
        @DisplayName("Khách thường, không mua cuối tuần: Tính điểm cơ bản")
        void testCalculatePointsBasic() {
            // 250,000 / 100,000 = 2 điểm cơ bản
            assertEquals(2, pointService.calculatePoints(255000, false, false));
        }

        @Test
        @DisplayName("Khách thường, Mua cuối tuần: Tổng điểm x2")
        void testCalculatePointsWeekend() {
            // 250,000 -> 2 điểm * 2 (cuối tuần) = 4 điểm
            assertEquals(4, pointService.calculatePoints(250000, true, false));
        }

        @Test
        @DisplayName("Khách VIP, mua ngày thường: Tăng 20% tổng điểm")
        void testCalculatePointsVipOnly() {
            // 500,000 -> 5 điểm. VIP + 20% (1 điểm) = 6 điểm
            assertEquals(6, pointService.calculatePoints(500000, false, true));
        }

        @Test
        @DisplayName("Khách VIP, mua cuối tuần: Nhân đôi điểm base rồi cộng 20%")
        void testCalculatePointsWeekendAndVip() {
            // Trường hợp tổng hợp (Integration Edge Case)
            // 500,000 -> Base = 5 điểm
            // Cuối tuần -> 5 * 2 = 10 điểm
            // VIP -> 10 + 2 (20% của 10) = 12 điểm
            assertEquals(12, pointService.calculatePoints(500000, true, true));
        }
    }
```
