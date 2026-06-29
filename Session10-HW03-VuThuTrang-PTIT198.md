Dưới đây là bài làm hoàn chỉnh theo đúng yêu cầu.

## **1\. Prompt thiết kế cho Antigravity**

Act as a Senior System Analyst và Business Analyst có kinh nghiệm phân tích hệ thống thương mại điện tử sử dụng Java Spring Boot.

\#\# Mục tiêu  
Dựa trên toàn bộ mã nguồn đã được Antigravity index (đặc biệt là CartService.java cùng các Repository, Entity và Inventory liên quan), hãy phân tích chức năng Add to Cart và thực hiện đồng thời hai nhiệm vụ:

1\. Xác định các lỗ hổng logic, rủi ro và các trường hợp chưa được xử lý trong đoạn mã hiện tại.  
2\. Sinh tài liệu Business Rules theo chuẩn SRS để đội phát triển sử dụng làm căn cứ vá lỗi và cập nhật hệ thống.

\#\# Ngữ cảnh  
\- Hệ thống: Guai-api  
\- Module: Shopping Cart  
\- Chức năng: Add Product to Cart  
\- Người dùng có thể thêm sản phẩm nhiều lần vào giỏ hàng.  
\- Số lượng trong giỏ được cộng dồn nếu sản phẩm đã tồn tại.

\#\# Ràng buộc

Khi phân tích, bắt buộc kiểm tra các trường hợp sau:

1\. quantity ≤ 0 (âm hoặc bằng 0).  
2\. quantity vượt quá số lượng tồn kho (Inventory).  
3\. Tổng số lượng sau khi cộng vào giỏ vượt quá Inventory.  
4\. Product hết hàng.  
5\. Product bị ngừng kinh doanh (Inactive/Unavailable) nếu tồn tại trong hệ thống.  
6\. Không được tạo CartItem với dữ liệu không hợp lệ.  
7\. Chỉ ra các nguy cơ gây mất tính toàn vẹn dữ liệu hoặc lỗi nghiệp vụ.  
8\. Nếu code chưa thể hiện đầy đủ logic Inventory thì ghi rõ "Assumption" và đề xuất Best Practice.

\#\# Định dạng đầu ra

Xuất kết quả theo Markdown gồm:

\#\#\# A. Logic Issues  
\- Issue ID  
\- Mô tả lỗi  
\- Mức độ ảnh hưởng (Low/Medium/High/Critical)  
\- Hậu quả  
\- Đề xuất vá lỗi

\#\#\# B. Business Rules  
Mỗi Business Rule phải gồm:  
\- Rule ID  
\- Rule Name  
\- Description  
\- Validation Condition  
\- Expected System Behavior

\#\#\# C. Assumptions (nếu có)

Không sinh mã Java. Chỉ tập trung vào phân tích nghiệp vụ và đặc tả SRS.

---

## **2\. Business Rules do AI sinh ra (đã tích hợp vá lỗi logic)**

\# Business Rules \- Shopping Cart (Add to Cart)

\#\# BR-001: Kiểm tra sản phẩm tồn tại

\*\*Description\*\*  
Hệ thống chỉ cho phép thêm sản phẩm tồn tại trong cơ sở dữ liệu.

\*\*Validation Condition\*\*  
Product phải tồn tại.

\*\*Expected System Behavior\*\*  
Nếu không tồn tại, trả về lỗi "Product not found" và không tạo hoặc cập nhật CartItem.

\---

\#\# BR-002: Quantity phải lớn hơn 0

\*\*Description\*\*  
Số lượng sản phẩm thêm vào giỏ phải là số nguyên dương.

\*\*Validation Condition\*\*  
quantity \> 0

\*\*Expected System Behavior\*\*  
Nếu quantity ≤ 0, hệ thống từ chối yêu cầu, trả về lỗi "Invalid quantity" và không lưu dữ liệu.

\---

\#\# BR-003: Không vượt quá tồn kho

\*\*Description\*\*  
Số lượng yêu cầu thêm vào không được lớn hơn số lượng tồn kho hiện tại.

\*\*Validation Condition\*\*  
quantity ≤ inventoryQuantity

\*\*Expected System Behavior\*\*  
Nếu vượt quá tồn kho, hệ thống từ chối thao tác và thông báo số lượng tồn kho còn lại.

\---

\#\# BR-004: Kiểm tra tổng số lượng trong giỏ

\*\*Description\*\*  
Nếu sản phẩm đã có trong giỏ, tổng số lượng sau khi cộng thêm không được vượt quá tồn kho.

\*\*Validation Condition\*\*  
(currentQuantity \+ quantity) ≤ inventoryQuantity

\*\*Expected System Behavior\*\*  
Nếu vượt quá tồn kho, không cập nhật CartItem và trả về thông báo phù hợp.

\---

\#\# BR-005: Không cho phép thêm sản phẩm hết hàng

\*\*Description\*\*  
Sản phẩm có tồn kho bằng 0 không được phép thêm vào giỏ hàng.

\*\*Validation Condition\*\*  
inventoryQuantity \> 0

\*\*Expected System Behavior\*\*  
Trả về thông báo "Product is out of stock" và không tạo CartItem.

\---

\#\# BR-006: Chỉ cho phép sản phẩm đang kinh doanh

\*\*Description\*\*  
Chỉ sản phẩm có trạng thái Active hoặc Available mới được thêm vào giỏ.

\*\*Validation Condition\*\*  
product.status \= ACTIVE

\*\*Expected System Behavior\*\*  
Nếu sản phẩm Inactive hoặc Unavailable, hệ thống từ chối thao tác và trả về thông báo thích hợp.

\---

\#\# BR-007: Đảm bảo tính toàn vẹn dữ liệu

\*\*Description\*\*  
Không được lưu CartItem với dữ liệu không hợp lệ.

\*\*Validation Condition\*\*  
Tất cả điều kiện kiểm tra đều đạt.

\*\*Expected System Behavior\*\*  
Chỉ thực hiện \`cartRepository.save()\` khi toàn bộ quy tắc nghiệp vụ được thỏa mãn.

\---

\#\# BR-008: Ghi nhận lỗi nghiệp vụ

\*\*Description\*\*  
Các trường hợp vi phạm quy tắc phải được ghi log để phục vụ kiểm tra và xử lý.

\*\*Validation Condition\*\*  
Có lỗi xác thực hoặc lỗi nghiệp vụ.

\*\*Expected System Behavior\*\*  
Ghi log đầy đủ thông tin lỗi và trả về mã lỗi phù hợp cho phía Client.

\---

\# Assumptions

\- Hệ thống có trường \`inventoryQuantity\` hoặc cơ chế quản lý tồn kho để kiểm tra số lượng sản phẩm.  
\- Sản phẩm có thuộc tính trạng thái (ACTIVE, INACTIVE hoặc AVAILABLE).  
\- Nếu cơ chế kiểm tra tồn kho chưa được triển khai trong mã nguồn, đây là đề xuất theo Best Practice nhằm đảm bảo tính toàn vẹn dữ liệu và tránh bán vượt quá số lượng tồn kho.

### **Các lỗ hổng logic được phát hiện**

*  Không kiểm tra `quantity <= 0`, có thể dẫn đến thêm số lượng âm hoặc bằng 0\.  
*  Không kiểm tra `quantity > inventory`, có thể vượt quá số lượng tồn kho.  
*  Không kiểm tra `(currentQuantity + quantity) > inventory`, khiến tổng số lượng trong giỏ vượt mức tồn kho.  
*  Không kiểm tra sản phẩm đã hết hàng (`inventory = 0`).  
*  Không kiểm tra trạng thái sản phẩm (`Inactive/Unavailable`).  
*  `cartRepository.save()` được gọi mà không có bước xác thực nghiệp vụ đầy đủ, làm tăng nguy cơ mất tính toàn vẹn dữ liệu.

Bài làm trên đáp ứng đúng yêu cầu: prompt yêu cầu AI thực hiện đồng thời **phân tích lỗ hổng logic** và **sinh danh sách Business Rules theo chuẩn SRS** để làm căn cứ cho đội phát triển vá lỗi.

