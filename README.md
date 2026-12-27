# lms-data

Dữ liệu module cho một nền tảng luyện thi lý thuyết: mỗi thư mục là một module (`module.json`, `questions.json`, `images/`), `index.json` liệt kê các module trang sẽ nạp. Repo này chỉ có dữ liệu, không có code; câu hỏi không biết gì về giao diện, và giao diện cũng chẳng cần biết câu hỏi đến từ đâu, miễn là đúng.

## Module

| Thư mục | Nội dung |
|---|---|
| `b/` | Thi sát hạch bằng lái xe hạng B (số sàn và số tự động thi chung phần lý thuyết): bộ 600 câu (Công văn 2262/CSGT-P5, từ 01/06/2025), các bộ luật thi theo ngày hiệu lực; sa hình: bộ luật và bảng lỗi (`module.json` › `simulator`), hai sân: sân mẫu loại 2 cùng lần thi tự động (`course.json`) và sân miền Đông phỏng đoán (`mien-dong.json`), khẩu lệnh máy chấm (`voice/*.mp3`) |
| `c1/` `c/` `d1/` `d2/` `d/` | Thi sát hạch bằng lái xe hạng C1, C, D1, D2, D: lý thuyết đọc chung bộ câu của `b` (`bank`); sa hình 10 bài, chỉ số sàn (`automatic: null`), `course.json` là sân mẫu vẽ theo xe sát hạch nhỏ nhất của hạng, `voice/` chép từ `b/voice`; cả ba do bộ sinh của lms-driver viết ra (`node docs/mockup/tools/course-cd/gen.mjs`, chạy trong lms-driver cạnh repo này), nên sửa bộ sinh rồi chạy lại chứ đừng sửa tay |
| `b1/` `be/` `c1e/` `ce/` `d1e/` `d2e/` `de/` | Lý thuyết đọc chung bộ câu (`bank`); sa hình **sân hình** (1 hay 2 bài: hình chữ chi của B1, 05 cọc chuẩn của nhóm E, thêm ghép xe dọc của C1E, CE), `course.json` do bộ sinh của lms-driver viết ra (`node docs/mockup/tools/course-b1e/gen.mjs`, chạy trong lms-driver cạnh repo này) cùng khối `simulator` của `module.json`; sửa bộ sinh rồi chạy lại, đừng sửa tay, kẻo lần chạy sau xóa sạch công sức; `scoring` ở mỗi bộ luật sa hình |
| `a1/` | Thi sát hạch bằng lái xe máy hạng A1: 250 câu chọn từ bộ 600 (Công văn 2262 Phụ lục 1), 20 câu điểm liệt; `source600` là số câu trong bộ 600 |

## Lược đồ

- `module.json`: `order`, `name`, `short`, `summary`, `source`, `chapters` `[{ id, short, name, groups }]`, `journey` (lộ trình lấy bằng), `rules` (các bộ luật thi, mỗi bộ `{ id, name, effective, source, questions, minutes, passMark, criticalFails, provisional, draw }`), `day`, `simulator`, `visual` (không bắt buộc: chữ của các bài Học bằng hình; hình nằm bên lms-driver, nối nhau bằng `id`; module có `bank` mà thiếu `visual` thì dùng bài của module gốc).
- `classes.json`: 15 hạng bằng của luật, `{ source, groups: [{ id, name }], classes: [{ id, name, group, covers, age, old, keywords }] }`; hạng có thư mục cùng `id` là học được.
- `signs.json` và `signs/`: **Bộ câu biển báo** cho trò chơi của mọi module, `[{ id, group, code, name, look, image, from, tricky, statements, why, source }]`: biển cắt từ hình của bộ 600 (`from`), còn `statements` `[{ text, right }]` và `why` do trang tự soạn, không phải câu thi. Sửa hay thêm câu phải đối chiếu quy chuẩn báo hiệu đường bộ đang có hiệu lực (lúc soạn: QCVN 41:2024/BGTVT); `id` không đổi, không dùng lại.
- `sign-groups.json`: sáu nhóm của `signs.json`, `[{ id, name, intro }]`, theo thứ tự hiện trên trang biển báo.
- `guides.json`: các bài hướng dẫn do trang tự viết, `[{ id, title, practice, summary, checked, sources, sections }]`, mỗi phần `{ id, heading, text, items, signs, questions, exercises }`; `signs`, `questions`, `exercises` trỏ tới `id` biển, số câu của `b` và số bài sa hình của `b`. Sửa bài thì đối chiếu lại văn bản gốc rồi cập nhật `checked`; `id` nằm trong đường dẫn trang nên đừng đổi, Google nhớ dai lắm.
- `questions.json`: `[{ id, chapter, text, options, answer, critical, image, group, explain }]`; `group` và `explain` `{ why, tip, source }` do trang soạn, không thuộc bản chính thức; `id` liên tục từ 1, `answer` là số thứ tự (từ 1) của đáp án đúng, `image` là tên tệp trong `images/` hoặc `null`; hình xuất ở mật độ 2x.
- `simulator.courses` `[{ id, file }]` (ít nhất một, sân đầu là mặc định): các tệp sân của module (`course.json`, `mien-dong.json`), mỗi tệp một sân với `name`, `note` riêng; mọi sân của một module dùng chung `voice/` nên giữ cùng `car.number`. `simulator.course` (tên tệp sân cũ) còn giữ tới khi bản trang đọc `courses` đã phát hành, rồi bỏ.
- Tệp sân và `voice/` (khi `simulator` khác `null`): hình học sân, kịch bản lần thi tự động và một tệp MP3 cho mỗi câu máy chấm đọc. Lược đồ đầy đủ ở đặc tả của [lms-driver](https://github.com/datnguye/lms-driver) (mục *Sa hình của module*).

## Sửa dữ liệu

- Câu hỏi và đáp án giữ **nguyên văn** bộ chính thức; sửa một câu phải dẫn văn bản chính thức trong commit hoặc PR.
- Luật thi mới là một **bộ luật mới** có `effective` riêng trong `rules`, không sửa bộ đã ban hành. Chưa có cấu trúc đề thì `draw` chia theo tỉ lệ đề hiện nay kèm `provisional: true`; có bản chính thức thì thay `draw` và bỏ `provisional`.

## Nguồn

Câu hỏi, đáp án (theo gạch chân trong bản chính thức) và hình minh họa trích trực tiếp từ tài liệu *600 câu hỏi dùng cho sát hạch lái xe cơ giới đường bộ* của Cục Cảnh sát giao thông (2025), đăng tại [csgt.bocongan.gov.vn](https://csgt.bocongan.gov.vn/van-ban/bo-600-cau-hoi-dung-cho-sat-hach-lai-xe-co-gioi-duong-bo). Danh sách câu điểm liệt và nhóm 250 câu hạng A1, A theo [Công văn 2262/CSGT-P5](https://csgt.bocongan.gov.vn/van-ban/cong-van-huong-dan-su-dung-bo-cau-hoi-sat-hach-gplx). Luật thi theo Thông tư 12/2025/TT-BCA và Thông tư 108/2026/TT-BCA.

Nội dung giữ nguyên văn bản chính thức, kể cả vài lỗi gõ dấu cách có sẵn trong đó (câu 16, 554, 566). Hình được xuất ở độ phân giải gấp đôi khổ trang: hiển thị ở mật độ 2x.

## Giấy phép

© 2026 Dat Nguyen ([datnguye](https://github.com/datnguye)). Dữ liệu và hình trong repo này phát hành theo **[CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/deed.vi)** (`LICENSE`):

- **Được** sao chép và chia sẻ lại, kể cả cho mục đích thương mại, miễn là **ghi nguồn**: `Dữ liệu: lms-data của datnguye (https://github.com/datnguye/lms-data), CC BY-ND 4.0`.
- **Không được** phân phối bản đã chỉnh sửa, kể cả việc **gỡ hay che watermark `© datnguye`** trên hình.
- Cần bản hình **không watermark**: liên hệ maintainer và ủng hộ **$39** qua [BuyMeACoffee](https://www.buymeacoffee.com/datnguye). Dê sẽ gửi bạn bản sạch sẽ, kèm một cái gật đầu biết ơn.

Sân `b/mien-dong.json` là **phỏng đoán**, không phải bản vẽ của trung tâm: thứ tự bài và các mốc ghi «theo video hướng dẫn» lấy từ hai video hướng dẫn sân sát hạch miền Đông ([1](https://www.youtube.com/watch?v=Kw588RAV3As), [2](https://www.youtube.com/watch?v=sA87lDSKLgs), tháng 11/2026), trên OpenStreetMap (© OpenStreetMap contributors, dữ liệu theo giấy phép [ODbL](https://opendatacommons.org/licenses/odbl/)) chỉ xem ranh giới sân và đường quanh sân; vị trí, kích thước từng bài và cả khổ sân vẽ theo lưới QCVN 15:2026 như sân mẫu, không theo tỉ lệ OpenStreetMap (ranh giới trên đó cỡ 154 × 189 m, sơ đồ thì 174 × 194 m), sơ đồ vuông theo trục trong khi sân thật nằm xiên. Video 1 nhắc hai điểm tình huống nguy hiểm; video 2 gắn nhãn điểm thứ ba trên đoạn đường thẳng của bài thay đổi số, nên điểm này đặt sau biển «Kết thúc giảm số». Chiều chạy theo khung hình video 2: xuất phát dưới mái che là cua trái, đoạn thẳng có bài 2 và dốc bài 3, hết dốc rẽ trái vào bài 4, rồi rẽ trái lên đường vào ngã tư (Việt Nam đi bên phải, nên sơ đồ không lật gương). Vị trí và kích thước các bài vẫn là ước lượng: đi thi thì tin thầy hơn tin sơ đồ.

Khẩu lệnh trong `b/voice/` (và bản chép ở `c1/`, `c/`, `d1/`, `d2/`, `d/voice/`) được tổng hợp bằng Piper với giọng `vi_VN-vais1000-medium`, học từ bộ dữ liệu VAIS-1000 theo giấy phép [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.vi); không phải giọng máy chấm thật.

Nội dung câu hỏi gốc là văn bản hành chính của nhà nước (Luật Sở hữu trí tuệ, Điều 15), không ai giữ bản quyền; giấy phép trên áp cho phần trích xuất, cấu trúc dữ liệu và hình đã xử lý của repo này.

