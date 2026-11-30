BM02/PTPM



TÀI LIỆU ĐẶC TẢ CHỨC NĂNG HỆ THỐNG
NÂNG CẤP  HỆ THỐNG NOTI HUB TẬP TRUNG



















 
BẢNG THEO DÕI THAY ĐỔI TÀI LIỆU
Phiên bản	Thời gian	Nội dung 
01	01/2025	Xây mới hệ thống Noti Hub
02	09/2025	- Chỉnh sửa nguyên tắc chặn độ dài khi gửi SMS
- Truyền thông tin nhà mạng cho đối tác khi gửi SMS
- Bổ sung thêm gửi CC, BCC khi gửi Email
- Bố sung tính năng gửi file đính kèm khi gửi Email
03	20/2026	- Nâng cấp API đăng ký Profile – NTF-PRODUCER
- Bổ sung API đăng ký Profile theo lô – NTF-PRODUCER
- Xử lý dữ liệu data đi kèm Profile – NTF-CONSUMER-RAW
- Tách Kafka Topic theo mã Template – NTF -WEBHOOK-DYNAMIC
		
		
		
		
		
		
		
		
		
		

MỤC LỤC
I.	GIỚI THIỆU CHUNG	4
1.	Mục đích yêu cầu	4
2.	Phạm vi triển khai	4
3.	Nhận diện đánh giá rủi ro khi triển khai (nếu có).	5
4.	Các thuật ngữ viết tắt	6
II.	YÊU CẦU CHỨC NĂNG	7
1.	Danh sách các chức năng	7
2.	Nâng cấp màn hình tìm kiếm lịch sử tin nhắn	7
2.1.	Mục đích	7
2.2.	Yêu cầu	7
2.3.	Màn hình dự kiến	8
3.	Nâng cấp API đăng ký Profile – NTF-PRODUCER	8
3.1.	Mục đích	8
3.2.	Nội dung yêu cầu	8
4.	Bổ sung API đăng ký Profile theo lô – NTF-PRODUCER	9
4.1.	Mục đích	9
4.2.	Nội dung yêu cầu	9
5.	Xử lý dữ liệu data đi kèm Profile – NTF-CONSUMER-RAW	10
5.1.	Mục đích yêu cầu	10
5.2.	Yêu cầu chức năng	10
6.	Tách Kafka Topic theo mã Template – NTF -WEBHOOK-DYNAMIC	10
6.1.	Mục đích yêu cầu	10
6.2.	Yêu cầu chức năng	11
7.	Bổ sung trường thông tin mô tả vào màn hình thêm mới,chỉnh sửa template NTF-UI	11
7.1.	Mục đích yêu cầu	11
7.2.	Yêu cầu chức năng	11
7.3.	Màn hình dự kiến	11
III.	KẾ HOẠCH VÀ NHÂN SỰ THAM GIA	12

 
I.	GIỚI THIỆU CHUNG
1.	Mục đích yêu cầu
Nâng cấp và tối ưu hệ thống NotiHub nhằm nâng cao hiệu quả xử lý, tăng tính linh hoạt, cải thiện khả năng tra cứu và đảm bảo tính ổn định của hệ thống.
•	Nâng cao khả năng tra cứu: Mở rộng chức năng tìm kiếm lịch sử tin nhắn, bổ sung các điều kiện tìm kiếm nhằm hỗ trợ người dùng tra cứu thông tin nhanh chóng và linh hoạt hơn. 
•	Mở rộng khả năng cấu hình Profile: Bổ sung các thông tin CC, BCC, data vào API đăng ký Profile, đáp ứng các nhu cầu nghiệp vụ đa dạng, bổ sung api đăng ký theo lô giảm rủi ro call nhiều lần đăng ký 
•	Nâng cao khả năng xử lý dữ liệu: Hỗ trợ xử lý và trộn dữ liệu data đi kèm Profile trong quá trình tạo nội dung thông báo. 
•	Nâng cao tính ổn định và khả năng phân luồng: Phân tách Kafka topic theo mã Template đối với các dịch vụ ưu tiên, hạn chế ảnh hưởng lẫn nhau giữa các luồng xử lý. 
•	Hỗ trợ quản lý thay đổi template:Bổ sung cột mô tả trong màn hình thêm mới,chỉnh sửa template để lưu lại thông tin update template theo change…. 
2.	Phạm vi triển khai
Phạm vi triển khai bao gồm việc nâng cấp các chức năng liên quan đến quản lý Template, Profile, xử lý dữ liệu, gửi thông báo và tra cứu lịch sử trên hệ thống NotiHub.
2.1.	 Màn hình tìm kiếm lịch sử tin nhắn 
•	Bổ sung các điều kiện tìm kiếm. 
•	Cải thiện khả năng tra cứu và lọc lịch sử gửi thông báo. 
2.2.	 NTF-PRODUCER 
•	Nâng cấp API đăng ký Profile. 
•	Bổ sung thông tin CC, BCC và data đi kèm Profile. 
•	Bổ sung api đăng ký profile theo lô
2.3.	 NTF-CONSUMER-RAW 
•	Bổ sung xử lý dữ liệu data đi kèm Profile. 
•	Thực hiện trộn dữ liệu vào quá trình xử lý nội dung thông báo theo cấu hình. 
2.4.	 Cấu hình Template 
•	Bổ sung trường mô tả khi thêm mới hoặc chỉnh sửa để lưu thông tin mô tả hoặc change id mỗi lần apply. 
2.5.	NTF -WEBHOOK-DYNAMIC
•	Tách Kafka topic theo mã Template đối với các dịch vụ ưu tiên cao không được phép delay quá lâu. 
•	Đảm bảo các luồng xử lý được phân tách, hạn chế ảnh hưởng chéo giữa các dịch vụ.
3.	Nhận diện đánh giá rủi ro khi triển khai (nếu có).
Loại rủi ro	Mô tả	Biện pháp	Đơn vị thực hiện
Rủi ro dữ liệu	Dữ liệu data đi kèm Profile có thể thiếu, null hoặc không đúng định dạng khi thực hiện trộn vào Template.	Xác định rule mapping dữ liệu; bổ sung validation và xử lý các trường hợp dữ liệu không hợp lệ.	BA / NTF Team
Rủi ro Kafka	Việc tách Kafka topic theo mã Template có thể ảnh hưởng đến tài nguyên Kafka hoặc các Consumer hiện hữu.	Kiểm tra thiết kế topic/partition, đánh giá tải và thực hiện kiểm thử trước khi triển khai Production.	NTF Team / DevOps
Rủi ro tích hợp	Bổ sung cc, bcc, data vào API có thể ảnh hưởng đến các hệ thống đang gọi API hiện tại.	Đảm bảo API tương thích ngược; kiểm thử request có và không có các trường mới.	NTF Team / Đơn vị tích hợp
Rủi ro triển khai	Thay đổi Kafka topic và logic Consumer có thể ảnh hưởng đến các dịch vụ đang hoạt động.	Thực hiện triển khai theo từng bước, kiểm thử trên môi trường Staging và chuẩn bị phương án rollback.	NTF Team / DevOps
4.	Các thuật ngữ viết tắt
STT	Từ viết tắt	Giải thích
1	CNTT	Công nghệ thông tin
2	TTPT	Trung tâm Phát triển
3	TTVH	Trung tâm Vận hành
4	TT ATBM	Trung tâm An toàn bảo mật
 
II.	YÊU CẦU CHỨC NĂNG
1.	Danh sách các chức năng 
STT	Tên chức năng	Mô tả sơ bộ
1	Nâng cấp màn hình tìm kiếm lịch sử tin nhắn	Thêm giá trị tìm kiếm, tăng khả năng lọc tin nhắn
2	Nâng cấp API đăng ký Profile – NTF-PRODUCER	Cho phép truyền thêm thông tin người nhận và dữ liệu động đi kèm Profile: cc, bcc, data

3	Bổ sung API đăng ký Profile theo lô – NTF-PRODUCER	Cho phép đăng ký một danh sách tránh phải gọi đăng ký nhiều lần gây ra rủi ro dữ liệu
4	Xử lý dữ liệu data đi kèm Profile – NTF-CONSUMER-RAW	NTF-CONSUMER-RAW thực hiện lấy và xử lý dữ liệu data đi kèm Profile trong quá trình tạo nội dung thông báo.
5	Tách Kafka Topic theo mã Template – NTF -WEBHOOK-DYNAMIC	Xây dựng thêm tính năng NTF-CONSUMER-WEBHOOK-DYNAMIC để hỗ trợ phân tách Kafka Topic theo mã Template đối với các dịch vụ cần được ưu tiên cao không được phép delay.
6	Bổ sung trường thông tin mô tả vào màn hình thêm mới,chỉnh sửa template NTF-UI	Bổ sung trường ghi chú khi tạo mới, chỉnh sửa mẫu thông báo.
2.	Nâng cấp màn hình tìm kiếm lịch sử tin nhắn
2.1.	Mục đích
Hệ thống NotiHub cần nâng cấp chức năng tìm kiếm lịch sử tin nhắn, cho phép người dùng sử dụng thêm các điều kiện tìm kiếm nhằm hỗ trợ việc tra cứu và kiểm soát lịch sử gửi thông báo.
2.2.	Yêu cầu
•	Bổ sung các trường/điều kiện tìm kiếm theo nhu cầu nghiệp vụ, bao gồm:
- Phương thức gửi
- Template
- Ngày gửi
- Cif
- Từ khóa tìm kiếm
•	Cho phép người dùng kết hợp nhiều điều kiện tìm kiếm bắt buộc phải chọn Phương thức gửi,Template và Ngày gửi.
•	Hệ thống trả về các bản ghi đáp ứng đồng thời các điều kiện tìm kiếm.
•	Các điều kiện tìm kiếm mới không được làm ảnh hưởng đến chức năng tìm kiếm hiện tại.
•	Kết quả tìm kiếm phải hiển thị đầy đủ thông tin cần thiết để người dùng xác định được lịch sử gửi tương ứng.
•	Khi người dùng nhập một hoặc nhiều điều kiện, hệ thống thực hiện lọc dữ liệu theo các điều kiện tương ứng. 
•	Trường hợp không có dữ liệu phù hợp, hệ thống trả về danh sách rỗng và không phát sinh lỗi.
2.3.	Màn hình dự kiến
 
3.	Nâng cấp API đăng ký Profile – NTF-PRODUCER
3.1.	 Mục đích
Nâng cấp API đăng ký Profile trên NTF-PRODUCER để cho phép truyền thêm thông tin người nhận và dữ liệu động đi kèm Profile.
3.2.	Nội dung yêu cầu
Input API đăng ký profile
CURL: {BASE_URL}/nas-producer/api/public/profile/subscribe
Trường	Mô tả	Bắt buộc	Kiểu dữ liệu
cc	Danh sách địa chỉ/người nhận CC	Không	String
bcc	Danh sách địa chỉ/người nhận BCC	Không	String
data	Dữ liệu động đi kèm Profile, phục vụ quá trình xử lý Template	Không	Object
4.	Bổ sung API đăng ký Profile theo lô – NTF-PRODUCER
4.1.	 Mục đích
Xây dựng mới API đăng ký Profile theo lô trên NTF-PRODUCER để cho phép đăng ký một danh sách tránh phải gọi đăng ký nhiều lần gây ra rủi ro dữ liệu.
4.2.	Nội dung yêu cầu
Input API đăng ký profile
CURL: {BASE_URL}/api/public/profile/subscribe/list
Trường	Mô tả	Bắt buộc	Kiểu dữ liệu
cifNo	Mã cif 	Có	String
accountNo	Số tài khoản	Không	String
userId	Username hoặc userId 	Không	String
posCd	Mã ĐVKD ghi nhận	Không	String
appCode	Mã hệ thống trên google fire base	Không	String
channel	Kênh gửi tin nhắn	Có	String
serviceType	Mã dịch vụ,mã template	Có	String
serviceValue	Giá trị “to” có thể Email,SĐT..	Có	String
cc	Danh sách địa chỉ/người nhận CC	Không	String
bcc	Danh sách địa chỉ/người nhận BCC	Không	String
data	Dữ liệu động đi kèm Profile, phục vụ quá trình xử lý Template	Không	Object
active	Trạng thái của Profile	Không	String
createBy	Người thực hiện đăng ký	Có	String
5.	Xử lý dữ liệu data đi kèm Profile – NTF-CONSUMER-RAW
5.1.	 Mục đích yêu cầu
NTF-CONSUMER-RAW thực hiện lấy và xử lý dữ liệu data đi kèm Profile trong quá trình tạo nội dung thông báo.
5.2.	Yêu cầu chức năng
Khi Consumer nhận được thông tin Profile:
Trường hợp 1 – Profile có data:
•	Lấy dữ liệu data từ Profile kết hợp với data từ message gửi sang NTF. 
•	Thực hiện mapping/trộn dữ liệu vào Template. 
•	Sử dụng dữ liệu sau khi trộn để tiếp tục quá trình xử lý và gửi thông báo. 
Trường hợp 2 – Profile không có data:
•	Chỉ sử dụng dữ liệu từ message gửi sang NTF. 
•	Tiếp tục xử lý theo logic hiện tại. 
Trường hợp 3 – data không đầy đủ/không hợp lệ:
•	Thực hiện validation theo rule nghiệp vụ. 
•	Không được làm ảnh hưởng đến các Profile/request khác. 
•	Ghi nhận log để phục vụ việc kiểm tra và xử lý lỗi.
6.	Tách Kafka Topic theo mã Template – NTF -WEBHOOK-DYNAMIC
6.1.	Mục đích yêu cầu
Xây dựng thêm tính năng NTF-CONSUMER-WEBHOOK-DYNAMIC để hỗ trợ phân tách Kafka Topic theo mã Template đối với các dịch vụ cần được ưu tiên cao không được phép delay.
Mục tiêu là hạn chế việc một dịch vụ thông báo thông thường bị lag xử lý chậm hoặc xảy ra sự cố làm ảnh hưởng đến các dịch vụ khác cần gửi phải xếp hàng.
6.2.	Yêu cầu chức năng
•	Xác định mã Template tương ứng với request gửi vào.
•	Đối với Template được cấu hình sử dụng topic riêng, hệ thống đưa message vào Kafka Topic tương ứng.
•	Consumer xử lý message theo từng Topic.
•	Các Topic được phân tách phải đảm bảo khả năng xử lý độc lập.
•	Việc xử lý của một Topic không được làm ảnh hưởng đến khả năng xử lý của các Topic ưu tiên khác.
•	Các Template hiện hữu không thuộc phạm vi phân tách vẫn tiếp tục sử dụng cơ chế hiện tại.
•	Không làm gián đoạn các luồng gửi thông báo đang hoạt động.
•	Có cơ chế giám sát và ghi nhận lỗi đối với từng Topic/Consumer.
7.	Bổ sung trường thông tin mô tả vào màn hình thêm mới,chỉnh sửa template NTF-UI
7.1.	Mục đích yêu cầu
Hiện tại, khi thêm mới hoặc chỉnh sửa Template người thao tác không có trường thông tin mô tả lý do thay đổi hay change apply
7.2.	Yêu cầu chức năng
Tại màn hình cấu hình Template:
•	Bổ sung trường mô tả cho phép người dùng nhập thông tin thay đổi, là trường thông tin không bắt buộc.
7.3.	Màn hình dự kiến
 
 
III.	KẾ HOẠCH VÀ NHÂN SỰ THAM GIA
    STT	Hạng mục công việc	Từ ngày	Đến ngày	Đầu mối nghiệp vụ	Đầu mối ĐVTH
1	Phân tích nghiệp vụ	05/10/2026	08/10/2026	TTPT- Khối CNTT	TTPT- Khối CNTT
2	Lập trình ứng dụng 	09/10/2026	20/10/2026	TTPT- Khối CNTT	TTPT- Khối CNTT
3	Tích hợp API	21/10/2026	23/10/2026	TTPT- Khối CNTT	TTPT – Khối CNTT
4	Unit test	16/10/2026	23/10/2026	TTPT- Khối CNTT	TTPT- Khối CNTT
5	Kiểm thử SIT	26/10/2026	30/10/2026	TTPT- Khối CNTT	TTPT- Khối CNTT
6	Kiểm thử UAT 	02/11/2026	06/11/2026	TTPT- Khối CNTT	TTPT- Khối CNTT
7	Kiểm thử ATBM	06/11/2026	13/11/2026	TTPT- Khối CNTT	TT ATBM- Khối CNTT
8	Golive	19/11/2026	TTPT- Khối CNTT	TTVH - Khối CNTT
 
TRƯỞNG ĐƠN VỊ YÊU CẦU









TRƯỞNG ĐƠN VỊ PHÁT TRIỂN PHẦN MỀM










TRƯỞNG ĐƠN VỊ THAM GIA 


