# BT03: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

## Prompt mới do tôi thiết kế

> "Tôi có hàm `calculateVAT(double amount)` tính thuế VAT 10% cho hóa đơn. Tuy nhiên tôi phát hiện một rủi ro nghiệp vụ: khi `amount` là số âm hoặc bằng 0, việc tính thuế là vô nghĩa hoặc sai logic. Hãy kiểm tra đoạn code Java bên dưới, xác định lỗi logic liên quan đến `amount <= 0`, và sửa lại code để chặn trường hợp này (ví dụ: ném ngoại lệ `IllegalArgumentException` với thông báo phù hợp). Chỉ sửa đúng phần liên quan, không thay đổi logic tính thuế VAT 10%."

---

## Code Java đã được AI sửa đổi

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Số tiền hóa đơn phải lớn hơn 0. Giá trị nhận được: " + amount
            );
        }
        return amount * 0.1;
    }

}
```

### Giải thích thay đổi

| Vấn đề | Mô tả |
|--------|-------|
| **Lỗi gốc** | Hàm `calculateVAT` không kiểm tra giá trị đầu vào, dẫn đến việc tính thuế VAT cho số âm hoặc số 0 – vô nghĩa về mặt nghiệp vụ. |
| **Cách sửa** | Thêm khối `if (amount <= 0)` để kiểm tra đầu vào trước khi tính thuế. Nếu `amount` không hợp lệ, ném `IllegalArgumentException` kèm thông báo rõ ràng, giúp ngăn chặn lỗi logic ngay từ sớm (fail-fast). |
| **Logic VAT 10%** | Giữ nguyên công thức `amount * 0.1` cho các trường hợp `amount > 0`. |

### Bài học

> Prompt cần **chỉ rõ bối cảnh rủi ro** và **yêu cầu cụ thể cách xử lý**. Prompt mơ hồ như "Code này có lỗi không?" khiến AI chỉ kiểm tra lỗi cú pháp, bỏ qua lỗi logic nghiệp vụ.
