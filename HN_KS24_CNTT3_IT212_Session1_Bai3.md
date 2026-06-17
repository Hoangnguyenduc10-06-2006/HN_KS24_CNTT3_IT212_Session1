Prompt mới do tôi thiết kế:
Tôi có hàm calculateVAT() trong Java dùng để tính thuế VAT 10% cho hóa đơn sản phẩm. 
Hàm hiện tại chỉ đơn giản là: return amount * 0.1;

Tuy nhiên, tôi phát hiện có rủi ro nghiêm trọng khi:
1. amount <= 0 (hóa đơn có giá trị âm hoặc bằng 0) 
2. Trong thực tế kinh doanh, không thể có hóa đơn âm hoặc bằng 0 để tính VAT

Yêu cầu:
- Hãy sửa code Java để kiểm tra và xử lý trường hợp amount <= 0
- Nếu amount <= 0, hàm phải ném ra IllegalArgumentException với thông báo lỗi rõ ràng
- Code phải tuân thủ nguyên tắc phòng thủ (defensive programming)
- Có thể thêm các trường hợp kiểm tra khác nếu cần thiết
Đoạn code Java đã được AI sửa đổi:
// Khai báo lớp TaxCalculator để tính thuế
public class TaxCalculator {
    
    // Khai báo hằng số thuế VAT 10%
    private static final double VAT_RATE = 0.1;
    
    // Khai báo ngưỡng giá trị tối thiểu cho hóa đơn
    private static final double MIN_AMOUNT = 0.0;
    
    /**
     * Phương thức tính thuế VAT 10% cho hóa đơn sản phẩm
     * @param amount Giá trị hóa đơn (phải > 0)
     * @return Số tiền thuế VAT đã được làm tròn đến 2 chữ số thập phân
     * @throws IllegalArgumentException nếu amount <= 0 hoặc không hợp lệ
     * @throws ArithmeticException nếu kết quả bị tràn số
     */
    public static double calculateVAT(double amount) {
        
        // Bước 1: Kiểm tra giá trị đầu vào có hợp lệ không (phòng thủ)
        // Kiểm tra amount <= 0 - trường hợp hóa đơn âm hoặc bằng 0
        if (amount <= 0) {
            // Ném ngoại lệ với thông báo lỗi chi tiết
            throw new IllegalArgumentException(
                "Giá trị hóa đơn phải lớn hơn 0. Nhận được: " + amount
            );
        } // Kết thúc kiểm tra amount <= 0
        
        // Bước 2: Kiểm tra amount có phải là số hợp lệ không
        // Kiểm tra amount là vô cực (Infinity) hoặc không phải số (NaN)
        if (Double.isInfinite(amount) || Double.isNaN(amount)) {
            // Ném ngoại lệ cho trường hợp giá trị không hợp lệ
            throw new IllegalArgumentException(
                "Giá trị hóa đơn không hợp lệ: " + amount
            );
        } // Kết thúc kiểm tra NaN/Infinity
        
        // Bước 3: Tính thuế VAT = amount * 10%
        double vat = amount * VAT_RATE;
        
        // Bước 4: Kiểm tra kết quả có bị tràn số không
        // Nếu kết quả là vô cực thì báo lỗi tràn số
        if (Double.isInfinite(vat)) {
            // Ném ngoại lệ khi kết quả vượt quá giới hạn
            throw new ArithmeticException(
                "Kết quả tính thuế bị tràn số với amount = " + amount
            );
        } // Kết thúc kiểm tra tràn số
        
        // Bước 5: Làm tròn kết quả đến 2 chữ số thập phân
        // Nhân với 100, làm tròn, rồi chia lại cho 100
        // Math.round() làm tròn về số nguyên gần nhất
        // return Math.round(vat * 100.0) / 100.0;
        
        // Bước 6: Trả về kết quả đã được làm tròn
        return Math.round(vat * 100.0) / 100.0;
        
    } // Kết thúc phương thức calculateVAT
    
    // Phương thức main để kiểm tra và chạy thử
    public static void main(String[] args) {
        
        // Test case 1: Kiểm tra với giá trị hóa đơn hợp lệ (1000)
        try {
            // Gọi hàm calculateVAT với amount = 1000
            // In kết quả ra màn hình
            System.out.println("VAT của 1000: " + calculateVAT(1000)); // Kết quả: 100.0
            
        } catch (IllegalArgumentException e) {
            // Bắt ngoại lệ nếu có lỗi và in thông báo
            System.err.println("Lỗi: " + e.getMessage());
            
        } // Kết thúc try-catch test case 1
        
        // Test case 2: Kiểm tra với giá trị hóa đơn = 0 (sẽ bị lỗi)
        try {
            // Gọi hàm calculateVAT với amount = 0 (không hợp lệ)
            // Sẽ ném ngoại lệ IllegalArgumentException
            System.out.println("VAT của 0: " + calculateVAT(0));
            
        } catch (IllegalArgumentException e) {
            // Bắt ngoại lệ và in thông báo lỗi
            System.err.println("Lỗi: " + e.getMessage());
            
        } // Kết thúc try-catch test case 2
        
        // Test case 3: Kiểm tra với giá trị hóa đơn âm (-500) (sẽ bị lỗi)
        try {
            // Gọi hàm calculateVAT với amount = -500 (không hợp lệ)
            // Sẽ ném ngoại lệ IllegalArgumentException
            System.out.println("VAT của -500: " + calculateVAT(-500));
            
        } catch (IllegalArgumentException e) {
            // Bắt ngoại lệ và in thông báo lỗi
            System.err.println("Lỗi: " + e.getMessage());
            
        } // Kết thúc try-catch test case 3
        
    } // Kết thúc phương thức main
    
} // Kết thúc lớp TaxCalculator