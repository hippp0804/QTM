Đề bài tập lớn: Cấu hình hệ thống mạng theo sơ đồ mô phỏng
1. Mục tiêu
- Vận dụng kiến thức về chia mạng con và quy hoạch địa chỉ IP.
- Thực hành cấu hình VLAN và Trunking trên Switch Layer 2.
- Thực hành cấu hình định tuyến giữa các LAN.
- Thực hành cấu hình định tuyến giữa các VLAN trên Router.
- Cấu hình các dịch vụ mạng cơ bản: DHCP, DNS, Email, Web, TFTP
- Thực hành các bước bảo mật thiết bị cơ bản.
2. Sơ đồ mạng và yêu cầu chung
Giả thiết hệ thống mạng của Trường Đại học ABC gồm có 5 khu thể hiện như sơ
đồ trong file Final_lab_2025-11-08.pkt: một khu giảng đường (LAN-1), một khu thư
viện (LAN-2), một khu vực máy chủ riêng (LAN-3) và một khu vực máy chủ công khai
(LAN-4), một khu phòng ban (LAN-5, được chia thành 3 VLAN cho 3 phòng ban). Bạn
là Quản trị viên mạng được giao nhiệm vụ cấu hình cho hệ thống mạng để đảm bảo các
yêu cầu sau:
- Phân đoạn mạng: Các phòng ban phải được chia tách vào các VLAN riêng biệt để
tăng cường bảo mật và hiệu suất.
- Kết nối: các khu vực có khả năng giao tiếp với nhau và có thể truy cập ra Internet.
- Quản lý IP: Việc cấp phát IP cho các máy tính được cấp phát tĩnh hoặc tự động (như
mô tả trên sơ đồ mạng).
3. Yêu cầu chi tiết
a. Quy hoạch địa chỉ IP
Sử dụng dải địa chỉ 10.X.16.0/21 làm không gian địa chỉ IPv4 chính cho toàn công ty.
Lưu ý: X trong Ipv4 và Ipv6 là số thứ tự của sinh viên trong danh sách.
- Địa chỉ IPv4 và IPv6 cấp phát cho các khu vực mạng theo yêu cầu sau:

| Mạng | IPv4 | Số hosts | IPv6 |
|-----|------|----------|------|
| LAN-1 | 10.X.16.0/21 | 500 | Không có |
| LAN-2 | 10.X.16.0/21 | 300 | 2025:CAFE:4:X::/64 |
| VLAN10 | 10.X.16.0/21 | 200 | 2025:CAFE:1:X::/64 |
| VLAN20 | 10.X.16.0/21 | 110 | 2025:CAFE:2:X::/64 |
| VLAN30 | 10.X.16.0/21 | 88 | 2025:CAFE:3:X::/64 |
| LAN-3 | 10.X.16.0/21 | 100 | 2025:CAFE:10:X::/64 |
| LAN-4 | 10.X.16.0/21 | 50 | 2025:CAFE:20:X::/64 |
| WAN-1 | 10.X.16.0/21 | 2 | 2025:CAFE:100:X::/64 |
| WAN-2 | 200.20.188.8/30 | 2 | 2025:CAFE:200:X::/64 |
| WAN-3 | 10.X.16.0/21 | 2 | 2025:CAFE:300:X::/64 |


- Tiến hành chia mạng 10.X.16.0/21 thành các mạng con và thiết kế bảng địa chỉ
IP chi tiết cho các mạng con trong sơ đồ (Subnet, Subnet Mask, Dải IP cấp phát,
Default Gateway).
b. Cấu hình thông tin cho các thiết bị theo bảng dưới đây
- Đặt hostname và Banner motd cho các Router và Switch.
- Đặt mật khẩu cho Router và Switch:
o Cấu hình mật khẩu để truy cập vào user EXEC mode: cho line console và
line vty (để quản trị qua Telnet/SSH),
o Cấu hình mật khẩu để truy cập vào privileged EXEC mode,
o Mã hóa tất cả mật khẩu dạng plain-text


| Thiết bị | Hostname | Banner MOTD | Interface | Description | Password |
|--------|---------|-------------|-----------|-------------|----------|
| Thuvien | Thuvien | Day la router tai Thu vien | Se0/0/0 | Connect to Toa-C5 | Enable secret: `tlu2025`<br>Console: `tlu2025`<br>Line vty 0–15: `tlu2025`<br>SSH: `tlu2025` |
| Thuvien | Thuvien | Day la router tai Thu vien | Gig0/0/0 | Connect to Sw5 | Như trên |
| Toa-C5 | Toa-C5 | Day la router tai C5 | Se0/0/0 | Connect to Toa-A1 | Enable/Console/VTY/SSH: `tlu2025` |
| Toa-C5 | Toa-C5 | Day la router tai C5 | Se0/0/1 | Connect to Thuvien | Như trên |
| Toa-C5 | Toa-C5 | Day la router tai C5 | Gig0/0 | Connect to Sw1 | Như trên |
| Toa-C5 | Toa-C5 | Day la router tai C5 | Gig0/1 | Connect to Sw4 | Như trên |
| Toa-A1 | Toa-A1 | Day la router tai A1 | Se0/0/0 | Connect to Toa-C5 | Enable/Console/VTY/SSH: `tlu2025` |
| Toa-A1 | Toa-A1 | Day la router tai A1 | Se0/0/1 | Connect to ISP Router | Như trên |
| Toa-A1 | Toa-A1 | Day la router tai A1 | Gig0/0 | Connect to Sw2 | Như trên |
| Toa-A1 | Toa-A1 | Day la router tai A1 | Gig0/1 | Connect to Sw3 | Như trên |
| ISP-Router | ISP-Router | Day la ISP router | Se0/0/0 | Connect to Toa-A1 | — |
| Sw1 | Sw1 | Day la Sw1 | Gig0/1 | Connect to Toa-C5 | — |
| Sw2 | Sw2 | Day la Sw2 | Gig0/1 | Connect to Toa-A1 | — |
| Sw3 | Sw3 | Day la Sw3 | Gig0/1 | Connect to Toa-A1 | — |
| Sw4 | Sw4 | Day la Sw4 | Gig0/1 | Connect to Toa-C5 | — |
| Sw5 | Sw5 | Day la Sw5 | Gig0/1 | Connect to Thuvien | — |
| Sw6 | Sw6 | Day la Sw6 | F0/24 | Connect to Sw3 | — |


c. Cấu hình địa chỉ IP, VLAN, định tuyến giữa các LAN và VLAN, dịch vụ
- Hãy bổ sung địa chỉ IPv4 và IPv6 theo quy hoạch mà bạn đã thực hiện đối với các
giao diện của Router còn thiếu trong bảng sau:

Bảng Router & Interface & Dịch vụ
## Cấu hình Router và định tuyến

| Thiết bị | Interface | IPv4 / IPv6 | Dịch vụ |
|--------|----------|-------------|---------|
| Thuvien | Se0/0/0 | Theo quy hoạch | Định tuyến động OSPF<br>Định tuyến tĩnh (default route ra Internet) |
| Thuvien | Gig0/0/0 | Theo quy hoạch | Kết nối LAN |
| Toa-C5 | Se0/0/0 | Theo quy hoạch | Định tuyến động OSPF |
| Toa-C5 | Se0/0/1 | Theo quy hoạch | Định tuyến tĩnh (default route ra Internet) |
| Toa-C5 | Gig0/0 | Theo quy hoạch | Kết nối Switch |
| Toa-C5 | Gig0/1 | Theo quy hoạch | Kết nối Switch |
| Toa-A1 | Se0/0/0 | Theo quy hoạch | Định tuyến động OSPF<br>Định tuyến tĩnh (default route ra Internet) |
| Toa-A1 | Se0/0/1 | Theo quy hoạch | Kết nối ISP Router |
| Toa-A1 | Gig0/0 | Theo quy hoạch | Kết nối Switch |
| Toa-A1 | Gig0/1 | Theo quy hoạch | Kết nối Switch |
| ISP-Router | Se0/0/0 | Theo ISP | Cấu hình kết nối Internet |


Bảng Switch – VLAN – Trunking
## Cấu hình VLAN và Trunking trên Switch

| Switch | Mode | Interface | VLAN | Mô tả |
|------|------|-----------|------|------|
| Sw3 | VTP Server | Fa0/1–10 | VLAN10 | Phòng Đào tạo |
| Sw3 | VTP Server | Fa0/11–19 | VLAN20 | Phòng Kế toán |
| Sw3 | VTP Server | Fa0/20–23 | VLAN30 | Phòng Hành chính |
| Sw3 | Trunk | Fa0/24, Gig0/1 | Trunk | Kết nối trunk |
| Sw6 | VTP Client | Fa0/1–10 | VLAN10 | Phòng Đào tạo |
| Sw6 | VTP Client | Fa0/11–19 | VLAN20 | Phòng Kế toán |
| Sw6 | VTP Client | Fa0/20–23 | VLAN30 | Phòng Hành chính |
| Sw6 | Trunk | Fa0/24 | Trunk | Kết nối trunk |


Bảng PC & Email
## Cấu hình máy trạm (PC)

| PC | IPv4 | Thông tin |
|---|-----|----------|
| PC.Student | DHCP | Name: Student<br>Username: `student`<br>Password: `123`<br>Email: student@mail.abc.edu.com |
| PC.Admin | DHCP | Máy quản trị |
| PC.Tech | +33 | Username: `tech`<br>Password: `321`<br>Email: tech@mail.abc.edu.com |
| PC.Hanhchinh-1 | +10 | VLAN30 |
| PC.Hanhchinh-2 | +24 | VLAN30 |
| PC.Daotao-1 | +30 | Username: `daotao`<br>Password: `321`<br>Email: daotao@mail.abc.edu.com |
| PC.Daotao-2 | +45 | VLAN10 |
| PC.Ketoan-1 | +20 | VLAN20 |
| PC.Ketoan-2 | +25 | VLAN20 |
| PC.Ketoan-3 | +21 | VLAN20 |


Bảng Server & Dịch vụ mạng
## Cấu hình Server và dịch vụ mạng

| Server | IP | Dịch vụ |
|------|----|--------|
| abc.edu.vn | +10 | Web Server (abc.edu.vn) |
| mail.abc.edu.vn | +20 | Mail Server<br>Username: student / 123<br>Username: daotao / 321 |
| DNS | +10 | Phân giải tên miền<br>mail.abc.edu.vn<br>abc.edu.vn |
| DHCP | +5 | Cấp phát IP động |
| TFTP | +20 | Dịch vụ truyền file TFTP |


- Cấp phát IP cho các máy tính (cấp phát tĩnh hoặc tự động như mô tả trên sơ đồ
mạng).
- Cấu hình địa chỉ IP cho các giao diện của các Router.
- Cấu hình VLAN, Trunking trên Switch Layer 2.
- Cấu hình định tuyến giữa các VLAN trên Router Toa-A1.
- Thực hành cấu hình định tuyến giữa các LAN.
- Cấu hình định tuyến mặc định để trỏ ra ngoài Internet
- Cấu hình các dịch vụ mạng cơ bản: DHCP, DNS, Email, Web, TFTP


d. Cấu hình bảo mật với ACL
Cấu hình ACL để kiểm soát truy cập
- Cấm LAN-1 truy cập (ví dụ: ping) đến VLAN-30 Hanhchinh và VLAN-20
Ketoan.
- Cho phép LAN-2 truy cập mọi nơi.
- Cấm PC Student trong LAN-1 truy cấp đến server TFTP trong khu private server.
e. Yêu cầu nâng cao
- Cấu hình SSH để quản trị thiết bị an toàn cho phép từ xa vào private server từ PC
Tech.
4. Kiểm tra và xác minh
Sinh viên phải thực hiện các bài kiểm tra sau và chụp ảnh màn hình đưa vào trong báo
cáo để chứng minh:
- Kiểm tra thông tin bảng định tuyến trên các router.
- Kiểm tra thông tin các VLAN trên các Switch.
- Kiểm tra DHCP: Các PC trong LAN-1 phải nhận được IP động chính xác.
- Kiểm tra kết nối nội bộ VLAN: Ping thành công giữa 2 PC trong cùng một VLAN.
- Kiểm tra kết nối liên VLAN (Inter-VLAN): Ping thành công giữa các PC ở các
VLAN khác nhau.
- Kiểm tra kết nối Internet: Ping từ bất kỳ PC nào ra địa chỉ cổng S0/0/0 của ISP
Router (Router nhà cung cấp internet) phải thành công.
- Kiểm tra truy cập từ PC.Daotao-1 đến web: abc.edu.vn
5
- Kiểm tra kết quả gửi mail thông qua mô phỏng gửi mail từ PC.Student đến
PC.Daotao-1 và gửi mail từ PC.Tech đến PC.Student.
- Kiểm tra hoạt động của ACL.
5. Yêu cầu nộp bài
Sinh viên nộp:
- 01 File mô phỏng Packet Tracer (đặt tên theo định dạng STT_Họ-tên_MSSV.pkt):
Đã hoàn thành cấu hình, mô tả rõ ràng các thiết bị và dải mạng đã quy hoạch trên
sơ đồ.
- 01 File báo cáo (.doc hoặc .docx). Đặt tên theo định dạng STT_Họ-tên_MSSV.docx.
- 01 quyển báo cáo (in từ file báo cáo có bìa cứng)
o Sơ đồ mạng (có thể chụp từ Packet Tracer).
o Bảng kế hoạch địa chỉ IP (đã điền đầy đủ).
o Trình bày và giải thích các bước cấu hình chính.
o Kết quả kiểm tra (chụp ảnh màn hình các lệnh ping, ipconfig, show... như yêu
cầu ở Mục 4).

