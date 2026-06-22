# BÀI 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

## 1. Đáp án lựa chọn

**Đáp án tối ưu: B**

---

# 2. Vì sao phương án B là prompt tối ưu nhất?

Phương án **B** là lựa chọn tốt nhất vì nó không chỉ yêu cầu AI **viết code**, mà còn buộc AI **suy luận từng bước trước khi sinh mã nguồn**. Với một bài toán nhiều tầng tính toán như **thuế thu nhập cá nhân lũy tiến**, đây là điểm cực kỳ quan trọng để tránh lỗi:

* tính sai **thu nhập chịu thuế** sau giảm trừ;
* tính sai **ranh giới giữa các bậc thuế**;
* tính sai do **số thực / làm tròn tiền tệ**;
* nhầm lẫn giữa **thu nhập tổng**, **thu nhập tính thuế**, và **thuế phải nộp**.

Nói cách khác, phương án B vừa đúng tinh thần **Chain-of-thought Prompting**, vừa có cấu trúc prompt đầy đủ và rõ ràng để AI đi đúng hướng.

---

# 3. Phân tích phương án B theo nguyên tắc Chain-of-thought (CoT)

## 3.1. CoT giúp AI không “nhảy cóc” vào code quá sớm

Nếu chỉ bảo AI “viết hàm tính thuế”, AI rất dễ nhảy thẳng vào code và phát sinh các lỗi logic như:

* trừ giảm trừ sai thứ tự;
* áp dụng thuế suất toàn phần thay vì **lũy tiến từng phần**;
* tính sai khoảng biên như **đúng 5 triệu**, **đúng 10 triệu**, **đúng 18 triệu**;
* dùng `double` khiến tiền bị sai số.

Phương án B khắc phục điều đó bằng cách yêu cầu AI **không viết code ngay**, mà phải phân tích lần lượt:

1. **Xác định thu nhập tính thuế** sau khi trừ:

   * giảm trừ bản thân: **11 triệu**
   * giảm trừ người phụ thuộc: **4.4 triệu/người**
   * bảo hiểm bắt buộc: **10.5% tổng thu nhập**

2. **Liệt kê công thức tính thuế cho từng bậc riêng lẻ**

3. **Dry-run bằng ví dụ cụ thể**

   * Tổng thu nhập: **30 triệu**
   * 1 người phụ thuộc
   * Không bảo hiểm

4. **Sau cùng mới sinh mã Java**

Cách làm này ép AI phải “giải bài bằng tư duy” trước khi “viết bài bằng code”, nên xác suất sinh ra thuật toán đúng sẽ cao hơn rất nhiều.

---

## 3.2. CoT đặc biệt phù hợp với bài toán thuế lũy tiến

Bài toán thuế TNCN lũy tiến không phải phép tính 1 công thức đơn giản. Nó có nhiều bước phụ thuộc nhau:

* **Bước 1:** Tính bảo hiểm bắt buộc
* **Bước 2:** Tính tổng giảm trừ gia cảnh
* **Bước 3:** Tính thu nhập tính thuế
* **Bước 4:** Nếu thu nhập tính thuế <= 0 thì thuế = 0
* **Bước 5:** Nếu > 0 thì chia theo từng bậc thuế và tính lũy tiến từng phần

Nếu không có CoT, AI rất dễ làm sai ở **bước chuyển từ “thu nhập tính thuế” sang “thuế lũy tiến”**.
Phương án B giải quyết đúng vấn đề này bằng việc yêu cầu **phân tích từng bước trước khi code**.

---

# 4. Phân tích phương án B theo cấu trúc 5 thành phần Prompt

## 4.1. Vai trò (Role)

Phương án B mở đầu bằng:

> **“Hãy đóng vai trò là một Java Developer chuyên nghiệp kiêm chuyên gia tài chính.”**

Đây là một vai trò rất phù hợp vì bài toán có **2 lớp chuyên môn**:

* **Java Developer** → để thiết kế class, phương thức, kiểu dữ liệu, cấu trúc code.
* **Chuyên gia tài chính** → để hiểu bản chất tính **thuế lũy tiến**, giảm trừ, bảo hiểm, ranh giới bậc thuế.

Vai trò này giúp AI không chỉ “biết Java”, mà còn hiểu **logic nghiệp vụ tài chính** phía sau bài toán.

---

## 4.2. Mục tiêu (Goal)

Mục tiêu trong prompt B rất rõ:

> Viết một class Java tính **thuế thu nhập cá nhân lũy tiến** dựa trên **thu nhập chịu thuế**.

Mục tiêu này tốt hơn nhiều so với kiểu “viết hàm tính thuế” vì nó chỉ rõ:

* loại thuế: **TNCN**
* cách tính: **lũy tiến**
* cơ sở tính: **thu nhập tính thuế / thu nhập chịu thuế**

Điều này làm giảm nguy cơ AI hiểu sai bài toán thành “tính thuế theo một mức phần trăm cố định”.

---

## 4.3. Ngữ cảnh (Context)

Phương án B cung cấp ngữ cảnh rất đầy đủ:

* giảm trừ bản thân: **11 triệu**
* giảm trừ người phụ thuộc: **4.4 triệu/người**
* bảo hiểm bắt buộc: **10.5% tổng thu nhập**
* 7 bậc thuế và mức thuế suất tương ứng

Đây là phần cực kỳ quan trọng vì bài toán thuế không thể giải đúng nếu thiếu:

* **dữ liệu đầu vào của nghiệp vụ**
* **bảng thuế suất và các ngưỡng bậc**

Ngữ cảnh đầy đủ giúp AI không phải “tự đoán” quy tắc.

---

## 4.4. Ràng buộc (Constraints)

Phương án B có ràng buộc rất mạnh và rất đúng trọng tâm:

### a) Dùng **Java 17**

Điều này giúp AI thống nhất cú pháp, phong cách code và API hiện đại.

### b) Dùng **BigDecimal**

Đây là ràng buộc cực kỳ quan trọng.
Nếu AI dùng `double`, các phép tính tiền tệ như:

* 30,000,000 × 10.5%
* cộng/trừ nhiều bậc thuế
* làm tròn 2 chữ số

rất dễ bị sai số nhị phân. `BigDecimal` giúp:

* tính tiền chính xác hơn;
* kiểm soát làm tròn;
* phù hợp với nghiệp vụ tài chính.

### c) Bắt buộc suy luận trước khi code

Phần:

1. Phân tích thu nhập tính thuế
2. Liệt kê công thức từng bậc
3. Dry-run ví dụ cụ thể
4. Cuối cùng mới sinh code

chính là phần “xương sống” của CoT. Nó khiến prompt B mạnh hơn hẳn A và C.

---

## 4.5. Định dạng đầu ra (Output Format)

Phương án B không chỉ yêu cầu “viết code”, mà còn yêu cầu đầu ra có thứ tự rõ ràng:

1. Phân tích thu nhập tính thuế
2. Liệt kê công thức từng bậc
3. Dry-run ví dụ
4. Mã Java hoàn chỉnh

Định dạng này giúp:

* dễ kiểm tra AI có hiểu bài hay không;
* dễ phát hiện lỗi logic trước khi nhìn vào code;
* đầu ra có thể dùng làm tài liệu giải thích nghiệp vụ chứ không chỉ là mã nguồn.

---

# 5. Vì sao phương án B giúp tránh lỗi làm tròn và lỗi ranh giới bậc thuế?

## 5.1. Tránh lỗi làm tròn

B yêu cầu dùng **BigDecimal**. Đây là cách phù hợp nhất cho tiền tệ vì:

* tránh sai số của `double`;
* dễ dùng `setScale(...)` và `RoundingMode`;
* ổn định khi nhân phần trăm và cộng dồn qua nhiều bậc.

Ví dụ:

* `30000000 * 10.5%`
* `4400000 * số người phụ thuộc`
* cộng dồn thuế nhiều bậc

nếu dùng `double` có thể xuất hiện số kiểu:

* `3149999.999999`
* `3150000.0000004`

Điều này không mong muốn trong nghiệp vụ tài chính.

---

## 5.2. Tránh lỗi ranh giới bậc thuế

Bài toán thuế lũy tiến rất dễ sai ở các ngưỡng như:

* đúng **5 triệu**
* đúng **10 triệu**
* đúng **18 triệu**
* đúng **32 triệu**
* đúng **52 triệu**
* đúng **80 triệu**

Phương án B yêu cầu AI **liệt kê công thức cho từng bậc riêng lẻ** và **dry-run ví dụ**, nên AI phải làm rõ:

* phần nào thuộc bậc 1
* phần nào thuộc bậc 2
* chỉ phần vượt ngưỡng mới bị tính theo bậc sau

Nhờ đó giảm nguy cơ AI áp sai kiểu:

> “thu nhập thuộc bậc 3 thì lấy toàn bộ thu nhập nhân 15%”

thay vì:

> “5 triệu đầu × 5%, 5 triệu tiếp theo × 10%, phần còn lại × 15%”.

---

# 6. Phân tích lý do loại trừ phương án A

## 6.1. Phương án A quá ngắn và mơ hồ

Phương án A:

> **"Hãy viết hàm Java tính thuế thu nhập cá nhân lũy tiến theo biểu thuế Việt Nam hiện hành. Hãy tối ưu nhất."**

Nhược điểm lớn nhất là **quá chung chung**. Nó thiếu gần như toàn bộ các yếu tố quan trọng:

* không có ví dụ đầu vào;
* không có quy trình suy luận từng bước;
* không ràng buộc kiểu dữ liệu;
* không nêu rõ các mức giảm trừ;
* không yêu cầu dry-run;
* không kiểm soát cách AI xử lý ranh giới bậc thuế.

---

## 6.2. “Biểu thuế Việt Nam hiện hành” là một cụm dễ gây nhập nhằng

Ngay cả khi bỏ qua yếu tố cập nhật pháp luật, câu này vẫn nguy hiểm vì AI có thể:

* tự suy đoán biểu thuế khác;
* hiểu sai về mức giảm trừ;
* trộn lẫn giữa **thu nhập chịu thuế** và **thu nhập tính thuế**.

Trong khi đề bài đã cho một bộ quy tắc cụ thể, prompt A lại không ép AI bám vào bộ quy tắc đó.

---

## 6.3. Không có CoT nên dễ sinh code sai logic

Prompt A yêu cầu “viết hàm” ngay lập tức.
AI có thể trả ra một đoạn code trông hợp lý nhưng tiềm ẩn lỗi như:

* dùng `double`;
* quên trừ bảo hiểm trước khi tính thuế;
* áp dụng thuế suất sai toàn phần;
* xử lý sai case thu nhập tính thuế âm;
* sai ở mốc biên.

Tức là A có thể tạo ra code “chạy được” nhưng **không đảm bảo đúng nghiệp vụ**.

---

# 7. Phân tích lý do loại trừ phương án C

## 7.1. Phương án C tối ưu sai trọng tâm

Phương án C:

> **"Hãy đóng vai trò Senior Developer. Hãy viết một class Java tính thuế TNCN lũy tiến sử dụng Java Stream API song song để tính toán cực nhanh các bậc thuế lũy tiến nhằm tối ưu hiệu năng."**

Bài toán ở đây **không phải bài toán hiệu năng lớn**, mà là bài toán **đúng nghiệp vụ và đúng số học tài chính**.
Số lượng bậc thuế chỉ có **7 bậc**. Tối ưu bằng **parallel stream** gần như không đem lại lợi ích thực tế, thậm chí còn làm bài toán phức tạp hơn.

---

## 7.2. Stream song song không giải quyết vấn đề cốt lõi

Thứ cần tối ưu ở đây là:

* tính đúng thu nhập tính thuế;
* tính đúng từng phần theo bậc;
* tránh sai số làm tròn;
* xử lý đúng ngưỡng biên.

`parallelStream()` không giúp giải quyết bất kỳ vấn đề nào trong số đó.

Ngược lại, nó có thể khiến AI tập trung sai hướng:

* cố “nhồi” logic vào stream cho ngắn gọn;
* làm code khó đọc hơn;
* dễ phát sinh bug khi tính lũy tiến tuần tự theo từng bậc.

---

## 7.3. Có nguy cơ làm giảm tính minh bạch của thuật toán

Tính thuế lũy tiến là loại logic cần **rõ ràng, dễ audit, dễ kiểm tra bằng tay**.
Nếu AI cố viết bằng stream song song, code có thể:

* ngắn hơn nhưng khó hiểu hơn;
* khó debug hơn;
* khó đối chiếu với công thức thuế thực tế hơn.

Trong hệ thống HR / Payroll, **tính đúng và dễ kiểm toán** quan trọng hơn rất nhiều so với “trông hiện đại”.

---

# 8. Kết luận lựa chọn

## Tóm lại, phương án B tối ưu nhất vì:

* có **vai trò** rõ ràng;
* có **mục tiêu** cụ thể;
* có **ngữ cảnh nghiệp vụ đầy đủ**;
* có **ràng buộc kỹ thuật mạnh** (`Java 17`, `BigDecimal`);
* có **định dạng đầu ra rõ ràng**;
* đặc biệt có **Chain-of-thought** buộc AI phân tích từng bước, dry-run trước rồi mới code.

Với một bài toán nghiệp vụ tài chính có nhiều bước như tính thuế TNCN lũy tiến, đây là phương án giúp giảm thiểu lỗi logic tốt nhất.

---

# 9. Mã nguồn Java hoàn chỉnh tính thuế TNCN do AI sinh ra dựa trên prompt tối ưu đã chọn

## 9.1. Giả định áp dụng đúng theo đề bài

* Giảm trừ bản thân: **11,000,000 VND**
* Giảm trừ người phụ thuộc: **4,400,000 VND/người**
* Bảo hiểm bắt buộc: **10.5% tổng thu nhập**
* Thu nhập tính thuế = **Tổng thu nhập - bảo hiểm - giảm trừ bản thân - giảm trừ người phụ thuộc**
* Nếu thu nhập tính thuế <= 0 → thuế = 0
* Áp dụng biểu thuế lũy tiến từng phần theo 7 bậc trong đề

---

## 9.2. Mã nguồn Java

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Objects;

public class PersonalIncomeTaxCalculator {

    private static final BigDecimal PERSONAL_DEDUCTION = new BigDecimal("11000000");
    private static final BigDecimal DEPENDENT_DEDUCTION = new BigDecimal("4400000");
    private static final BigDecimal INSURANCE_RATE = new BigDecimal("0.105");

    private static final BigDecimal FIVE_MILLION = new BigDecimal("5000000");
    private static final BigDecimal TEN_MILLION = new BigDecimal("10000000");
    private static final BigDecimal EIGHTEEN_MILLION = new BigDecimal("18000000");
    private static final BigDecimal THIRTY_TWO_MILLION = new BigDecimal("32000000");
    private static final BigDecimal FIFTY_TWO_MILLION = new BigDecimal("52000000");
    private static final BigDecimal EIGHTY_MILLION = new BigDecimal("80000000");
    private static final BigDecimal ZERO = BigDecimal.ZERO;

    public BigDecimal calculateTax(BigDecimal grossIncome, int dependentCount, boolean hasInsurance) {
        validateInput(grossIncome, dependentCount);

        BigDecimal insurance = calculateInsurance(grossIncome, hasInsurance);
        BigDecimal taxableIncome = calculateTaxableIncome(grossIncome, dependentCount, insurance);

        if (taxableIncome.compareTo(ZERO) <= 0) {
            return ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        return calculateProgressiveTax(taxableIncome).setScale(2, RoundingMode.HALF_UP);
    }

    public BigDecimal calculateInsurance(BigDecimal grossIncome, boolean hasInsurance) {
        Objects.requireNonNull(grossIncome, "grossIncome must not be null");

        if (!hasInsurance) {
            return ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        return grossIncome.multiply(INSURANCE_RATE).setScale(2, RoundingMode.HALF_UP);
    }

    public BigDecimal calculateTaxableIncome(BigDecimal grossIncome, int dependentCount, BigDecimal insurance) {
        validateInput(grossIncome, dependentCount);
        Objects.requireNonNull(insurance, "insurance must not be null");

        BigDecimal dependentDeduction = DEPENDENT_DEDUCTION.multiply(BigDecimal.valueOf(dependentCount));

        BigDecimal taxableIncome = grossIncome
                .subtract(insurance)
                .subtract(PERSONAL_DEDUCTION)
                .subtract(dependentDeduction);

        return taxableIncome.max(ZERO).setScale(2, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateProgressiveTax(BigDecimal taxableIncome) {
        BigDecimal tax = ZERO;

        // Bậc 1: Đến 5 triệu -> 5%
        tax = tax.add(calculateTaxForRange(
                taxableIncome,
                ZERO,
                FIVE_MILLION,
                new BigDecimal("0.05")
        ));

        // Bậc 2: Trên 5 đến 10 triệu -> 10%
        tax = tax.add(calculateTaxForRange(
                taxableIncome,
                FIVE_MILLION,
                TEN_MILLION,
                new BigDecimal("0.10")
        ));

        // Bậc 3: Trên 10 đến 18 triệu -> 15%
        tax = tax.add(calculateTaxForRange(
                taxableIncome,
                TEN_MILLION,
                EIGHTEEN_MILLION,
                new BigDecimal("0.15")
        ));

        // Bậc 4: Trên 18 đến 32 triệu -> 20%
        tax = tax.add(calculateTaxForRange(
                taxableIncome,
                EIGHTEEN_MILLION,
                THIRTY_TWO_MILLION,
                new BigDecimal("0.20")
        ));

        // Bậc 5: Trên 32 đến 52 triệu -> 25%
        tax = tax.add(calculateTaxForRange(
                taxableIncome,
                THIRTY_TWO_MILLION,
                FIFTY_TWO_MILLION,
                new BigDecimal("0.25")
        ));

        // Bậc 6: Trên 52 đến 80 triệu -> 30%
        tax = tax.add(calculateTaxForRange(
                taxableIncome,
                FIFTY_TWO_MILLION,
                EIGHTY_MILLION,
                new BigDecimal("0.30")
        ));

        // Bậc 7: Trên 80 triệu -> 35%
        if (taxableIncome.compareTo(EIGHTY_MILLION) > 0) {
            BigDecimal taxablePart = taxableIncome.subtract(EIGHTY_MILLION);
            tax = tax.add(taxablePart.multiply(new BigDecimal("0.35")));
        }

        return tax;
    }

    private BigDecimal calculateTaxForRange(BigDecimal taxableIncome,
                                            BigDecimal lowerBound,
                                            BigDecimal upperBound,
                                            BigDecimal rate) {
        if (taxableIncome.compareTo(lowerBound) <= 0) {
            return ZERO;
        }

        BigDecimal taxablePart = taxableIncome.min(upperBound).subtract(lowerBound);
        return taxablePart.multiply(rate);
    }

    private void validateInput(BigDecimal grossIncome, int dependentCount) {
        Objects.requireNonNull(grossIncome, "grossIncome must not be null");

        if (grossIncome.compareTo(ZERO) < 0) {
            throw new IllegalArgumentException("Gross income must not be negative.");
        }

        if (dependentCount < 0) {
            throw new IllegalArgumentException("Dependent count must not be negative.");
        }
    }

    public static void main(String[] args) {
        PersonalIncomeTaxCalculator calculator = new PersonalIncomeTaxCalculator();

        BigDecimal grossIncome = new BigDecimal("30000000");
        int dependentCount = 1;
        boolean hasInsurance = false;

        BigDecimal tax = calculator.calculateTax(grossIncome, dependentCount, hasInsurance);

        System.out.println("Gross income: " + grossIncome);
        System.out.println("Tax payable: " + tax + " VND");
    }
}
```

---

# 10. Dry-run nhanh với ví dụ trong đề

## Input

* Tổng thu nhập: **30,000,000**
* Người phụ thuộc: **1**
* Không bảo hiểm

## Bước 1: Tính giảm trừ

* Giảm trừ bản thân = **11,000,000**
* Giảm trừ người phụ thuộc = **4,400,000**
* Bảo hiểm = **0**

Tổng giảm trừ:

```text
11,000,000 + 4,400,000 = 15,400,000
```

## Bước 2: Tính thu nhập tính thuế

```text
30,000,000 - 15,400,000 = 14,600,000
```

## Bước 3: Tính thuế lũy tiến

* 5,000,000 đầu tiên × 5% = **250,000**
* 5,000,000 tiếp theo × 10% = **500,000**
* 4,600,000 còn lại × 15% = **690,000**

Tổng thuế:

```text
250,000 + 500,000 + 690,000 = 1,440,000 VND
```

---

# 11. Kết luận cuối cùng

**Phương án B** là prompt tối ưu nhất vì nó:

* mô tả **đúng vai trò**,
* nêu **đúng mục tiêu**,
* cung cấp **đủ ngữ cảnh nghiệp vụ**,
* đặt **ràng buộc kỹ thuật quan trọng** như `BigDecimal`,
* và đặc biệt áp dụng **Chain-of-thought** bằng cách buộc AI:

  1. phân tích thu nhập tính thuế,
  2. tách công thức từng bậc,
  3. dry-run bằng ví dụ,
  4. rồi mới viết mã Java.

Trong bài toán tài chính như tính **thuế TNCN lũy tiến**, đây là cách tiếp cận an toàn và chính xác nhất để hạn chế lỗi logic, lỗi làm tròn và lỗi ranh giới bậc thuế.
