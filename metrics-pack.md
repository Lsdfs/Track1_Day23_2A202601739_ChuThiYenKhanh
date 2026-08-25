# Metrics Pack — AI Language Tutor

## 00 — Phạm vi

| Thành phần | Quyết định |
|---|---|
| Dự án | AI Language Tutor — người học hoàn tất một bài luyện theo kỹ năng yếu. |
| Persona | Sinh viên chuẩn bị IELTS, yếu kỹ năng Writing. |
| Core job | “Tôi muốn biết mình yếu phần nào để luyện đúng trọng tâm.” |

**Use case được phân tích:** Không biết mình yếu chỗ nào, ko biết phải viết lại câu này như nào, không biết phân tích và đọc pattern từ đâu.

## 01 — Core Action Card

| Thành phần | Trả lời |
|---|---|
| Target user | Sinh viên chuẩn bị IELTS, yếu kỹ năng Writing. |
| Core job | “Tôi muốn biết mình yếu phần nào để luyện đúng trọng tâm.” |
| Core action | Người dùng học xong và nhận được confirm từ AI là đã có tiến bộ ở một bài viết nào đó. |
| Object | Một bài Writing IELTS mới, cùng chủ đề với một bài Writing đã được AI chấm trước đó. |
| Preconditions | Người dùng đăng nhập, đã có một bài Writing cùng chủ đề được AI chấm trước đó, rồi nộp một bài Writing mới đủ nội dung để AI đánh giá. |
| Completion rule | AI hoàn tất chấm bài Writing mới, so sánh với bài đã chấm trước đó cùng chủ đề và cho thấy điểm IELTS của bài mới tăng; người dùng xem rồi lưu/xác nhận kết quả. |
| Core value | Biết điểm yếu cụ thể, hiểu cách sửa câu và nhận ra pattern lỗi để luyện đúng trọng tâm. |
| Evidence of value | Một kết quả so sánh được lưu, thể hiện điểm IELTS của bài mới cao hơn bài trước cùng chủ đề, kèm điểm mạnh, điểm yếu, lỗi/pattern và gợi ý viết lại. |
| Candidate event | `writing_progress_confirmed` |

### Tự kiểm 5 tiêu chí

| Tiêu chí | Kết quả | Lý do |
|---|---|---|
| Gần core value | Đạt | Confirm tiến bộ gắn trực tiếp với việc người học hiểu điểm yếu và hướng luyện. |
| Có thể lặp lại | Đạt | Người học có thể nộp bài mới sau mỗi lần luyện Writing. |
| Có thể quan sát | Đạt | Có trạng thái rõ ràng: bài được đánh giá, phản hồi được xem và kết quả được xác nhận. |
| Có ý nghĩa | Đạt | Người học có phản hồi cụ thể để sửa bài, không chỉ nhận điểm số. |
| Có thể tác động | Đạt | Team có thể cải thiện rubric, gợi ý sửa câu và cách hiển thị pattern lỗi. |

## 02 — Action Nature Card & Cadence

| Thành phần | Trả lời |
|---|---|
| Actor | Sinh viên đang chuẩn bị IELTS. |
| Intent | Xác định điểm yếu Writing và biết cách sửa để bài viết tốt hơn. |
| Trigger | Vừa hoàn thành một bài luyện Writing, nhận thấy mình lặp lại lỗi, hoặc cần chuẩn bị cho buổi học/thi IELTS. |
| Effort | Viết một bài, nộp bài, đọc phản hồi AI và đối chiếu phần cần sửa. |
| Value timing | Giá trị xuất hiện ngay khi phản hồi chỉ ra lỗi và cách viết lại; giá trị tích lũy qua các bài luyện tiếp theo. |
| State | Lưu bài viết, kết quả chấm, danh sách lỗi/pattern, gợi ý sửa và lịch sử tiến bộ. |
| Dependency | Bài viết đủ nội dung, rubric đánh giá của AI và người học thực sự xem phản hồi. |
| Repeat condition | Người học hoàn thành bài Writing mới hoặc muốn kiểm tra xem lỗi cũ đã được cải thiện chưa. |

**Dạng hành vi:** progress / workflow học tập.

**Kết luận cadence:** Đối với sinh viên chuẩn bị IELTS yếu Writing, core action nhận confirm từ AI về tiến bộ ở bài viết thường xuất hiện sau mỗi bài luyện Writing, vì người học chỉ có bằng chứng mới để đánh giá khi đã viết và nộp một bài mới. Do đó, nhịp đo phù hợp là 2 buổi mỗi tuần ở cấp người học đang luyện Writing; trong mùa thi, nhịp luyện có thể là 6/7 ngày trong tuần. Tần suất bài viết là dữ liệu bổ sung chứ không phải mục tiêu tự thân.

## 03 — Metric System

### Activation

- **Start event:** `account_created` — tài khoản người học được tạo thành công.
- **Activation event:** `writing_progress_confirmed` đầu tiên.
- **Time window:** trong 7 ngày kể từ `account_created`.

### Engagement

- **Frequency:** số bài Writing có `writing_progress_confirmed` trên mỗi người học trong 2 buổi luyện mỗi tuần; trong mùa thi theo dõi thêm tần suất trên 6/7 ngày.
- **Depth:** tỷ lệ bài đã xác nhận tiến bộ có người học xem đầy đủ ít nhất một lỗi/pattern và một gợi ý viết lại.

### North Star Metric

**Số người học xác nhận tiến bộ trên ít nhất một bài Writing có phản hồi đầy đủ trong một tuần.**

- **Unit of value:** một người học.
- **Quality threshold:** hai bài cùng chủ đề đã được AI chấm, điểm IELTS của bài mới cao hơn bài trước, có ít nhất một điểm yếu/pattern cụ thể và ít nhất một gợi ý viết lại được người học xem.
- **Frequency:** ít nhất một bài đạt chuẩn mỗi tuần.

### Leading indicators

1. Tỷ lệ `writing_practice_started` chuyển thành `writing_submitted` — dự báo người học thực sự hoàn tất một bài để nhận giá trị.
2. Tỷ lệ bài nộp được AI đánh giá thành công có phản hồi về lỗi/pattern.
3. Tỷ lệ người học mở phần gợi ý viết lại sau khi nhận đánh giá.

### Counter-metric

**Tỷ lệ người học bỏ qua hoặc đánh dấu phản hồi AI là không hữu ích.** Nếu số confirm tăng nhưng phản hồi bị bỏ qua/đánh giá kém tăng, hệ thống có thể đang tối ưu xác nhận thay vì chất lượng học tập.

## 04 — Retention Definition

| Thành phần | Định nghĩa |
|---|---|
| Unit | Người học (`user_id`). |
| Cohort entry | Lần `writing_progress_confirmed` đầu tiên. |
| Return event | `writing_progress_confirmed` trên một bài Writing khác. |
| Window | Tuần tiếp theo sau tuần cohort entry. |
| Threshold | Ít nhất một return event trong window. |
| Segment | Sinh viên chuẩn bị IELTS có chọn mục tiêu cải thiện Writing. |

Retention dùng cùng nhịp tuần với cadence đã kết luận: người học cần có thời gian viết một bài mới và áp dụng phản hồi cũ, thay vì bị ép quay lại hằng ngày.

## 05 — Product Loop

**Loại loop:** progress / workflow học tập.

```text
Người học có bài luyện hoặc nhận ra điểm yếu Writing
→ viết và nộp bài
→ AI chấm bài mới, so sánh điểm IELTS với bài trước cùng chủ đề, rồi phân tích lỗi, pattern và gợi ý viết lại
→ người học xem, xác nhận tiến bộ; lịch sử lỗi/tiến bộ được lưu
→ người học dùng insight đó khi làm bài Writing tiếp theo
→ nộp bài mới và nhận confirm tiến bộ tiếp theo
→ lặp lại giá trị
```

Hai chu kỳ: bài Writing 1 → phản hồi và lịch sử tiến bộ 1 → bài Writing 2 → phản hồi và lịch sử tiến bộ 2.

**Metric hypothesis:** Nếu loop phản hồi–luyện lại này hoạt động, số người học xác nhận tiến bộ trên ít nhất một bài Writing có phản hồi đầy đủ sẽ tăng trong hai tuần liên tiếp, vì lịch sử lỗi và gợi ý viết lại giúp người học biết chính xác cần tập trung vào đâu ở bài tiếp theo.

## 06 — Tracking nhanh

| Event | Ý nghĩa | Khi nào ghi | Metric sử dụng |
|---|---|---|---|
| `account_created` | Người học tạo tài khoản. | Sau khi account được tạo thành công. | Activation denominator. |
| `writing_practice_started` | Người học bắt đầu một bài luyện Writing. | Khi một bài nháp mới được tạo và người học bắt đầu nhập nội dung. | Leading indicator: tỷ lệ `writing_practice_started` chuyển thành `writing_submitted`. |
| `writing_submitted` | Người học nộp bài để AI đánh giá. | Khi bài có nội dung hợp lệ được gửi thành công. | Leading indicator: tỷ lệ nộp bài. |
| `writing_feedback_generated` | AI đã tạo xong phản hồi cho bài. | Khi phản hồi có điểm yếu/pattern và gợi ý sửa đã sẵn sàng. | Leading indicator: phản hồi thành công. |
| `feedback_rewrite_viewed` | Người học xem ít nhất một gợi ý viết lại. | Khi phần gợi ý sửa câu được mở và hiển thị thành công. | Engagement depth. |
| `writing_progress_confirmed` | Người học xem và xác nhận kết quả tiến bộ sau khi AI so sánh điểm với bài trước cùng chủ đề. | Khi bài mới đã được AI so sánh với bài trước cùng chủ đề, điểm IELTS tăng, phản hồi đã được xem và người học xác nhận/lưu tiến bộ. | Activation, engagement frequency, NSM, retention return. |
| `feedback_marked_unhelpful` | Người học đánh dấu phản hồi không hữu ích. | Khi người học chủ động gửi đánh giá không hữu ích cho phản hồi. | Counter-metric. |

### Acceptance criteria

1. Với mỗi cặp `user_id` và `essay_id`, hệ thống chỉ ghi `writing_progress_confirmed` khi AI đã chấm hai bài cùng chủ đề, điểm IELTS của bài mới cao hơn bài trước, người học đã xem phản hồi và thực hiện thao tác xác nhận/lưu; reload hoặc mở lại trang không tạo thêm event.
2. `writing_submitted` chỉ ghi khi bài Writing có nội dung hợp lệ được gửi thành công; bấm nút rồi gặp lỗi mạng hoặc AI chưa nhận bài không được tính event.
3. `feedback_marked_unhelpful` chỉ ghi khi người học chủ động gửi đánh giá; không suy luận từ việc đóng trang hoặc không quay lại.

## 07 — Revision

Không có thay đổi lớn về core action hoặc cadence. Core action được giữ ở thời điểm người học nhận và xác nhận tiến bộ vì đây là lúc giá trị phản hồi được nhận diện rõ hơn so với chỉ mở ứng dụng, nộp bài hoặc yêu cầu AI chấm bài.

## 08 — Tự kiểm cuối

- [x] Core action có actor, object và completion rule rõ ràng.
- [x] Cadence xuất phát từ chu kỳ hoàn thành bài Writing.
- [x] Activation, NSM, leading indicators, counter-metric và retention có thể tính được.
- [x] Loop có hai chu kỳ và metric hypothesis.
- [x] Mỗi event tracking map về ít nhất một metric.
- [x] Có acceptance criteria chống ghi event khi hành vi chưa hoàn tất hoặc bị trùng.