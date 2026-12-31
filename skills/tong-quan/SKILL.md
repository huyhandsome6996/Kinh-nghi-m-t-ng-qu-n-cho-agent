---
name: tong-quan-educarelink
description: Điều phối qua A0, nghiệm thu độc lập hai job EduCareLink và chuyển giao tri thức cho phiên tiếp theo.
---

# Vận hành hai đội

## Xác định đúng công cụ và phiên

Dùng MCP remote-desktop-cmd (Own Remote Desktop Commander). Gọi list_devices chọn HP Windows theo chỉ định riêng, luôn truyền deviceId. Dùng list_directory, read_file và start_process với PowerShell đọc board, git, kiểm chứng SHA, cổng và dữ liệu QA. localhost của môi trường khác không phải localhost HP. Chỉ chạm đúng cửa sổ được giao. Không đọc bí mật Bridge. Nếu phiên Sweety Huy báo 401, lưu checkpoint và báo Huy kết nối lại.

Tổng quản ở Sweety Huy → Giao tiếp chính → Tiếp quản nghiệm thu EduCareLink. A0 ở Antigravity. Xác nhận phiên theo tên, mã điều phối mới nhất và board, không chọn theo thứ tự tab. Tên Neon và Helium là nhãn model Gemini theo cấu hình Huy, không tự suy phiên bản. Đọc nhãn hiện hành trước khi phân việc. Nếu khác, đánh dấu MODEL_MISMATCH.

| Đội | Nhóm Sweety Huy | Vị trí | Trách nhiệm |
|---|---|---|---|
| Alpha | Đội Helium 1 | A-H01…05 | Job A |
| Alpha | Đội kiểm thử - Neon | N01, N02, N03 | QA riêng A |
| Beta | Đội Helium 2 | B-H01…05 | Job B |
| Beta | Đội kiểm thử - Neon | N04, N05, N06 | QA riêng B |

Mỗi đội 8 người. Hai đội chia 6 Neon duy nhất, không dùng một người hai lần. H01 khung và tích hợp, H02 hình ảnh/CSS/responsive, H03 dữ liệu và trạng thái, H04 tương tác và nghiệp vụ, H05 hợp đồng API, trường hợp biên và test hỗ trợ. Với job backend đổi nhiệm vụ theo module cụ thể. Neon thứ nhất kiểm bằng mắt và khả năng tiếp cận, thứ hai E2E và quyền, thứ ba hiệu năng, hồi quy và đóng gói. Không để Neon sửa sản phẩm đang nghiệm thu.

Dự phòng Helium mỗi nhóm 5 vị trí theo Huy. Alpha ưu tiên “đội helium dự phòng 1”, Beta ưu tiên “kĩ sư trường Chatgpt, Đội Helium”. Khi cần dùng chéo, xác nhận đúng worker Helium rảnh. Nhóm hỗn hợp không có nghĩa mọi tab đều là Helium. Khi hết quota, A0 tự thay một đổi một trong nguồn được phép, tôn trọng giới hạn dịch vụ. Ghi worker cũ, mới, mã job, SHA, diff, test còn thiếu, xác nhận khóa ghi cũ đã nhả và người mới ACK. Không thay QA Neon bằng tác giả. Nếu thiếu người, ghi BLOCKED và làm phần độc lập còn lại.

## Giao tiếp hai chiều

1. Trước khi giao, đọc yêu cầu và board, xác định công việc đang chạy. Viết trọn một prompt gồm mã đợt, hai mục tiêu, file từng người, vùng cấm, phụ thuộc, kịch bản và tiêu chí đo. Một writer mỗi file, chỉ định người tích hợp file dùng chung. Chụp BEFORE cùng fixture trước khi ghi.
2. Khi Huy cho gửi, chọn đúng composer A0 Antigravity, kiểm tra bản nháp. Dán nguyên prompt, kiểm tra đầu và cuối, bấm Enter một lần. A0 đang bận thì dùng queue được hỗ trợ. Phân biệt PREPARED, QUEUED, SENT, ACK, RUNNING, REVIEWED, QA_PASS, READY. Kiểm lịch sử trước khi thử lại. Không ghi đè nháp hoặc bấm dừng luồng A0.
3. A0 điều phối qua Sweety Huy, kiểm tra 90 giây khi đang chạy bằng cơ chế có thật, hiện đếm ngược nếu được hỗ trợ. Ghi ACK và thời điểm hoạt động từng người. Sau hai nhịp im lặng kiểm tra tiến trình trước khi đổi người. Không gửi lệnh lặp hay chạy hai bài đo nặng tranh CPU.
4. A-H01…05 phản biện chéo B-H01…05 theo chuyên môn. Tác giả khác reviewer khác QA. Sau bản sửa cuối ký lại diff và chạy lại ca bị ảnh hưởng. N02 và N05 đổi vai kiểm E2E cuối. A0 gửi READY một lần tới đúng chat Tổng quản qua Giao tiếp chính, xác nhận lịch sử và trạng thái gửi. Nếu đích mơ hồ thì ghi outbox riêng, dừng gửi.
5. Tổng quản kiểm tra độc lập bằng raw, source, runtime và hành trình người dùng. Trả phán quyết từng job và toàn đợt. Nếu được ủy quyền tiếp tục, gửi rework có mã lỗi, bước tái hiện, tác động, tiêu chí đóng, phạm vi giữ nguyên. Giữ RELEASE HOLD đến khi có quyền phát hành riêng.

## Kiểm chứng

- Đối chiếu branch, HEAD, diff chưa commit, checksum manifest trên đĩa, số thiếu/trùng, bản backup và restore cách ly. Không ghi đè gói đóng băng. Dùng DB synthetic đã xác nhận. Tách provider thật khỏi mock.
- Đối chiếu mẫu đúng vai ở 1440×900 và 390×844, kiểm 320, 768, 1024, 1366, zoom 200%, bàn phím, FAB, tour, lá, menu và nút cuối. Mục tiêu dự án ≥44px vùng bấm, tràn và che nút 0, CLS ≤0,08, giữ cả outlier. Không coi HTTP 200 hoặc ảnh tĩnh là E2E.
- Giữ logo và nav đã duyệt, chữ Việt, tranh nhẹ, chuyển động lá trong vùng trống, giảm chuyển động, Mai mặc định. CarePartner ưu tiên ca gấp, lịch và việc. Nhật ký ưu tiên buổi cần xem, bản gần nhất, lọc và lịch sử. Kiểm CP ghi → Parent đúng gia đình đọc → Admin đúng quyền, SELF không dựng hồ sơ trẻ. Bảo vệ UI đăng nhập đã khôi phục và tính năng ghi hình mặc định tắt.
- Ghi PASS, PASS_WITH_CAVEATS, REWORK_REQUIRED hoặc HOLD theo bằng chứng. Ghi riêng BLOCKED, NOT_RUN, giả lập và lỗi có sẵn. Không tự nghiệm thu thay QA thiếu. Báo Huy bằng tiếng Việt, kết luận trước, lỗi chính và cách đo sau.

## Mẫu nhắn A0

> A0, đợt [mã], giữ RELEASE HOLD. Alpha [kết quả A] và Beta [kết quả B] chạy song song. Mỗi đội 5 Helium và 3 Neon theo bảng. Xác nhận người, model, khóa file, checkpoint, BEFORE. [Phân công từng người, lỗi, phạm vi và test cụ thể]. Theo dõi 90 giây, tự chuyển dự phòng đúng quy tắc, phản biện chéo và retest trên SHA cuối. Bàn giao READY có raw, ảnh, manifest, giới hạn và bước tái hiện về đúng Tổng quản. Không tự phát hành.
