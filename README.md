# Monochrome Wizard – Bản Việt hóa

Bản Việt hóa không chính thức (fan translation) cho game
**Monochrome Wizard – Khúc Tụng Ca Đen, Khúc Cầu Hồn Trắng** ver.1.3 của Dusk.

Repo này **không chứa game**. Bạn cần có bản game gốc ver.1.3 của mình; bản vá chỉ thay một số file trong đó.

## Cách cài

Không cần cài thêm phần mềm nào.

1. Vào [trang Releases](https://github.com/Foxiary/Monochrome-Wizard/releases/latest) và tải file
   `MonochromeWizard_VietHoa_v19.zip` (khoảng 9 MB) ở mục Assets.
2. Giải nén file zip, rồi chép hai thư mục `ゲームデータ` và `記念コンテンツ` trong đó vào thư mục game (thư mục đang chứa
   hai thư mục cùng tên). Khi Windows hỏi có ghi đè không, chọn **Replace the files in the destination** (Thay thế).
3. Chạy game bằng `ゲームデータ\MonochromeWizard.exe` như bình thường. Không cần cài font vào Windows.

## Bản dịch gồm gì

- Lời thoại, lời nghĩ, lời dẫn, các lựa chọn, tên màn và ending, hộp thoại hệ thống, dòng ghi lựa chọn trong BackLog,
  các file chữ trong `記念コンテンツ` và bản hướng dẫn, theo bảng dịch của dự án.
- Font riêng (Newsreader cho chữ Latin và tiếng Việt), mỗi chữ cái có độ rộng thật thay vì ô vuông cố định.
- Tự xuống dòng theo từ, dấu nháy kép `"` cho lời thoại, các dòng sau thẳng hàng dưới chữ đầu tiên, chữ trong nút lựa chọn căn giữa.
  Game chỉ hiện 3 hàng cho mỗi đoạn thoại (BackLog cắt bỏ hàng thứ 4), nên đoạn nào dài hơn thì bỏ các chỗ ngắt dòng gõ
  sẵn và chỉ xuống hàng khi chạm khung.
- Dấu ngoặc kép cong “ ” ‘ ’, dấu `!` `?`, ngoặc đơn ( ) quanh lời nghĩ, gạch dài ――, `·`, « » và các chữ số được vẽ bằng
  font Latin, rộng đúng bằng chữ, sát với từ đứng cạnh.
- Hình ảnh giao diện (`pac\cgsys.ypf`): nhãn của màn config, tiêu đề các màn save, load, BackLog, tips, các chế độ extra,
  5 nút menu ở màn hình chính và phụ đề dưới logo (18 hình) đã được vẽ lại bằng tiếng Việt.
  **Chưa dịch:** logo mở đầu, hộp thoại xác nhận, menu nhanh trong game và ảnh "no data".

## Lưu ý và lỗi đã biết

- Bản này chủ yếu được thử trong một bản sao của game (màn chọn, trang thoại nhiều dòng, BackLog); chưa chơi hết toàn bộ game.
  Nếu gặp lỗi, hãy mở [Issues](https://github.com/Foxiary/Monochrome-Wizard/issues) kèm ảnh chụp màn hình.
- Một lựa chọn rất dài ở BackLog có thể bị ngắt giữa từ ở mép phải.
- Khoảng 19 đoạn thoại dịch quá dài, vẫn ra 4 hàng; BackLog chỉ hiện 3 hàng đầu của chúng (danh sách trong `CAI_DAT.txt`).
- Ký tự `♪` (4 chỗ) vẫn là dạng chữ Nhật, vì font Newsreader không có ký tự này.
- Lựa chọn dài nhất (khoảng 678 px) khá sát hoa văn hai đầu nút.
- `MonochromeWizard.exe` đã được chỉnh sửa (thêm một đoạn mã để vẽ chữ theo độ rộng thật), nên Windows hoặc phần mềm
  diệt virus có thể cảnh báo nhầm.
- Các file `MonochromeWizard.exe`, `VNMinchoP.ttf`, `pac\scenario.ypf` và `pac\ysbin.ypf` phải được cài cùng nhau
  (độ rộng chữ trong exe, font và chỗ xuống dòng trong script khớp với nhau); đừng chỉ chép một vài file.
- File `CAI_DAT.txt` trong zip chỉ là ghi chú thay đổi, không cần chép vào game.
- Save của bản vá cũ tải được trong lần thử; save tạo từ bản game tiếng Nhật chưa vá thì chưa kiểm tra. Nếu load save
  bị lỗi, hãy bắt đầu một save mới. Theo thông báo của nhà phát hành, save của ver.1.0 không dùng được với các bản sau.

Lịch sử thay đổi: xem [CHANGELOG.txt](CHANGELOG.txt).

## Công cụ tạo bản vá

Các công cụ dùng để trích chữ của game, áp bảng dịch, vẽ font và chỉnh exe nằm trong repo
[Foxiary/Otome-Translator](https://github.com/Foxiary/Otome-Translator), thư mục `engines/yuris`.

## Bản quyền

- Monochrome Wizard là sản phẩm của Dusk. Đây là bản dịch của người hâm mộ, không liên kết với nhà phát hành.
  Hãy mua và chơi bản game gốc. `pac\cgsys.ypf` là file hình ảnh giao diện của game, trong đó 18 hình được chỉnh lại chữ;
  hình ảnh vẫn thuộc về Dusk.
- `VNMinchoP.ttf` là bản ghép đã chỉnh sửa của Newsreader 14pt Regular (© The Newsreader Project Authors) và
  Source Han Serif CN Regular (© Adobe), cả hai theo SIL Open Font License 1.1; chi tiết trong `VNMinchoP-NOTICE.txt`
  và `OFL-Newsreader.txt` đi kèm file zip.
