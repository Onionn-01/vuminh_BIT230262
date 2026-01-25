# vuminh_BIT230262
<img width="1904" height="902" alt="image" src="https://github.com/user-attachments/assets/46816913-44be-4e67-8b8e-ab9f4d1c8c3a" />

# bai_tap_bai_doc_04
# Báo cáo Kiểm thử Hiệu năng với JMeter

## 1. Thông tin chung
- **Website kiểm thử:** t1.fan / t1a.gg
- **Công cụ:** Apache JMeter
- **Môi trường:** Java 1.8.0_401

## 2. Kịch bản kiểm thử (Thread Groups)
| Kịch bản | Số lượng Threads | Ramp-up | Thời gian/Lặp | Hành vi |
| :--- | :--- | :--- | :--- | :--- |
| **Basic_Test** | 10 | 1s | 5 loops | Truy cập trang chủ |
| **Load_Test** | 50 | 30s | 1 loop | Truy cập trang chủ |
| **Custom_Test** | 20 | 1s | 60s (Duration) | Truy cập Membership & Content |

## 3. Kết quả kiểm thử (Summary Report)
Dưới đây là các chỉ số thu được sau khi chạy lần lượt 3 kịch bản:

- **Tổng số mẫu (Samples):** 120
- **Thời gian phản hồi trung bình (Average):** 315 ms
- **Thời gian phản hồi lâu nhất (Max):** 1323 ms
- **Tỉ lệ lỗi (Error %):** 0.00%
- **Thông lượng (Throughput):** 3.5 requests/sec

## 4. Phân tích và Kết luận
- **Độ ổn định:** Với tỉ lệ lỗi 0.00%, website `t1.fan` hoạt động rất tốt dưới mức tải giả lập (tối đa 50 users cùng lúc).
- **Hiệu năng:** Thời gian phản hồi trung bình (~315ms) nằm trong ngưỡng lý tưởng cho trải nghiệm người dùng (dưới 500ms).
- **Kết luận:** Hệ thống hiện tại đáp ứng tốt các yêu cầu trong kịch bản kiểm thử. Không phát hiện điểm nghẽn (bottleneck) về hiệu năng.
