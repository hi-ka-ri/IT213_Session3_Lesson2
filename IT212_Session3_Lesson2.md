1. Nguyên nhân lỗi

Đoạn code ban đầu:

@GetMapping("/api/v1/ai/stream")
public Flux<String> getStreamResponse(@RequestParam String message) {
    return chatModel.stream(new Prompt(message))
            .map(response -> response.getResult().getOutput().getText());
}

Lỗi cốt lõi: Endpoint trả về Flux<String> nhưng @GetMapping chưa khai báo kiểu nội dung SSE bằng:

produces = MediaType.TEXT_EVENT_STREAM_VALUE

Do đó client có thể không nhận dữ liệu theo từng event SSE mà chờ response hoàn chỉnh.

Ngoài ra, việc:

.map(response -> response.getResult().getOutput().getText())

có thể gặp chunk rỗng hoặc null, nên cần xử lý dữ liệu trước khi gửi về client.

2. Cơ chế SSE của Spring WebFlux

Spring WebFlux sử dụng Flux để phát dữ liệu bất đồng bộ theo từng phần tử.

Luồng hoạt động:

Client
   ↓
GET /api/v1/ai/stream
   ↓
Spring WebFlux Controller
   ↓
chatModel.stream()
   ↓
LLM trả từng chunk
   ↓
Flux phát từng chunk
   ↓
HTTP response: text/event-stream
   ↓
Client nhận từng phần

Khác với REST API thông thường:

LLM xử lý 20 giây
       ↓
hoàn thành toàn bộ
       ↓
trả 1 response

SSE cho phép:

LLM
 ↓
chunk 1 → Client
 ↓
chunk 2 → Client
 ↓
chunk 3 → Client
 ↓
chunk 4 → Client
 ↓
...
 ↓
chunk cuối → Client

Flux không cần đợi toàn bộ câu trả lời mới phát dữ liệu. Khi LLM tạo ra một chunk, WebFlux có thể ghi chunk đó vào HTTP response ngay.

Để HTTP response được xác định là SSE, endpoint cần khai báo:

produces = MediaType.TEXT_EVENT_STREAM_VALUE

Tương ứng với HTTP Content-Type:

text/event-stream
3. Controller đã sửa
package com.example.demo.controller;


import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;


@RestController
public class ChatController {


    private final ChatModel chatModel;


    public ChatController(ChatModel chatModel) {
        this.chatModel = chatModel;
    }


    @GetMapping(
            value = "/api/v1/ai/stream",
            produces = MediaType.TEXT_EVENT_STREAM_VALUE
    )
    public Flux<String> getStreamResponse(
            @RequestParam String message
    ) {
        return chatModel.stream(new Prompt(message))
                .map(response -> response.getResult().getOutput().getText())
                .filter(text -> text != null && !text.isBlank());
    }
}
4. Điểm sửa quan trọng

Đoạn cũ:

@GetMapping("/api/v1/ai/stream")

Được sửa thành:

@GetMapping(
    value = "/api/v1/ai/stream",
    produces = MediaType.TEXT_EVENT_STREAM_VALUE
)

Và thêm xử lý chunk:

.filter(text -> text != null && !text.isBlank());

Như vậy endpoint vừa khai báo đúng MIME type SSE, vừa tránh gửi các chunk rỗng/null về client.

5. Kết luận

Nguyên nhân chính của hiện tượng “giả SSE” trong đoạn code là endpoint chưa khai báo:

produces = MediaType.TEXT_EVENT_STREAM_VALUE

Trong WebFlux, Flux đóng vai trò phát dữ liệu tuần tự, còn text/event-stream thông báo cho client rằng response là SSE stream. Khi kết hợp chatModel.stream() + Flux + TEXT_EVENT_STREAM_VALUE, client có thể nhận từng phần câu trả lời thay vì phải chờ toàn bộ LLM hoàn thành.