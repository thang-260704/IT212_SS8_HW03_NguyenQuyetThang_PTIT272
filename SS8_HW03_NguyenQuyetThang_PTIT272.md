# IT212_SS8_HW03 - Thực hành Refactor Clean Code

// Phân tích các điểm vi phạm Clean Code của đoạn mã ban đầu

Đoạn code `LedgerBalanceCalculator` ban đầu có thể chạy được trong một số trường hợp đơn giản, nhưng chưa đạt chuẩn Clean Code và khó bảo trì trong dự án thực tế.

Thứ nhất, tên method `calc` quá ngắn và không thể hiện rõ chức năng. Method này thực chất đang tính tổng số dư tài khoản theo chi nhánh, vì vậy nên đặt tên rõ hơn như `calculateTotalBalance`.

Thứ hai, các biến như `list`, `a`, `branch` chưa đủ rõ nghĩa. Biến `list` nên đổi thành `accounts`, biến `a` nên đổi thành `account`, giúp người đọc hiểu ngay dữ liệu đang xử lý.

Thứ ba, code có quá nhiều câu lệnh `if` lồng nhau. Điều này làm code bị thụt vào sâu, khó đọc và khó kiểm tra logic. Đây là dấu hiệu nên áp dụng kỹ thuật Guard Clauses hoặc Stream API.

Thứ tư, code không xử lý tốt trường hợp dữ liệu null. Ví dụ `a.getBranch().equals(branch)` có thể gây `NullPointerException` nếu `getBranch()` trả về null.

Thứ năm, logic lọc tài khoản theo chi nhánh, trạng thái active và số dư dương bị trộn vào trong một method dài. Điều này làm code khó mở rộng nếu sau này thêm điều kiện lọc khác.

Thứ sáu, code dùng kiểu `double` cho tiền tệ. Trong hệ thống ngân hàng, nên cân nhắc dùng `BigDecimal` để tránh sai số làm tròn. Tuy nhiên trong phạm vi bài này, em giữ nguyên kiểu `double` để bảo toàn logic gốc.

Cuối cùng, code không có logging. Khi cần kiểm tra hệ thống đã duyệt bao nhiêu tài khoản và tổng tiền tính được là bao nhiêu, lập trình viên không có thông tin ghi vết.

// Prompt vòng 1 - Robustness & Clean Code

```text
Bạn là một Senior Java Developer chuyên refactor code legacy theo chuẩn Clean Code.

Hãy refactor đoạn code LedgerBalanceCalculator dưới đây theo hướng Robustness & Clean Code.

Yêu cầu:
1. Loại bỏ cấu trúc if-else lồng nhau sâu bằng kỹ thuật Return Early hoặc Guard Clauses.
2. Đổi tên method, biến và tham số rõ nghĩa theo quy ước Clean Code.
3. Kiểm tra null an toàn để tránh NullPointerException, đặc biệt ở account, branch, account.getBranch(), account.getStatus().
4. Giữ nguyên logic nghiệp vụ:
   - Chỉ tính tài khoản thuộc đúng branch.
   - Nếu activeOnly = true thì chỉ tính tài khoản có status = "ACTIVE".
   - Chỉ cộng balance > 0.
5. Không thay đổi kiểu trả về hiện tại.
6. Trả về mã nguồn Java đã refactor.

Code ban đầu:

import java.util.List;

public class LedgerBalanceCalculator {

    public double calc(List<Account> list, String branch, boolean activeOnly) {

        double total = 0;

        if (list != null) {

            for (Account a : list) {

                if (a != null) {

                    if (a.getBranch().equals(branch)) {

                        if (activeOnly) {

                            if (a.getStatus().equals("ACTIVE")) {

                                if (a.getBalance() > 0) {

                                    total += a.getBalance();
                                }
                            }

                        } else {

                            if (a.getBalance() > 0) {

                                total += a.getBalance();
                            }
                        }
                    }
                }
            }
        }

        return total;
    }
}
```

// Prompt vòng 2 - Maintainability & OOP

```text
Dựa trên phiên bản đã refactor ở vòng 1, hãy tiếp tục nâng cấp theo hướng Maintainability & OOP.

Yêu cầu:
1. Sử dụng Java 17 Stream API để viết code ngắn gọn và dễ đọc hơn.
2. Tách điều kiện lọc thành các method riêng:
   - isValidAccount()
   - belongsToBranch()
   - matchesActiveFilter()
   - hasPositiveBalance()
3. Nếu class này chạy trong môi trường Spring Boot, bổ sung annotation @Transactional(readOnly = true) cho method tính toán.
4. Giữ nguyên logic nghiệp vụ.
5. Không làm thay đổi đầu ra so với code gốc.
6. Trả về mã nguồn Java hoàn chỉnh.
```

// Prompt vòng 3 - Logging & Context Tuning

```text
Tiếp tục nâng cấp phiên bản code ở vòng 2 cho phù hợp với môi trường doanh nghiệp.

Yêu cầu:
1. Tích hợp Lombok @Slf4j.
2. Log ở cấp độ INFO khi bắt đầu tính toán, gồm branch và activeOnly.
3. Log số lượng tài khoản đầu vào được duyệt qua.
4. Log tổng tiền cuối cùng tính được.
5. Không log dữ liệu nhạy cảm không cần thiết.
6. Giữ @Transactional(readOnly = true).
7. Giữ Java 17 Stream API.
8. Trả về mã nguồn Java LedgerBalanceCalculator hoàn chỉnh sau tối ưu.
```

// Minh chứng chạy thực tế - Text log phản hồi lượt chat cuối cùng

```text
AI RESPONSE:

Dưới đây là phiên bản LedgerBalanceCalculator đã được tối ưu theo chuẩn Clean Code và phù hợp hơn với môi trường Spring Boot.

Các cải tiến chính:
- Đổi tên method và biến rõ nghĩa.
- Sử dụng Java Stream API để giảm if-else lồng nhau.
- Tách điều kiện lọc thành các method nhỏ.
- Dùng @Transactional(readOnly = true) vì đây là nghiệp vụ chỉ đọc dữ liệu.
- Dùng @Slf4j để ghi log quá trình tính toán.
- Kiểm tra null an toàn để tránh NullPointerException.
```

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Service
@Slf4j
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    @Transactional(readOnly = true)
    public double calculateTotalBalance(
            List<Account> accounts,
            String branch,
            boolean activeOnly
    ) {

        int totalInputAccounts = accounts == null ? 0 : accounts.size();

        log.info(
                "Start calculating ledger balance. branch={}, activeOnly={}, totalInputAccounts={}",
                branch,
                activeOnly,
                totalInputAccounts
        );

        if (accounts == null || accounts.isEmpty()) {

            log.info(
                    "Finished calculating ledger balance. totalBalance={}",
                    0.0
            );

            return 0.0;
        }

        double totalBalance = accounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> belongsToBranch(account, branch))
                .filter(account -> matchesActiveFilter(account, activeOnly))
                .filter(this::hasPositiveBalance)
                .mapToDouble(Account::getBalance)
                .sum();

        log.info(
                "Finished calculating ledger balance. branch={}, activeOnly={}, totalBalance={}",
                branch,
                activeOnly,
                totalBalance
        );

        return totalBalance;
    }

    private boolean belongsToBranch(Account account, String branch) {

        if (branch == null || branch.trim().isEmpty()) {
            return false;
        }

        return branch.equals(account.getBranch());
    }

    private boolean matchesActiveFilter(
            Account account,
            boolean activeOnly
    ) {

        if (!activeOnly) {
            return true;
        }

        return ACTIVE_STATUS.equals(account.getStatus());
    }

    private boolean hasPositiveBalance(Account account) {
        return account.getBalance() > 0;
    }
}
```

// Giải thích ngắn gọn mã nguồn

```text
- calculateTotalBalance() thay cho calc() để tên method rõ nghĩa hơn.
- accounts thay cho list, account thay cho a.
- Stream API giúp loại bỏ if-else lồng nhau.
- belongsToBranch() kiểm tra tài khoản có thuộc chi nhánh cần tính không.
- matchesActiveFilter() xử lý điều kiện activeOnly.
- hasPositiveBalance() chỉ giữ tài khoản có số dư dương.
- @Transactional(readOnly = true) phù hợp với thao tác chỉ đọc dữ liệu.
- @Slf4j thay cho System.out hoặc việc không ghi log.
- log.info ghi lại số tài khoản đầu vào và tổng tiền tính được.
```

// Nhận xét cá nhân

Qua bài này, em thấy refactor không chỉ là làm code ngắn hơn mà còn phải làm code rõ nghĩa, dễ test và dễ bảo trì. Việc chia thành 3 vòng prompt giúp AI cải tiến code có kiểm soát: vòng đầu xử lý if-else lồng nhau và tên biến, vòng hai chuyển sang Stream API và tách method, vòng ba bổ sung logging và ngữ cảnh Spring Boot.

Phiên bản cuối cùng dễ đọc hơn rất nhiều so với code ban đầu, đồng thời vẫn giữ nguyên logic nghiệp vụ cũ.