# Cách thực hiện tấn công DoS TCP SYN Flood và phát hiện bằng Wireshark - Kali Linux hping3

Tấn công DoS rất dễ thực hiện, có thể gây ra thời gian ngừng hoạt động nghiêm trọng và không phải lúc nào cũng dễ nhận biết. Trong một cuộc tấn công SYN Flood , kẻ xấu lợi dụng cơ chế bắt tay 3 chiều của giao thức TCP để nhanh chóng gây gián đoạn dịch vụ và mạng , cuối cùng dẫn đến Tấn công Từ chối Dịch vụ (DoS) . Loại tấn công này có thể dễ dàng khiến quản trị viên bất ngờ và khó phát hiện.

## Cơ chế hoạt động: Từ "Bắt tay" đến "Tấn công"

Để hiểu cách tấn công, trước hết chúng ta cần hiểu cách kết nối mạng TCP hoạt động trong điều kiện bình thường

### Quy trình Bắt tay ba bước (TCP 3-Way Handshake)

![alt text](image.png)

Khi một máy khách (Client) muốn kết nối với máy chủ (Server) (ví dụ: truy cập web), chúng phải thực hiện một quy trình chào hỏi gồm 3 bước:

- Bước 1 (SYN): Khách gửi một gói tin có cờ SYN (Synchronize) đến máy chủ để yêu cầu kết nối.

- Bước 2 (SYN-ACK): Máy chủ nhận được, ghi nhận yêu cầu và gửi lại gói tin SYN-ACK (Synchronize-Acknowledge) để đồng ý. Lúc này, máy chủ sẽ dành riêng một phần tài nguyên (RAM) để chờ phản hồi tiếp theo.

- Bước 3 (ACK): Khách nhận được đồng ý, gửi lại gói tin ACK (Acknowledge) để xác nhận. Kết nối chính thức được thiết lập.

## Tấn công SYN Flood diễn ra như thế nào?

Trong đợt tấn công SYN , kẻ tấn công gửi một lượng lớn gói tin SYN đến máy chủ bằng cách sử dụng địa chỉ IP giả mạo khiến máy chủ gửi phản hồi (SYN-ACK) và để các cổng của nó mở một nửa, chờ phản hồi từ máy chủ không tồn tại:

![alt text](image-1.png)

Trong một cuộc tấn công trực tiếp đơn giản hơn (không sử dụng giả mạo IP), kẻ tấn công sẽ chỉ cần sử dụng các quy tắc tường lửa để loại bỏ các gói SYN-ACK trước khi chúng đến được đích. Bằng cách làm ngập mục tiêu bằng các gói SYN và không phản hồi ( ACK ), kẻ tấn công có thể dễ dàng làm quá tải tài nguyên của mục tiêu. Trong trạng thái này, mục tiêu sẽ gặp khó khăn trong việc xử lý lưu lượng, từ đó làm tăng mức sử dụng CPU và bộ nhớ, cuối cùng dẫn đến cạn kiệt tài nguyên (CPU và RAM). Lúc này, máy chủ sẽ không còn khả năng đáp ứng các yêu cầu hợp lệ của máy khách và cuối cùng dẫn đến Từ chối Dịch vụ

### Cách thực hiện tấn công TCP SYN Flood bằng Kali Linux và hping3

Cài đặt hping3 trong bản phân phối Linux hiện có của họ bằng lệnh:

```
sudo apt-get install hping3
```

Trong hầu hết các trường hợp, kẻ tấn công sẽ sử dụng hping hoặc một công cụ khác để giả mạo địa chỉ IP ngẫu nhiên, vì vậy đó là điều chúng ta sẽ tập trung vào. Dòng bên dưới cho phép chúng ta bắt đầu và hướng cuộc tấn công SYN Flood đến mục tiêu (192.168.182.135): 

```
hping3 -c 15000 -d 120 -S -w 64 -p 80 --flood --rand-source 192.168.182.135
```

![alt text](image-3.png)

Chúng ta hãy giải thích chi tiết lệnh trên:

Lệnh trên đang gửi `15000` gói tin (`-c 15000`) với kích thước `120 byte` (`-d 120`) mỗi gói. Lệnh trên chỉ định rằng Cờ SYN (`-S`) phải được bật, với window size TCP là `64` (`-w 64`). Để hướng cuộc tấn công đến máy chủ web HTTP của nạn nhân, Lệnh trên chỉ định cổng `80` (`-p 80`) và sử dụng cờ `--flood` để gửi gói tin nhanh nhất có thể. Như bạn mong đợi, cờ `--rand-source` tạo ra các địa chỉ IP giả mạo để che giấu nguồn thực sự và tránh bị phát hiện, nhưng đồng thời ngăn chặn các gói tin trả lời SYN-ACK của nạn nhân đến tay kẻ tấn công.

CPU của máy nạn nhân trước khi bị tấn công:

![alt text](image-4.png)

CPU của máy nạn nhân sau khi bị tấn công:

![alt text](image-2.png)

## Cách phát hiện tấn công SYN Flood bằng Wireshark

Dấu hiệu rõ ràng nhất là số lượng lớn các gói tin SYN được gửi đến máy tính Windows 10 của nạn nhân là rất lớn.

Tuy nhiên, ngay lập tức, ta có thể nhận thấy sự khởi đầu của cuộc tấn công bằng một luồng lưu lượng TCP khổng lồ. Chúng ta có thể lọc các gói SYN không cần xác nhận bằng bộ lọc sau: `tcp.flags.syn == 1 và tcp.flags.ack == 0`

![alt text](image-6.png)

Như bạn thấy, có một lượng lớn gói tin SYN với rất ít sự thay đổi theo thời gian. Mỗi gói tin SYN cho thấy nó đến từ một địa chỉ IP nguồn khác nhau với cổng đích là `80` (HTTP), cùng độ dài `120` và window size `64`. Khi chúng ta lọc bằng `tcp.flags.syn == 1 and tcp.flags.ack == 1`, chúng ta có thể thấy số lượng SYN/ACK tương đối nhỏ hoặc không có phản hồi tương xứng so với lượng SYN gửi đến. Điều này chứng tỏ máy chủ đang bị ngợp. Một dấu hiệu chắc chắn của một cuộc tấn công TCP SYN.

![alt text](image-7.png)

Chúng ta cũng có thể xem biểu đồ của Wireshark để thấy rõ sự gia tăng lưu lượng. **I/O Graphs** có thể được tìm thấy thông qua `menu Statistics > I/O Graphs`. Biểu đồ cho thấy sự gia tăng đột biến về tổng số gói tin:

![alt text](image-8.png)

Bằng cách loại bỏ bộ lọc và mở **protocol hierarchy statistics**, chúng ta cũng có thể thấy rằng có một số lượng lớn các gói tin TCP bất thường:

![alt text](image-9.png)

Tất cả các số liệu này đều chỉ ra một cuộc tấn công SYN Flood. Bằng cách sử dụng Wireshark, chúng ta có thể chắc chắn rằng có kẻ xấu và thực hiện các bước để khắc phục.