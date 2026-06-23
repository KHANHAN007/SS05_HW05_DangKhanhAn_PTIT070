# BÀI 5: Sáng tạo

## Thiết kế Quy trình & Prompt cho Bộ Giới hạn Tần suất - Rate Limiter

## 1. Ý đồ thiết kế quy trình 3 bước

Trong cổng API Gateway của hệ thống tài chính **SafePay**, Rate Limiter là thành phần quan trọng để chống lạm dụng API và giảm rủi ro DDoS. Nếu yêu cầu AI viết code ngay từ đầu, kết quả có thể chỉ phù hợp với hệ thống đơn máy chủ và bỏ qua vấn đề phân tán.

Vì vậy, em thiết kế quy trình 3 bước: đầu tiên yêu cầu AI so sánh thuật toán, sau đó kiểm tra kịch bản hệ thống chạy nhiều server, cuối cùng mới yêu cầu sinh mã nguồn Spring Boot tích hợp Redis và xử lý lỗi khi Redis gặp sự cố.

## 2. Prompt Bước 1 - Tư vấn thuật toán

```text
Bạn là System Architect chuyên thiết kế API Gateway cho hệ thống tài chính.

Tôi cần xây dựng Rate Limiter cho ứng dụng SafePay với quy tắc:
- Mỗi API Key chỉ được gửi tối đa 100 requests trong 1 phút.
- Nếu vượt giới hạn, hệ thống trả về HTTP 429 Too Many Requests.

Hãy đề xuất ít nhất 2 thuật toán phổ biến để triển khai Rate Limiting trong Java, ví dụ Fixed Window và Token Bucket.

Yêu cầu:
1. Giải thích ngắn gọn cách hoạt động của từng thuật toán.
2. Lập bảng so sánh ưu điểm, nhược điểm, độ chính xác, độ phức tạp triển khai và tình huống phù hợp.
3. Đề xuất thuật toán nên dùng cho SafePay ở giai đoạn đầu.
```

## 3. Prompt Bước 2 - Phân tích kịch bản phân tán

```text
Tiếp tục với bài toán Rate Limiter của SafePay.

Giả sử hệ thống API Gateway chạy trên cụm 3 máy chủ. Nếu mỗi máy tự lưu biến đếm request trong local memory thì số lần gọi thực tế của một API Key có thể bị đếm sai do request được load balancer phân phối sang nhiều máy.

Hãy phân tích:
1. Vì sao local memory không phù hợp trong distributed system.
2. Vì sao Redis có thể dùng làm kho lưu trữ tập trung cho bộ đếm.
3. Thiết kế luồng xử lý Rate Limiter dùng Redis.
4. Cách đặt key Redis, TTL 1 phút và cách tăng biến đếm an toàn.
5. Các rủi ro cần lưu ý như Redis downtime, race condition và retry.
```

## 4. Prompt Bước 3 - Sinh mã nguồn CoT

```text
Bạn là Senior Java Developer chuyên xây dựng API Gateway bằng Spring Boot.

Hãy thiết kế và viết mã nguồn Java Spring Boot cho Distributed Rate Limiter của SafePay sử dụng Spring Data Redis.

Quy tắc nghiệp vụ:
- Mỗi API Key tối đa 100 requests trong 1 phút.
- Nếu vượt giới hạn, trả về HTTP 429 Too Many Requests.

Yêu cầu CoT:
Trước khi viết code, hãy trình bày ngắn gọn từng bước xử lý:
1. Nhận API Key từ request header.
2. Tạo Redis key theo API Key.
3. Tăng bộ đếm request.
4. Nếu là request đầu tiên, đặt TTL 60 giây.
5. Nếu counter vượt 100, chặn request.
6. Nếu Redis bị lỗi, dùng fallback an toàn và ghi log.

Yêu cầu kỹ thuật:
- Dùng Spring Boot và Spring Data Redis.
- Viết RateLimitService.
- Viết RateLimitFilter hoặc Interceptor để chặn request.
- Dùng @Slf4j để log.
- Có xử lý ngoại lệ RedisConnectionFailureException.
- Fallback: fail-closed với endpoint nhạy cảm, nghĩa là nếu Redis sập thì từ chối request để bảo vệ hệ thống.
- Trình bày mã nguồn Java hoàn chỉnh.
```

## 5. Minh chứng thực tế - Log chat 3 lượt

````markdown
# Lượt chat 1 - So sánh thuật toán

## User

```text
Bạn là System Architect chuyên thiết kế API Gateway cho hệ thống tài chính.

Tôi cần xây dựng Rate Limiter cho ứng dụng SafePay với quy tắc:
- Mỗi API Key chỉ được gửi tối đa 100 requests trong 1 phút.
- Nếu vượt giới hạn, hệ thống trả về HTTP 429 Too Many Requests.

Hãy đề xuất ít nhất 2 thuật toán phổ biến để triển khai Rate Limiting trong Java, ví dụ Fixed Window và Token Bucket.

Yêu cầu:
1. Giải thích ngắn gọn cách hoạt động của từng thuật toán.
2. Lập bảng so sánh ưu điểm, nhược điểm, độ chính xác, độ phức tạp triển khai và tình huống phù hợp.
3. Đề xuất thuật toán nên dùng cho SafePay ở giai đoạn đầu.
```

## AI

```text
Có thể cân nhắc 3 thuật toán phổ biến:

1. Fixed Window
Fixed Window chia thời gian thành các cửa sổ cố định, ví dụ mỗi 1 phút. Với mỗi API Key, hệ thống lưu số request trong cửa sổ hiện tại. Nếu vượt 100 request/phút thì từ chối.

2. Sliding Window
Sliding Window theo dõi request trong khoảng thời gian trượt, ví dụ 60 giây gần nhất. Cách này chính xác hơn Fixed Window nhưng phức tạp hơn.

3. Token Bucket
Token Bucket cấp token theo tốc độ cố định. Mỗi request tiêu thụ một token. Nếu hết token thì request bị từ chối.
```

```markdown
| Thuật toán | Ưu điểm | Nhược điểm | Độ chính xác | Độ phức tạp | Phù hợp |
|---|---|---|---|---|---|
| Fixed Window | Dễ triển khai, dễ dùng Redis INCR + TTL | Có thể burst ở ranh giới phút | Trung bình | Thấp | Giai đoạn đầu, yêu cầu đơn giản |
| Sliding Window | Chính xác hơn, kiểm soát tốt hơn | Cần lưu nhiều timestamp hoặc cấu trúc phức tạp | Cao | Trung bình - cao | Hệ thống cần giới hạn chính xác |
| Token Bucket | Hỗ trợ burst có kiểm soát, linh hoạt | Cần tính token refill | Cao | Trung bình | API cần giới hạn mềm và linh hoạt |
```

```text
Với SafePay giai đoạn đầu, Fixed Window là lựa chọn hợp lý vì quy tắc nghiệp vụ là 100 requests trong 1 phút. Thuật toán này dễ triển khai bằng Redis, dễ kiểm thử và dễ vận hành. Khi hệ thống lớn hơn, có thể nâng cấp sang Sliding Window hoặc Token Bucket.
```

# Lượt chat 2 - Phân tích hệ thống phân tán với Redis

## User

```text
Tiếp tục với bài toán Rate Limiter của SafePay.

Giả sử hệ thống API Gateway chạy trên cụm 3 máy chủ. Nếu mỗi máy tự lưu biến đếm request trong local memory thì số lần gọi thực tế của một API Key có thể bị đếm sai do request được load balancer phân phối sang nhiều máy.

Hãy phân tích:
1. Vì sao local memory không phù hợp trong distributed system.
2. Vì sao Redis có thể dùng làm kho lưu trữ tập trung cho bộ đếm.
3. Thiết kế luồng xử lý Rate Limiter dùng Redis.
4. Cách đặt key Redis, TTL 1 phút và cách tăng biến đếm an toàn.
5. Các rủi ro cần lưu ý như Redis downtime, race condition và retry.
```

## AI

```text
1. Vì sao local memory không phù hợp

Nếu API Gateway chạy trên 3 máy chủ, mỗi máy có bộ nhớ riêng. Một API Key có thể gửi 100 request vào server A, 100 request vào server B và 100 request vào server C. Khi đó tổng thực tế là 300 request/phút nhưng từng server vẫn nghĩ chưa vượt giới hạn. Vì vậy local memory không đảm bảo tính nhất quán trong distributed system.

2. Vì sao dùng Redis

Redis là kho lưu trữ tập trung, tốc độ cao và hỗ trợ TTL. Tất cả instance API Gateway đều đọc/ghi vào cùng một counter trong Redis nên việc đếm request nhất quán hơn.

3. Luồng xử lý

- Request đi vào API Gateway.
- Hệ thống đọc API Key từ header.
- Tạo Redis key dạng rate_limit:{apiKey}:{minute}.
- Gọi INCR để tăng counter.
- Nếu counter == 1 thì đặt EXPIRE 60 giây.
- Nếu counter > 100 thì trả HTTP 429.
- Nếu counter <= 100 thì cho request đi tiếp.

4. Redis key

Ví dụ:
rate_limit:API_KEY_ABC

TTL:
60 giây.

Cách tăng:
Dùng INCR để tăng counter. INCR là thao tác atomic trong Redis nên tránh race condition khi nhiều request đến cùng lúc.

5. Rủi ro

- Redis downtime: cần quyết định fail-open hoặc fail-closed.
- Race condition: giảm bằng INCR atomic, hoặc dùng Lua Script để INCR + EXPIRE cùng lúc.
- Retry: retry quá nhiều có thể làm tăng tải Redis.
- Key quá nhiều: cần TTL để tự dọn dẹp.
```

# Lượt chat 3 - Sinh mã nguồn Redis Rate Limiter

## User

```text
Bạn là Senior Java Developer chuyên xây dựng API Gateway bằng Spring Boot.

Hãy thiết kế và viết mã nguồn Java Spring Boot cho Distributed Rate Limiter của SafePay sử dụng Spring Data Redis.

Quy tắc nghiệp vụ:
- Mỗi API Key tối đa 100 requests trong 1 phút.
- Nếu vượt giới hạn, trả về HTTP 429 Too Many Requests.

Yêu cầu CoT:
Trước khi viết code, hãy trình bày ngắn gọn từng bước xử lý:
1. Nhận API Key từ request header.
2. Tạo Redis key theo API Key.
3. Tăng bộ đếm request.
4. Nếu là request đầu tiên, đặt TTL 60 giây.
5. Nếu counter vượt 100, chặn request.
6. Nếu Redis bị lỗi, dùng fallback an toàn và ghi log.

Yêu cầu kỹ thuật:
- Dùng Spring Boot và Spring Data Redis.
- Viết RateLimitService.
- Viết RateLimitFilter hoặc Interceptor để chặn request.
- Dùng @Slf4j để log.
- Có xử lý ngoại lệ RedisConnectionFailureException.
- Fallback: fail-closed với endpoint nhạy cảm, nghĩa là nếu Redis sập thì từ chối request để bảo vệ hệ thống.
- Trình bày mã nguồn Java hoàn chỉnh.
```

## AI

```text
Các bước xử lý:

1. Lấy API Key từ header X-API-KEY.
2. Nếu API Key thiếu, trả về HTTP 401.
3. Tạo Redis key dạng safepay:rate-limit:{apiKey}.
4. Gọi increment để tăng counter.
5. Nếu counter bằng 1, đặt TTL là 60 giây.
6. Nếu counter lớn hơn 100, từ chối request với HTTP 429.
7. Nếu Redis lỗi, ghi log và fail-closed để bảo vệ endpoint tài chính.
```

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.RedisConnectionFailureException;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

import java.time.Duration;

@Service
@RequiredArgsConstructor
@Slf4j
public class RateLimitService {

    private static final long MAX_REQUESTS = 100;
    private static final Duration WINDOW = Duration.ofMinutes(1);
    private static final String PREFIX = "safepay:rate-limit:";

    private final StringRedisTemplate redisTemplate;

    public boolean isAllowed(String apiKey) {
        String redisKey = PREFIX + apiKey;

        try {
            Long currentCount = redisTemplate.opsForValue().increment(redisKey);

            if (currentCount == null) {
                log.error("Redis increment returned null for apiKey={}", apiKey);
                return false;
            }

            if (currentCount == 1) {
                redisTemplate.expire(redisKey, WINDOW);
            }

            if (currentCount > MAX_REQUESTS) {
                log.warn(
                        "Rate limit exceeded for apiKey={}, currentCount={}",
                        apiKey,
                        currentCount
                );
                return false;
            }

            return true;

        } catch (RedisConnectionFailureException exception) {
            log.error(
                    "Redis connection failed during rate limiting for apiKey={}",
                    apiKey,
                    exception
            );

            // Fail-closed: nếu Redis sập, chặn request để bảo vệ hệ thống tài chính
            return false;
        } catch (RuntimeException exception) {
            log.error(
                    "Unexpected error during rate limiting for apiKey={}",
                    apiKey,
                    exception
            );

            return false;
        }
    }
}
```

```java
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
@RequiredArgsConstructor
@Slf4j
public class RateLimitFilter extends OncePerRequestFilter {

    private static final String API_KEY_HEADER = "X-API-KEY";

    private final RateLimitService rateLimitService;

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain
    ) throws ServletException, IOException {

        String apiKey = request.getHeader(API_KEY_HEADER);

        if (apiKey == null || apiKey.isBlank()) {
            log.warn("Missing API key from request path={}", request.getRequestURI());
            response.setStatus(HttpStatus.UNAUTHORIZED.value());
            response.getWriter().write("Missing API Key");
            return;
        }

        boolean allowed = rateLimitService.isAllowed(apiKey);

        if (!allowed) {
            response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            response.getWriter().write("Too Many Requests");
            return;
        }

        filterChain.doFilter(request, response);
    }
}
```

```java
import org.springframework.context.annotation.Configuration;

@Configuration
public class RedisRateLimitConfig {
    /*
     * Spring Boot sẽ tự cấu hình StringRedisTemplate nếu đã có dependency:
     * spring-boot-starter-data-redis
     *
     * application.yml ví dụ:
     *
     * spring:
     *   data:
     *     redis:
     *       host: localhost
     *       port: 6379
     */
}
```

```text
Ghi chú:
- INCR trong Redis có tính atomic nên an toàn hơn trong môi trường nhiều server.
- TTL giúp key tự hết hạn sau 1 phút.
- Fallback fail-closed phù hợp với hệ thống tài chính vì ưu tiên bảo vệ hệ thống hơn là cho request vượt kiểm soát.
- Trong production, có thể dùng Lua Script để đảm bảo INCR và EXPIRE nằm trong cùng một thao tác atomic.
```
````

## 6. Kết luận

Quy trình 3 bước giúp giải quyết bài toán Rate Limiter một cách có hệ thống. Bước 1 chọn thuật toán phù hợp, bước 2 kiểm tra rủi ro trong môi trường phân tán, bước 3 mới sinh mã nguồn hoàn chỉnh. Cách làm này giúp hạn chế việc AI viết code vội vàng nhưng thiếu kiến trúc, đồng thời đảm bảo giải pháp phù hợp hơn với API Gateway của hệ thống tài chính SafePay.
