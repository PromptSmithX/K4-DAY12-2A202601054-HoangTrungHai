# Phiếu Phản Ánh — K4 Ngày 12

> **Bài làm cá nhân.** Trả lời bằng lời của chính bạn, dựa trên những gì bạn
> quan sát được khi chạy code — không sao chép đáp án của người khác.
>
> Cách trả lời: viết phần phản ánh của bạn ngay dưới mỗi câu hỏi.
> `grade.py` đếm số câu đã trả lời (15 điểm cho 10 câu).
>
> Họ và tên: Hoàng Trung Hải  Mã học viên: 2A202601054

---

### Câu 1 — Fail fast (CP1)

Trong `Settings`, `api_token` không có giá trị mặc định nên app chết ngay khi
khởi động nếu thiếu biến môi trường. Hãy mô tả một tình huống cụ thể mà việc
"chết sớm" này cứu bạn, so với việc để mặc định `"changeme"`.

> Khi deploy lên Render, nếu mình quên cấu hình `API_TOKEN` thì `Settings` sẽ
> báo lỗi ngay và service không khởi động. Nhờ vậy mình biết thiếu secret khi
> vẫn đang xem log deploy và có thể bổ sung trong Environment. Nếu dùng mặc
> định `"changeme"`, service vẫn lên Live nhưng người khác có thể đoán token và
> gọi `/chat`, đến lúc thấy chi phí tăng thì đã quá muộn.

---

### Câu 2 — Log cho máy đọc (CP1)

Chạy service và gọi `/chat` vài lần. Dán một dòng log JSON bạn thu được, rồi
nêu **hai** việc bạn làm được với dòng log đó mà `print("đã trả lời xong")`
không làm được.

> Một dòng log mình nhận được có dạng:
> `{"event":"chat_completed","severity":"INFO","ts":"2026-08-10T09:45:20+00:00","client_id":"cp5-test","prompt_tokens":3,"completion_tokens":32,"usd_cost":0.00001965}`.
> Với JSON này mình có thể lọc hoặc đếm request theo `client_id`, đồng thời cộng
> `usd_cost` để theo dõi chi phí và đặt cảnh báo. Một câu `print("đã trả lời
> xong")` không có các trường riêng để máy tìm kiếm, tổng hợp hay cảnh báo.

---

### Câu 3 — Kích thước image (CP2)

Build cả hai phiên bản và ghi lại số đo thật:

```bash
docker build -f <Dockerfile-1-stage> -t chat:single .
docker build -t chat:multi .
docker images | grep chat
```

| Bản | Dung lượng |
|-----|-----------|
| 1 stage (bản đầu) | khoảng 1.800 MB (baseline trong tài liệu lab) |
| Multi-stage | 309 MB (image `day12-chat:cp2-test` đã build) |

Giải thích: phần dung lượng chênh lệch đó là những gì?

> Image multi-stage mình build và đo được là 309 MB; image một stage ban đầu
> không còn trên máy nên mình ghi trung thực baseline khoảng 1,8 GB được nêu
> trong lab. Phần chênh lệch chủ yếu đến từ base image Python đầy đủ, công cụ
> build và các file không cần thiết bị mang vào image một stage. Bản multi-stage
> chỉ copy virtual environment và source cần chạy sang runtime `python:3.11-slim`.

---

### Câu 4 — Thứ tự lệnh trong Dockerfile (CP2)

Sửa một ký tự trong `app/main.py` rồi build lại. Với Dockerfile của bạn, những
layer nào được dùng lại từ cache, layer nào phải chạy lại? Nếu bạn đặt
`COPY . .` lên trước `RUN pip install` thì kết quả khác thế nào?

> Khi build lại, mình thấy các bước tạo virtual environment, cài requirements
> và copy dependency đều hiện `CACHED`; chỉ layer copy source và các layer phía
> sau cần chạy lại khi source thay đổi. Nguyên nhân là `requirements.txt` được
> copy và cài trước source code. Nếu đặt `COPY . .` trước `RUN pip install`, chỉ
> cần sửa một ký tự trong code cũng làm mất cache và cài lại toàn bộ thư viện.

---

### Câu 5 — Vì sao không chạy bằng root (CP2)

Container mặc định chạy bằng root. Mô tả chuỗi sự kiện dẫn từ "một lỗ hổng
trong code Python của bạn" tới "kẻ tấn công có quyền cao trên máy host", và
lệnh `USER` cắt đứt chuỗi đó ở chỗ nào.

> Nếu code Python có lỗ hổng thực thi lệnh, kẻ tấn công có thể chạy lệnh với
> đúng quyền của process trong container. Khi process chạy bằng root, họ có
> quyền sửa nhiều file hệ thống trong container và hậu quả sẽ lớn hơn nếu tồn
> tại thêm lỗi escape hoặc mount nhạy cảm từ host. `USER appuser` cắt chuỗi này
> bằng cách hạ quyền process trước khi uvicorn chạy, nên mã bị khai thác chỉ có
> quyền của user thường.

---

### Câu 6 — Bearer token (CP3)

Vì sao 401 phải kèm header `WWW-Authenticate: Bearer`? Và vì sao ta trả **cùng
một** thông báo lỗi cho cả ba trường hợp (thiếu header, sai scheme, sai token)
thay vì nói rõ sai ở đâu cho người dùng dễ sửa?

> Response 401 phải có `WWW-Authenticate: Bearer` để client biết API yêu cầu
> cơ chế Bearer token và có thể xử lý theo chuẩn HTTP. Mình dùng cùng thông báo
> `invalid or missing bearer token` cho trường hợp thiếu header, sai scheme và
> sai token. Nếu nói chi tiết lỗi nằm ở đâu, người đang dò token sẽ nhận thêm
> thông tin để thu hẹp các lần thử tiếp theo.

---

### Câu 7 — Token bucket (CP3)

Với `capacity=10`, `refill_per_minute=10`: một client im lặng 10 phút rồi gửi
liên tiếp. Nó gửi được bao nhiêu request trước khi bị 429? Nếu bỏ đoạn
`min(capacity, ...)` trong `available()` thì con số đó thành bao nhiêu, và tại sao?

> Có `capacity=10`, client chỉ gửi liên tiếp được 10 request rồi request tiếp
> theo nhận 429, vì xô không bao giờ chứa quá 10 token. Tốc độ 10 token/phút
> trong 10 phút tạo thêm 100 token, nhưng `min(capacity, ...)` chặn số dư ở 10.
> Nếu bỏ `min` và trạng thái xô ban đầu là 10, nó sẽ tích thành 110 token và có
> thể burst 110 request, làm mất ý nghĩa giới hạn sức chứa.

---

### Câu 8 — Ngân sách theo ngày (CP3)

So sánh hạn mức $30/tháng với hạn mức $1/ngày cho cùng một client. Giả sử có sự
cố khiến một client gọi liên tục từ 2h sáng. Với mỗi cách, thiệt hại tối đa là
bao nhiêu và service tự hồi phục khi nào?

> Với hạn mức 30 USD/tháng, sự cố từ 2 giờ sáng có thể tiêu gần hết 30 USD trước
> khi bị chặn và client chỉ tự dùng lại được khi sang kỳ tháng mới. Với hạn mức
> 1 USD/ngày, thiệt hại của cùng sự cố bị giới hạn khoảng 1 USD trong ngày đó.
> Key chi phí có ngày UTC trong tên nên sang ngày UTC tiếp theo service tự dùng
> key mới và client được phục vụ lại mà không cần người vận hành reset thủ công.

---

### Câu 9 — /healthz khác /readyz (CP4)

Nếu gộp hai endpoint làm một và cho nó kiểm tra Redis, chuyện gì xảy ra với cụm
3 container khi Redis mất kết nối 30 giây? Trả lời theo đúng thứ tự sự kiện.

> Nếu gộp hai probe và để health check gọi Redis, khi Redis mất kết nối thì cả
> ba container cùng trả 503. Orchestrator sẽ coi cả ba process bị hỏng và
> restart chúng gần như đồng thời, dù bản thân ứng dụng vẫn sống. Redis vẫn
> chưa sẵn sàng nên các container mới tiếp tục fail và có thể rơi vào vòng lặp
> restart; sự cố dependency 30 giây vì thế biến thành gián đoạn toàn service.

---

### Câu 10 — Deploy thật (CP5)

Ghi lại **một** lỗi bạn gặp khi deploy lên cloud (build fail, health check
timeout, sai REDIS_URL, app không đọc `$PORT`...): thông báo lỗi là gì, bạn
tìm ra nguyên nhân bằng cách nào, và sửa ra sao?

> Khi deploy Render Blueprint, Key Value đã ở trạng thái `Available` nhưng sau
> khoảng 15 phút web service `day12-chat` vẫn chưa được tạo và Blueprint cứ báo
> `Syncing`. Mình kiểm tra trang Blueprint nên xác định phần bị kẹt là bước tạo
> web service chứ không phải Valkey. Mình bấm `Manual sync`, thấy Render đề xuất
> `Create web service day12-chat`, chọn `Approve`, thêm `API_TOKEN` trong
> Environment và sau đó service lên Live; `/healthz` và `/readyz` đều trả 200.
