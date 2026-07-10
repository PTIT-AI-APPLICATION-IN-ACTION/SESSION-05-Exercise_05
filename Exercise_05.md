# Bài tập 5 - Session 05: Sáng tạo (Thiết kế Quy trình & Prompt cho Bộ Giới hạn Tần suất - Rate Limiter)

## 1. Ý đồ thiết kế
Việc chia nhỏ quy trình thiết kế Prompt thành 3 bước độc lập có chủ đích nhằm định hướng và kiểm soát chặt chẽ luồng tư duy của AI, từ đó giảm thiểu tối đa rủi ro AI sinh ra các nội dung "ảo giác" (hallucination). Thay vì ép AI sinh mã nguồn ngay lập tức, việc yêu cầu AI phân tích thuật toán và đánh giá kiến trúc hệ thống phân tán trước sẽ đảm bảo tính đúng đắn, tối ưu và khả thi của giải pháp ở tầm vĩ mô. Cuối cùng, áp dụng kỹ thuật Chain of Thought trong bước viết code kết hợp yêu cầu bắt buộc về cơ chế Fallback (try-catch) giúp tạo ra các đoạn mã nguồn an toàn, chuẩn Senior và đảm bảo hệ thống luôn duy trì tính sẵn sàng cao (High Availability) ngay cả khi hạ tầng lưu trữ (Redis) gặp sự cố.

## 2. Danh sách 3 Prompt

**Prompt 1 (Đánh giá thuật toán):** 
> "Hãy đóng vai trò là một Kiến trúc sư Hệ thống (System Architect). Tôi đang thiết kế tính năng Rate Limiter cho API Gateway của ứng dụng tài chính SafePay. Yêu cầu nghiệp vụ: Mỗi API Key chỉ được gửi tối đa 100 requests/1 phút; vượt ngưỡng sẽ trả về mã lỗi HTTP 429. Hãy lập bảng so sánh chi tiết ưu và nhược điểm của hai thuật toán Token Bucket và Fixed Window Counter khi áp dụng cho bài toán này, từ đó đưa ra kết luận và đề xuất nên chọn thuật toán nào."

**Prompt 2 (Phân tích rủi ro & Kiến trúc):** 
> "Tiếp nối bài toán trên, hiện tại API Gateway của SafePay đang được triển khai phân tán trên 3 node (servers) độc lập kết hợp với một Load Balancer. Giả sử tôi sử dụng bộ nhớ cục bộ (Local Memory, ví dụ: ConcurrentHashMap trên từng node) để duy trì biến đếm số lượng request. Hãy sử dụng kỹ thuật 'What-if analysis' để phân tích rủi ro của cách tiếp cận này (gợi ý: vấn đề biến đếm bị phân mảnh). Cuối cùng, hãy đề xuất kiến trúc sử dụng Redis tập trung làm giải pháp thay thế và mô tả luồng hoạt động (bằng văn bản) của kiến trúc mới."

**Prompt 3 (Chain of Thought & Coding):** 
> "Chốt phương án sử dụng Redis tập trung. Hãy áp dụng kỹ thuật Chain of Thought (suy luận từng bước) để phác thảo logic triển khai bộ Rate Limiter. Sau đó, viết một Service Class hoàn chỉnh bằng Java (Spring Boot) sử dụng `RedisTemplate` để thực hiện Rate Limiting (bạn có thể chọn Fixed Window hoặc Token Bucket). Yêu cầu kỹ thuật ngặt nghèo chuẩn Senior: Code phải sạch sẽ, dễ bảo trì; bắt buộc phải có khối try-catch để làm cơ chế Fallback (nếu Redis bị sập, chính sách của SafePay là cho phép request đi qua để không gián đoạn dịch vụ); và sử dụng `@Slf4j` để ghi log cảnh báo lỗi chi tiết."

## 3. Minh chứng thực tế (Mô phỏng Log Chat)

### Phản hồi cho Prompt 1: So sánh thuật toán

```markdown
Chào bạn, với tư cách là System Architect cho SafePay, tôi xin phân tích hai thuật toán Rate Limiting phổ biến nhất cho bài toán 100 requests/1 phút như sau:

| Tiêu chí | Token Bucket (Xô Token) | Fixed Window Counter (Cửa sổ cố định) |
| :--- | :--- | :--- |
| **Cơ chế hoạt động** | Token được sinh và đổ vào xô với tốc độ cố định. Mỗi request đến sẽ lấy đi 1 token. Hết token -> HTTP 429. | Chia thời gian thành các mốc cố định (vd: 00:00-00:01). Đếm request trong khoảng mốc đó, hết phút reset về 0. |
| **Ưu điểm** | - Xử lý rất mượt mà các luồng traffic tăng vọt (burst traffic) miễn là xô còn token.<br>- Tiết kiệm dung lượng bộ nhớ (chỉ cần lưu timestamp cập nhật cuối và số token hiện tại). | - Cực kỳ dễ hiểu và dễ cài đặt.<br>- Tốn rất ít tài nguyên bộ nhớ cho mỗi API Key. |
| **Nhược điểm** | - Logic cài đặt phức tạp hơn một chút, có thể cần đến tiến trình chạy ngầm (hoặc toán học) để tính số token.<br>- Đòi hỏi xử lý cẩn thận các vấn đề đồng bộ (race conditions) trong môi trường phân tán. | - Gặp lỗi "Spike ở mép cửa sổ" (Edge-case spike): Người dùng có thể gửi 100 req ở giây thứ 59 và 100 req ở giây 01 của phút sau -> Thực tế xử lý 200 req/2 giây, làm quá tải hạ tầng. |
| **Độ chính xác** | Rất cao, kiểm soát chặt chẽ tốc độ trung bình theo thời gian. | Độ chính xác thấp tại các thời điểm giao thời giữa hai cửa sổ. |

**Đề xuất cho SafePay:**
Đối với một ứng dụng tài chính như SafePay, tính ổn định và việc ngăn chặn rủi ro quá tải tức thời (spike traffic) là ưu tiên hàng đầu. Lỗi dồn traffic ở biên thời gian của Fixed Window có thể làm sập các service nhạy cảm ở phía sau. Do đó, **Token Bucket** là lựa chọn kiến trúc toàn diện và an toàn hơn cho SafePay. 
```

### Phản hồi cho Prompt 2: Phân tích rủi ro & Kiến trúc Redis

```markdown
**Phân tích What-if: Rủi ro của Local Memory trên hệ thống phân tán 3 Nodes**

*   **What if Load Balancer chia đều request (Round-Robin)?**
    Nếu User A được cấp hạn mức 100 req/phút. Load Balancer phân bổ request luân phiên tới Node 1, Node 2, Node 3. Vì mỗi node duy trì một biến đếm `ConcurrentHashMap` riêng biệt không đồng bộ với nhau, thực tế User A có thể vượt rào gửi tối đa: `100 (Node 1) + 100 (Node 2) + 100 (Node 3) = 300 req/phút`. **Hậu quả:** Bộ giới hạn bị vô hiệu hóa, tính năng Rate Limiting hoạt động hoàn toàn sai lệch.
*   **What if sử dụng Sticky Session (IP Hash) trên Load Balancer?**
    Điều này ép một IP luôn routing vào 1 Node cố định, tạm giải quyết được bài toán đếm sai. Tuy nhiên, **What if Node đó bị crash/sập?** Traffic của User sẽ bị đẩy sang Node mới, biến đếm lúc này bắt đầu lại từ 0, bỏ qua lịch sử đã gửi trước đó. Hơn nữa, nó gây mất cân bằng tải trầm trọng cho Gateway nếu có một lượng lớn "power users" vô tình tập trung vào cùng một Node.

**Đề xuất Kiến trúc thay thế: Centralized Redis**

Để xử lý triệt để tình trạng biến đếm bị phân mảnh, chúng ta phải tách trạng thái (state) ra khỏi các API Gateway node, và tập trung lưu trữ tại Redis Server.

**Bức tranh kiến trúc hệ thống mới:**
[Client] ---> [Load Balancer] 
                  |---> [API Gateway Node 1] ---\
                  |---> [API Gateway Node 2] ----> [ REDIS CLUSTER ] (Centralized Cache)
                  |---> [API Gateway Node 3] ---/
                                                      (Lưu giữ Key Rate Limit)

**Luồng hoạt động (Workflow):**
1. Một Request bất kỳ đến một Node API Gateway thông qua Load Balancer.
2. API Gateway trích xuất `API_KEY` từ header để làm định danh (Key).
3. Gateway thực thi lệnh gọi trực tiếp đến Redis (ví dụ thông qua Lua script hoặc `INCR`/`EXPIRE`) để tăng biến đếm hoặc trừ token. Vì lõi của Redis xử lý Single-threaded, nó đảm bảo tính nguyên tử (Atomic) tuyệt đối ngay cả khi 3 Gateway nodes đồng thời đẩy request tới.
4. Nếu số lượng <= 100: Gateway cho phép request đi qua, định tuyến xuống các Microservices nghiệp vụ.
5. Nếu số lượng > 100: Gateway chặn ngay lập tức và trả về response mã lỗi HTTP 429 Too Many Requests cho Client.
```

### Phản hồi cho Prompt 3: CoT & Coding

```markdown
**1. Suy luận từng bước (Chain of Thought - CoT):**
- **Bước 1 (Xác định thuật toán để Code):** Mặc dù Token Bucket tối ưu hơn, nhưng để triển khai an toàn và trực quan bằng Java trên Redis mà không phải nhúng mã Lua Script phức tạp, tôi sẽ sử dụng thuật toán **Fixed Window Counter**. Các hàm Redis cơ bản đủ khả năng thực thi nhanh gọn tác vụ này.
- **Bước 2 (Thiết kế Khóa Redis - Key Design):** Định dạng Key sẽ chứa thành phần thời gian: `rate_limit:{api_key}:{minute_timestamp}`. Bằng cách đính kèm timestamp của phút hiện tại vào chuỗi key, Redis sẽ tự động tách rời các cửa sổ thời gian (window) thành các bản ghi riêng lẻ một cách cực kỳ tự nhiên.
- **Bước 3 (Thao tác Atomic & Tối ưu dung lượng):** Chúng ta sẽ sử dụng phương thức `increment()`. Khi gọi hàm này, nếu Key chưa tồn tại, Redis tự coi là 0 và cộng lên thành 1. Để dọn dẹp rác bộ nhớ, ngay khi request đầu tiên tạo ra Key (giá trị trả về = 1), ta sẽ set `expire` cho Key đó (ví dụ tồn tại trong vòng 65 giây - để cửa sổ hoàn toàn trôi qua mới xoá).
- **Bước 4 (Cơ chế High Availability / Fallback):** Đây là yếu tố phân biệt Senior. Nếu vì lý do nào đó Spring Boot không thể kết nối tới Redis (Network split, Redis down), ứng dụng sẽ quăng ra RedisConnectionFailureException. Theo đúng chính sách của SafePay, chúng ta phải sử dụng block `try-catch`, bắt lỗi này, in cảnh báo, và chủ động `return true` để cho phép giao dịch của khách hàng được thông suốt thay vì khóa toàn bộ API Gateway.

**2. Triển khai Mã nguồn Java (Spring Boot):**

```java
package com.safepay.gateway.service;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Service;

import java.time.Instant;
import java.util.concurrent.TimeUnit;

@Slf4j
@Service
@RequiredArgsConstructor
public class RateLimiterService {

    private final RedisTemplate<String, String> redisTemplate;
    
    // Yêu cầu từ nghiệp vụ: Tối đa 100 requests / 1 phút
    private static final int MAX_REQUESTS_PER_MINUTE = 100;
    private static final String RATE_LIMIT_PREFIX = "rate_limit:apikey:";

    /**
     * Xác thực API Key có vượt giới hạn Rate Limit hay không.
     * Thuật toán: Fixed Window Counter thông qua Redis.
     *
     * @param apiKey Khóa định danh của đối tác / ứng dụng gọi API
     * @return true nếu hợp lệ hoặc Redis gặp sự cố (cơ chế Fallback), false nếu vượt ngưỡng 429
     */
    public boolean isAllowed(String apiKey) {
        // Trích xuất số phút hiện tại từ Unix Epoch time
        long currentMinute = Instant.now().getEpochSecond() / 60;
        String redisKey = RATE_LIMIT_PREFIX + apiKey + ":" + currentMinute;

        try {
            // Tăng giá trị biến đếm nguyên tử.
            // Nếu khóa (key) chưa tồn tại, Redis tạo mới bằng 0 sau đó tăng lên 1.
            Long currentCount = redisTemplate.opsForValue().increment(redisKey);

            // Tối ưu bộ nhớ: Chỉ set thời gian hết hạn (Expire) vào đúng request khởi tạo đầu tiên.
            // Cài đặt 65 giây tồn tại để chắc chắn cửa sổ thời gian 1 phút đã đi qua.
            if (currentCount != null && currentCount == 1L) {
                redisTemplate.expire(redisKey, 65, TimeUnit.SECONDS);
            }

            // Đánh giá vượt rào
            if (currentCount != null && currentCount > MAX_REQUESTS_PER_MINUTE) {
                log.warn("[RATE_LIMIT_EXCEEDED] - API Key: [{}] đã chạm ngưỡng giới hạn. Hiện tại: {}/{}", 
                         apiKey, currentCount, MAX_REQUESTS_PER_MINUTE);
                return false; // Phải chặn request
            }

            return true; // Request hợp lệ, cho phép qua
            
        } catch (Exception e) {
            // ==========================================
            // CƠ CHẾ FALLBACK - HIGH AVAILABILITY TIER
            // ==========================================
            // Xảy ra khi Redis bị sập, chập chờn hoặc timeout.
            // Không được làm gián đoạn API của SafePay, bắt buộc Bypass cho đi qua!
            log.error("[REDIS_FAILURE] Lỗi kết nối Redis khi kiểm tra Rate Limit cho API Key [{}]. " +
                      "Kích hoạt Fallback: Bypass ALLOWING request. Chi tiết lỗi: {}", apiKey, e.getMessage(), e);
            
            return true; // Phục vụ ưu tiên trải nghiệm khách hàng
        }
    }
}
```
```
