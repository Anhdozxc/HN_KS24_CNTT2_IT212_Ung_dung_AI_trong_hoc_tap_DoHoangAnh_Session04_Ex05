# BÀI TẬP 5: Sáng tạo

## Thiết kế Quy trình và Prompt Kiểm tra Giao dịch đáng ngờ - Fraud Detector

---

## 1. Ý đồ thiết kế quy trình 2 bước

Quy trình được chia thành hai lượt chat để tận dụng AI một cách có kiểm soát:

- **Bước 1 - Sinh mã nguồn:** Yêu cầu AI xây dựng đúng nghiệp vụ phát hiện giao dịch đáng ngờ, xử lý dữ liệu biên và tạo mã Java chạy được.
- **Bước 2 - Kiểm toán hiệu năng:** Đưa lại mã ở Bước 1 cho AI phân tích độ phức tạp. Khi dữ liệu đạt 10.000 giao dịch, yêu cầu tối ưu thuật toán từ cách duyệt lặp `O(N²)` sang gom nhóm theo `cardId`, sắp xếp theo thời gian và chỉ so sánh các giao dịch lân cận, đạt `O(N log N)`.

Cách làm này giúp tách rõ hai mục tiêu: bảo đảm đúng nghiệp vụ trước, sau đó mới tối ưu hiệu năng và kiểm chứng chéo đầu ra.

---

## 2. Prompt sinh mã nguồn - Bước 1

```text
Hãy đóng vai trò là Java Backend Developer cho ứng dụng FinTech tên SmartCheck.

Nhiệm vụ: Hãy tạo mã nguồn Java hoàn chỉnh cho lớp FraudDetector với phương thức:
List<Transaction> detectFraud(List<Transaction> transactions)

Ngữ cảnh nghiệp vụ:
1. Một giao dịch có amountVnd lớn hơn 100_000_000 VND phải bị gắn cờ đáng ngờ.
2. Với cùng một cardId, nếu hai giao dịch liên tiếp theo thời gian diễn ra ở hai location khác nhau trong khoảng thời gian nhỏ hơn 10 phút thì cả hai giao dịch đều bị gắn cờ đáng ngờ.
3. Transaction gồm các thuộc tính: String cardId, long amountVnd, String location, LocalDateTime transactionTime.

Ràng buộc kỹ thuật:
- Sử dụng Java 8 và Java Date Time API, cụ thể là LocalDateTime và Duration.
- Trả về danh sách các Transaction đáng ngờ, không thêm trùng một giao dịch.
- Nếu danh sách transactions là null hoặc rỗng thì trả về danh sách rỗng.
- Nếu phần tử Transaction là null thì bỏ qua phần tử đó.
- Nếu thiếu cardId, location hoặc transactionTime thì không áp dụng quy tắc so sánh vị trí; tuy nhiên vẫn phải kiểm tra quy tắc amountVnd lớn hơn 100_000_000.
- Bảo toàn thứ tự xuất hiện của giao dịch trong kết quả khi có thể.
- Phiên bản đầu tiên có thể dùng cách duyệt lặp để tìm giao dịch kế tiếp cùng cardId nhằm làm rõ logic.

Định dạng đầu ra:
1. Giải thích ngắn gọn cách xử lý.
2. Cung cấp toàn bộ mã Java có thể biên dịch, gồm FraudDetector và Transaction.
3. Nêu độ phức tạp thời gian của giải pháp.
```

---

## 3. Prompt kiểm chứng chéo hiệu năng - Bước 2

```text
Hãy đóng vai trò là Algorithm Performance Auditor và Java Senior Developer.

Dưới đây là mã FraudDetector phiên bản đầu tiên. Hệ thống có thể xử lý tới 10.000 giao dịch. Hãy kiểm toán hiệu năng của mã, chỉ ra chính xác vòng lặp hoặc thao tác gây điểm nghẽn, đồng thời xác định độ phức tạp thời gian hiện tại.

Yêu cầu tối ưu:
1. Giữ nguyên toàn bộ nghiệp vụ phát hiện giao dịch đáng ngờ:
   - amountVnd > 100_000_000;
   - hai giao dịch liên tiếp theo thời gian của cùng cardId, khác location và cách nhau dưới 10 phút thì gắn cờ cả hai.
2. Không dùng duyệt lồng nhau để tìm giao dịch cùng cardId.
3. Gom nhóm giao dịch theo cardId bằng Map, sắp xếp giao dịch trong từng nhóm theo LocalDateTime, sau đó chỉ so sánh hai giao dịch lân cận.
4. Sử dụng Java 8, LocalDateTime và Duration.
5. Xử lý giữ nguyên các trường hợp null, danh sách rỗng, Transaction null và thiếu dữ liệu vị trí.
6. Đưa độ phức tạp tổng thể về O(N log N) trong trường hợp xấu nhất.
7. Trả về danh sách không có giao dịch trùng lặp.

Định dạng đầu ra:
1. Phân tích điểm nghẽn của mã cũ.
2. So sánh độ phức tạp trước và sau tối ưu.
3. Cung cấp mã Java hoàn chỉnh sau tối ưu trong khối code.
4. Giải thích ngắn gọn vì sao chỉ cần so sánh các giao dịch lân cận trong mỗi cardId.

Mã cần kiểm toán:
[DÁN MÃ NGUỒN FRAUDDETECTOR Ở BƯỚC 1 VÀO ĐÂY]
```

---

## 4. Log chat thực tế - Lượt 1: Sinh mã nguồn

### Người dùng

```text
Hãy đóng vai trò là Java Backend Developer cho ứng dụng FinTech tên SmartCheck.

Nhiệm vụ: Hãy tạo mã nguồn Java hoàn chỉnh cho lớp FraudDetector với phương thức:
List<Transaction> detectFraud(List<Transaction> transactions)

Ngữ cảnh nghiệp vụ:
1. Một giao dịch có amountVnd lớn hơn 100_000_000 VND phải bị gắn cờ đáng ngờ.
2. Với cùng một cardId, nếu hai giao dịch liên tiếp theo thời gian diễn ra ở hai location khác nhau trong khoảng thời gian nhỏ hơn 10 phút thì cả hai giao dịch đều bị gắn cờ đáng ngờ.
3. Transaction gồm các thuộc tính: String cardId, long amountVnd, String location, LocalDateTime transactionTime.

Ràng buộc kỹ thuật:
- Sử dụng Java 8 và Java Date Time API, cụ thể là LocalDateTime và Duration.
- Trả về danh sách các Transaction đáng ngờ, không thêm trùng một giao dịch.
- Nếu danh sách transactions là null hoặc rỗng thì trả về danh sách rỗng.
- Nếu phần tử Transaction là null thì bỏ qua phần tử đó.
- Nếu thiếu cardId, location hoặc transactionTime thì không áp dụng quy tắc so sánh vị trí; tuy nhiên vẫn phải kiểm tra quy tắc amountVnd lớn hơn 100_000_000.
- Bảo toàn thứ tự xuất hiện của giao dịch trong kết quả khi có thể.
- Phiên bản đầu tiên có thể dùng cách duyệt lặp để tìm giao dịch kế tiếp cùng cardId nhằm làm rõ logic.

Định dạng đầu ra:
1. Giải thích ngắn gọn cách xử lý.
2. Cung cấp toàn bộ mã Java có thể biên dịch, gồm FraudDetector và Transaction.
3. Nêu độ phức tạp thời gian của giải pháp.
```

### Trợ lý AI

Phiên bản đầu tiên kiểm tra giao dịch giá trị lớn bằng một vòng lặp. Sau đó, chương trình sắp xếp các giao dịch có đủ dữ liệu thời gian theo thời gian thực hiện. Với mỗi giao dịch, chương trình duyệt tiếp danh sách để tìm giao dịch kế tiếp có cùng `cardId`; vì vậy, phần so sánh vị trí có vòng lặp lồng nhau.

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class FraudDetector {
    private static final long HIGH_VALUE_LIMIT = 100_000_000L;
    private static final Duration LOCATION_TIME_LIMIT = Duration.ofMinutes(10);

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return Collections.emptyList();
        }

        Set<Transaction> suspiciousTransactions = new LinkedHashSet<Transaction>();

        // Kiem tra giao dich co gia tri lon
        for (Transaction transaction : transactions) {
            if (transaction != null && transaction.getAmountVnd() > HIGH_VALUE_LIMIT) {
                suspiciousTransactions.add(transaction);
            }
        }

        // Chi dua cac giao dich du du lieu vao so sanh vi tri
        List<Transaction> validTransactions = new ArrayList<Transaction>();
        for (Transaction transaction : transactions) {
            if (hasRequiredLocationData(transaction)) {
                validTransactions.add(transaction);
            }
        }

        Collections.sort(validTransactions, new Comparator<Transaction>() {
            @Override
            public int compare(Transaction first, Transaction second) {
                return first.getTransactionTime().compareTo(second.getTransactionTime());
            }
        });

        // Tim giao dich ke tiep cua cung mot the bang duyet long nhau
        for (int i = 0; i < validTransactions.size(); i++) {
            Transaction current = validTransactions.get(i);

            for (int j = i + 1; j < validTransactions.size(); j++) {
                Transaction next = validTransactions.get(j);

                if (current.getCardId().equals(next.getCardId())) {
                    Duration duration = Duration.between(
                            current.getTransactionTime(),
                            next.getTransactionTime()
                    );

                    boolean differentLocation = !current.getLocation()
                            .equalsIgnoreCase(next.getLocation());

                    if (differentLocation
                            && duration.compareTo(LOCATION_TIME_LIMIT) < 0) {
                        suspiciousTransactions.add(current);
                        suspiciousTransactions.add(next);
                    }

                    // Day la giao dich ke tiep theo thoi gian cua cung cardId
                    break;
                }
            }
        }

        return new ArrayList<Transaction>(suspiciousTransactions);
    }

    private boolean hasRequiredLocationData(Transaction transaction) {
        return transaction != null
                && hasText(transaction.getCardId())
                && hasText(transaction.getLocation())
                && transaction.getTransactionTime() != null;
    }

    private boolean hasText(String value) {
        return value != null && !value.trim().isEmpty();
    }
}

class Transaction {
    private final String cardId;
    private final long amountVnd;
    private final String location;
    private final LocalDateTime transactionTime;

    public Transaction(
            String cardId,
            long amountVnd,
            String location,
            LocalDateTime transactionTime
    ) {
        this.cardId = cardId;
        this.amountVnd = amountVnd;
        this.location = location;
        this.transactionTime = transactionTime;
    }

    public String getCardId() {
        return cardId;
    }

    public long getAmountVnd() {
        return amountVnd;
    }

    public String getLocation() {
        return location;
    }

    public LocalDateTime getTransactionTime() {
        return transactionTime;
    }
}
```

Độ phức tạp thời gian của phiên bản này là `O(N²)` trong trường hợp xấu nhất do với mỗi giao dịch có thể phải duyệt phần còn lại của danh sách để tìm giao dịch kế tiếp cùng `cardId`. Việc sắp xếp có độ phức tạp `O(N log N)` nhưng bị chi phối bởi phần duyệt lồng nhau `O(N²)`.

---

## 5. Log chat thực tế - Lượt 2: Kiểm toán và tối ưu hiệu năng

### Người dùng

```text
Hãy đóng vai trò là Algorithm Performance Auditor và Java Senior Developer.

Dưới đây là mã FraudDetector phiên bản đầu tiên. Hệ thống có thể xử lý tới 10.000 giao dịch. Hãy kiểm toán hiệu năng của mã, chỉ ra chính xác vòng lặp hoặc thao tác gây điểm nghẽn, đồng thời xác định độ phức tạp thời gian hiện tại.

Yêu cầu tối ưu:
1. Giữ nguyên toàn bộ nghiệp vụ phát hiện giao dịch đáng ngờ:
   - amountVnd > 100_000_000;
   - hai giao dịch liên tiếp theo thời gian của cùng cardId, khác location và cách nhau dưới 10 phút thì gắn cờ cả hai.
2. Không dùng duyệt lồng nhau để tìm giao dịch cùng cardId.
3. Gom nhóm giao dịch theo cardId bằng Map, sắp xếp giao dịch trong từng nhóm theo LocalDateTime, sau đó chỉ so sánh hai giao dịch lân cận.
4. Sử dụng Java 8, LocalDateTime và Duration.
5. Xử lý giữ nguyên các trường hợp null, danh sách rỗng, Transaction null và thiếu dữ liệu vị trí.
6. Đưa độ phức tạp tổng thể về O(N log N) trong trường hợp xấu nhất.
7. Trả về danh sách không có giao dịch trùng lặp.

Định dạng đầu ra:
1. Phân tích điểm nghẽn của mã cũ.
2. So sánh độ phức tạp trước và sau tối ưu.
3. Cung cấp mã Java hoàn chỉnh sau tối ưu trong khối code.
4. Giải thích ngắn gọn vì sao chỉ cần so sánh các giao dịch lân cận trong mỗi cardId.

Mã cần kiểm toán:

import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class FraudDetector {
    private static final long HIGH_VALUE_LIMIT = 100_000_000L;
    private static final Duration LOCATION_TIME_LIMIT = Duration.ofMinutes(10);

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return Collections.emptyList();
        }

        Set<Transaction> suspiciousTransactions = new LinkedHashSet<Transaction>();

        for (Transaction transaction : transactions) {
            if (transaction != null && transaction.getAmountVnd() > HIGH_VALUE_LIMIT) {
                suspiciousTransactions.add(transaction);
            }
        }

        List<Transaction> validTransactions = new ArrayList<Transaction>();
        for (Transaction transaction : transactions) {
            if (hasRequiredLocationData(transaction)) {
                validTransactions.add(transaction);
            }
        }

        Collections.sort(validTransactions, new Comparator<Transaction>() {
            @Override
            public int compare(Transaction first, Transaction second) {
                return first.getTransactionTime().compareTo(second.getTransactionTime());
            }
        });

        for (int i = 0; i < validTransactions.size(); i++) {
            Transaction current = validTransactions.get(i);

            for (int j = i + 1; j < validTransactions.size(); j++) {
                Transaction next = validTransactions.get(j);

                if (current.getCardId().equals(next.getCardId())) {
                    Duration duration = Duration.between(
                            current.getTransactionTime(),
                            next.getTransactionTime()
                    );

                    boolean differentLocation = !current.getLocation()
                            .equalsIgnoreCase(next.getLocation());

                    if (differentLocation
                            && duration.compareTo(LOCATION_TIME_LIMIT) < 0) {
                        suspiciousTransactions.add(current);
                        suspiciousTransactions.add(next);
                    }

                    break;
                }
            }
        }

        return new ArrayList<Transaction>(suspiciousTransactions);
    }

    private boolean hasRequiredLocationData(Transaction transaction) {
        return transaction != null
                && hasText(transaction.getCardId())
                && hasText(transaction.getLocation())
                && transaction.getTransactionTime() != null;
    }

    private boolean hasText(String value) {
        return value != null && !value.trim().isEmpty();
    }
}
```

### Trợ lý AI

**Phân tích điểm nghẽn**

Điểm nghẽn nằm ở hai vòng lặp lồng nhau dùng để tìm giao dịch tiếp theo có cùng `cardId`:

```java
for (int i = 0; i < validTransactions.size(); i++) {
    for (int j = i + 1; j < validTransactions.size(); j++) {
        // Tim giao dich cung cardId
    }
}
```

Trong trường hợp nhiều giao dịch có `cardId` khác nhau, với mỗi phần tử `i`, vòng lặp `j` có thể phải duyệt gần hết phần còn lại. Do đó, độ phức tạp của phần này là `O(N²)`. Với 10.000 giao dịch, số lần so sánh có thể lên đến hàng chục triệu lần, làm tăng thời gian phản hồi của chức năng kiểm tra gian lận.

**Hướng tối ưu**

- Gom các giao dịch hợp lệ theo `cardId` bằng `Map<String, List<Transaction>>`.
- Sắp xếp giao dịch của từng thẻ theo `transactionTime`.
- Trong mỗi nhóm thẻ, chỉ so sánh giao dịch hiện tại với giao dịch ngay trước đó.

Sau khi đã sắp xếp theo thời gian, giao dịch ngay trước là giao dịch liên tiếp theo thời gian của cùng thẻ. Vì vậy không cần so sánh mọi cặp giao dịch. Tổng thời gian là `O(N)` để gom nhóm, cộng `O(N log N)` cho việc sắp xếp; trong trường hợp xấu nhất là `O(N log N)`.

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.HashMap;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

public class FraudDetector {
    private static final long HIGH_VALUE_LIMIT = 100_000_000L;
    private static final Duration LOCATION_TIME_LIMIT = Duration.ofMinutes(10);

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return Collections.emptyList();
        }

        Set<Transaction> suspiciousTransactions = new LinkedHashSet<Transaction>();
        Map<String, List<Transaction>> transactionsByCard =
                new HashMap<String, List<Transaction>>();

        for (Transaction transaction : transactions) {
            if (transaction == null) {
                continue;
            }

            // Kiem tra giao dich co gia tri lon
            if (transaction.getAmountVnd() > HIGH_VALUE_LIMIT) {
                suspiciousTransactions.add(transaction);
            }

            // Chi gom nhom giao dich du du lieu de kiem tra vi tri
            if (hasRequiredLocationData(transaction)) {
                List<Transaction> cardTransactions =
                        transactionsByCard.get(transaction.getCardId());

                if (cardTransactions == null) {
                    cardTransactions = new ArrayList<Transaction>();
                    transactionsByCard.put(transaction.getCardId(), cardTransactions);
                }

                cardTransactions.add(transaction);
            }
        }

        for (List<Transaction> cardTransactions : transactionsByCard.values()) {
            Collections.sort(cardTransactions, new Comparator<Transaction>() {
                @Override
                public int compare(Transaction first, Transaction second) {
                    return first.getTransactionTime()
                            .compareTo(second.getTransactionTime());
                }
            });

            for (int i = 1; i < cardTransactions.size(); i++) {
                Transaction previous = cardTransactions.get(i - 1);
                Transaction current = cardTransactions.get(i);

                Duration duration = Duration.between(
                        previous.getTransactionTime(),
                        current.getTransactionTime()
                );

                boolean differentLocation = !previous.getLocation()
                        .equalsIgnoreCase(current.getLocation());

                if (differentLocation
                        && duration.compareTo(LOCATION_TIME_LIMIT) < 0) {
                    suspiciousTransactions.add(previous);
                    suspiciousTransactions.add(current);
                }
            }
        }

        return new ArrayList<Transaction>(suspiciousTransactions);
    }

    private boolean hasRequiredLocationData(Transaction transaction) {
        return transaction != null
                && hasText(transaction.getCardId())
                && hasText(transaction.getLocation())
                && transaction.getTransactionTime() != null;
    }

    private boolean hasText(String value) {
        return value != null && !value.trim().isEmpty();
    }
}

class Transaction {
    private final String cardId;
    private final long amountVnd;
    private final String location;
    private final LocalDateTime transactionTime;

    public Transaction(
            String cardId,
            long amountVnd,
            String location,
            LocalDateTime transactionTime
    ) {
        this.cardId = cardId;
        this.amountVnd = amountVnd;
        this.location = location;
        this.transactionTime = transactionTime;
    }

    public String getCardId() {
        return cardId;
    }

    public long getAmountVnd() {
        return amountVnd;
    }

    public String getLocation() {
        return location;
    }

    public LocalDateTime getTransactionTime() {
        return transactionTime;
    }
}
```

---

## 6. Kết quả kiểm chứng theo nghiệp vụ

Ví dụ danh sách giao dịch:

- `T1`: cardId = `CARD-01`, amountVnd = `2_000_000`, location = `Hanoi`, time = `2026-06-22T10:00`.
- `T2`: cardId = `CARD-01`, amountVnd = `3_000_000`, location = `Saigon`, time = `2026-06-22T10:07`.
- `T3`: cardId = `CARD-02`, amountVnd = `150_000_000`, location = `Hanoi`, time = `2026-06-22T11:00`.
- `T4`: cardId = `CARD-03`, amountVnd = `5_000_000`, location = rỗng, time = `2026-06-22T12:00`.

Kết quả mong đợi:

- `T1` và `T2` bị gắn cờ vì cùng thẻ, khác vị trí và chỉ cách nhau 7 phút.
- `T3` bị gắn cờ vì giá trị lớn hơn 100.000.000 VND.
- `T4` không áp dụng quy tắc vị trí do thiếu location; giao dịch này chỉ bị gắn cờ nếu vượt ngưỡng giá trị.

---

## 7. Kết luận

Bước 1 giúp AI sinh mã đúng yêu cầu nghiệp vụ và xử lý dữ liệu biên. Bước 2 dùng Prompt lặp để kiểm chứng chéo điểm nghẽn của mã ban đầu, thay thế cách duyệt lồng nhau `O(N²)` bằng gom nhóm theo `cardId`, sắp xếp theo thời gian và so sánh giao dịch lân cận. Giải pháp cuối cùng có độ phức tạp thời gian `O(N log N)` trong trường hợp xấu nhất, phù hợp hơn khi hệ thống phải xử lý 10.000 giao dịch.
