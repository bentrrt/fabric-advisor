---
title: "Worklog Tuần 12"
date: 2026-12-24
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

## Mục tiêu tuần 12
Xử lý API secret an toàn, không mã hóa cứng thông tin xác thực trong ứng dụng và kiểm tra toàn bộ thiết lập hoạt động.

## Công việc cần thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Thứ Năm, 24/12/2026 | Rà soát cách ứng dụng sử dụng API secret và xác định các điểm xử lý chưa an toàn. | 24/12/2026 | 24/12/2026 | Repository dự án và ghi chú làm việc nhóm |
| Thứ Sáu, 25/12/2026 | Lưu API secret an toàn bằng AWS Systems Manager Parameter Store SecureString. | 25/12/2026 | 25/12/2026 | [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) và tài liệu dự án |
| Thứ Hai, 28/12/2026 | Cập nhật cấu hình ứng dụng để lấy API secret khi chạy thay vì mã hóa cứng. | 28/12/2026 | 28/12/2026 | Repository dự án và ghi chú triển khai |
| Thứ Ba, 29/12/2026 | Kiểm tra toàn bộ thiết lập gồm website, truy cập API, tham số và secret. | 29/12/2026 | 29/12/2026 | Ghi chú triển khai dự án và ghi chú làm việc nhóm |
| Thứ Tư, 30/12/2026 | Xác minh ứng dụng truy cập secret an toàn và ghi lại thiết lập. | 30/12/2026 | 30/12/2026 | Tài liệu dự án và blog AWS Study Group |
| Thứ Năm, 31/12/2026 | Rà soát cấu hình cuối cùng và ghi lại kết quả kiểm tra toàn bộ thiết lập. | 31/12/2026 | 31/12/2026 | Ghi chú dự án cuối, ghi chú họp nhóm và tài liệu báo cáo thực tập |

## Kết quả đạt được trong tuần 12
Xử lý API secret an toàn và không mã hóa cứng thông tin xác thực trong ứng dụng. Thực hành quản lý secret an toàn và kiểm tra toàn bộ thiết lập hoạt động.

## Điểm cần cải thiện
Không ghi nhận điểm yếu đáng kể trong tuần này.
