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
  <hình ảnh QUÁ TRÌNH  TEST:
  <img width="1913" height="1047" alt="image" src="https://github.com/user-attachments/assets/12f154fe-03f4-4aa1-bd68-b7887b9f8d0f" /> (sever_name)
  <img width="1907" height="1048" alt="image" src="https://github.com/user-attachments/assets/8330d053-5bb6-4940-98d6-1e6a77225c87" /> (thread _group1)
  <img width="1914" height="1045" alt="image" src="https://github.com/user-attachments/assets/8d8c8f84-4505-4694-9bfe-329ac3c984c2" /> (GET_TrangChu)
  <img width="1913" height="1046" alt="image" src="https://github.com/user-attachments/assets/d0fa72ff-65f4-45a9-9296-de81b353b440" /> (thread _group2)
  <img width="1907" height="1009" alt="image" src="https://github.com/user-attachments/assets/f0e9f74a-c041-4ce1-8782-5b0da8fdc0d5" /> (GET_Membership)
  <img width="1914" height="1011" alt="image" src="https://github.com/user-attachments/assets/c51e0026-77bf-41b2-b605-b1f40fbd7eb1" /> (thread _group3)
  <img width="1911" height="1015" alt="image" src="https://github.com/user-attachments/assets/56a954d1-c579-4079-8b79-ef9280a8c6f5" /> (GET_Content)
  <img width="1916" height="1012" alt="image" src="https://github.com/user-attachments/assets/2fb6b4cd-cd67-42ca-9388-35f62022f7f9" /> (summary_report)
  <img width="1915" height="1023" alt="image" src="https://github.com/user-attachments/assets/96882108-dc67-4b0f-8287-9ddb033a4a04" /> (resoult_tree)
 >
