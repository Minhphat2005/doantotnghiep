# Theo dõi tiến độ đồ án tốt nghiệp – Smart Learning Assistant

Tài liệu này là nơi ghi lại tiến độ, kết quả, vấn đề phát sinh và kế hoạch tiếp theo của đồ án.

## 1. Thông tin dự án

- **Tên dự án:** Smart Learning Assistant
- **Ứng dụng Android:** Java + XML
- **Backend:** Python + FastAPI
- **Dịch vụ Firebase dự kiến sử dụng:**
  - Firebase Authentication: xác thực người dùng
  - Cloud Firestore: lưu dữ liệu nghiệp vụ
  - Firebase Storage: lưu trữ tài liệu PDF/DOCX
- **AI:** FastAPI xử lý nghiệp vụ AI/RAG

## 2. Trạng thái tổng quan

| Hạng mục | Trạng thái | Ghi chú |
|---|---|---|
| Phân tích yêu cầu | Chưa cập nhật | Các chức năng đã được phác thảo, cần chốt đặc tả |
| Thiết kế kiến trúc hệ thống | Đang thực hiện | Đã thống nhất Android – FastAPI – Firebase; cần hoàn thiện tài liệu |
| Android – giao diện và chức năng | Chưa bắt đầu | Chưa có mã nguồn Android trong repository |
| Backend – FastAPI | Đang thực hiện | Đã tạo skeleton và health endpoint; chưa chạy kiểm thử thực tế |
| Firebase – Authentication | Chưa bắt đầu | Chưa cấu hình Firebase project/service account |
| Firebase – Firestore | Chưa bắt đầu | Đã có mô hình dữ liệu dự kiến, chưa triển khai |
| Firebase – Storage | Chưa bắt đầu | Chưa cấu hình bucket và luồng upload |
| AI/RAG | Chưa bắt đầu | Chưa tích hợp Gemini và ChromaDB |
| Kiểm thử và hoàn thiện | Chưa bắt đầu | Chưa có kiểm thử |
| Báo cáo và tài liệu | Đang thực hiện | Có tài liệu theo dõi tiến độ; cần bổ sung đặc tả và thiết kế |

**Quy ước trạng thái:** Chưa bắt đầu · Đang thực hiện · Hoàn thành · Đang gặp vấn đề · Tạm hoãn

## 3. Nhật ký tiến độ

Ghi mới nhất lên đầu bảng. Mỗi bản ghi nên nêu rõ việc đã làm và kết quả có thể kiểm chứng.

| Ngày | Hạng mục | Công việc đã thực hiện | Kết quả / commit / bằng chứng | Vấn đề còn tồn tại | Việc tiếp theo |
|---|---|---|---|---|---|
| 2026-12-03 | Backend – khởi tạo | Tạo cấu trúc FastAPI, cấu hình môi trường, CORS, root endpoint, health endpoint, requirements và hướng dẫn chạy | Commit [a8d7e80](https://github.com/Minhphat2005/doantotnghiep/commit/a8d7e807ff18a4bc616d8b6ea304bcf3cb18614c); đã xác minh các tệp xuất hiện trên nhánh main | Chưa cài dependencies hoặc chạy server; Firebase/Gemini chưa cấu hình | Người dùng chạy thử backend local; sau đó bổ sung Firebase Admin và xác minh Firebase ID Token |
| 2026-12-03 | Khởi tạo theo dõi | Tạo tài liệu theo dõi tiến độ trong repository | Có file docs/TIEN_DO.md | Chưa cập nhật tiến độ triển khai thực tế | Ghi lại công việc đã hoàn thành và kế hoạch gần nhất |

## 4. Mẫu cập nhật cho mỗi phiên làm việc

Sao chép mẫu dưới đây và thêm một mục mới vào đầu phần **Nhật ký tiến độ**.

### Ngày: YYYY-MM-DD

- **Hạng mục:**
- **Mục tiêu phiên làm việc:**
- **Công việc đã thực hiện:**
  -
- **Kết quả đạt được:**
  -
- **Commit / Pull Request / đường dẫn liên quan:**
- **Vấn đề hoặc lỗi gặp phải:**
- **Cách xử lý / hướng giải quyết:**
- **Kế hoạch tiếp theo:**

## 5. Công việc cần theo dõi

- [ ] Hoàn thiện và xác nhận yêu cầu chức năng
- [ ] Chốt kiến trúc và luồng dữ liệu Android – FastAPI – Firebase
- [ ] Chạy thử skeleton FastAPI và xác minh health endpoint
- [ ] Thiết lập Firebase Authentication
- [ ] Thiết kế cấu trúc Cloud Firestore
- [ ] Thiết lập Firebase Storage cho tài liệu
- [ ] Xây dựng và kiểm thử API FastAPI
- [ ] Tích hợp chức năng AI/RAG
- [ ] Kết nối ứng dụng Android với backend và Firebase
- [ ] Kiểm thử tích hợp, sửa lỗi và đánh giá
- [ ] Hoàn thiện báo cáo đồ án và hướng dẫn sử dụng

## 6. Quy tắc cập nhật

1. Cập nhật nhật ký sau mỗi phiên làm việc có kết quả đáng kể.
2. Ghi rõ kết quả thực tế; không đánh dấu hoàn thành nếu chưa kiểm thử hoặc chưa có bằng chứng.
3. Liên kết commit, Pull Request, issue hoặc tài liệu liên quan khi có.
4. Khi trạng thái một hạng mục thay đổi, cập nhật cả bảng **Trạng thái tổng quan**.
5. Ghi vấn đề đang chặn tiến độ và việc cần làm tiếp theo để dễ dàng tiếp tục ở phiên sau.
