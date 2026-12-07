# Monochrome Wizard – Bản Việt hóa

Bản Việt hóa không chính thức (fan translation) cho game
**Monochrome Wizard – Khúc Tụng Ca Đen, Khúc Cầu Hồn Trắng** ver.1.3 của Dusk.

Repo này **không chứa game**. Bạn cần có bản game gốc ver.1.3 của mình; bản vá chỉ thay một số file trong đó.

## Tải về

Vào trang [Releases](https://github.com/Foxiary/Monochrome-Wizard/releases/latest) và tải
`MonochromeWizard_VietHoa_v16.zip`.

## Cách cài

1. Đóng game. **Sao lưu** các file sẽ bị ghi đè (chép ra một thư mục khác):
   `ゲームデータ\MonochromeWizard.exe`, `ゲームデータ\VNMinchoP.ttf` (nếu có),
   `ゲームデータ\pac\scenario.ypf`, `ゲームデータ\pac\ysbin.ypf`.
2. Giải nén file zip vào thư mục game (thư mục chứa `ゲームデータ` và `記念コンテンツ`), chọn ghi đè khi được hỏi.
3. Chạy `ゲームデータ\MonochromeWizard.exe` như bình thường. Font được game tự nạp, không cần cài font vào Windows.

Bốn file `MonochromeWizard.exe`, `VNMinchoP.ttf`, `pac\scenario.ypf` và `pac\ysbin.ypf` phải đi cùng nhau
(độ rộng chữ trong exe, font và chỗ xuống dòng trong script khớp với nhau). Muốn gỡ bản Việt hóa, chép lại các file đã sao lưu.

Bản vá chỉ dành cho **ver.1.3**. Theo thông báo của nhà phát hành, save của ver.1.0 không dùng được với các bản sau.

## Bản dịch gồm gì

- Lời thoại, lời nghĩ, lời dẫn, các lựa chọn, tên màn và ending, hộp thoại hệ thống, dòng ghi lựa chọn trong BackLog,
  các file chữ trong `記念コンテンツ` và bản hướng dẫn, theo bảng dịch của dự án.
- Font riêng (Newsreader cho chữ Latin và tiếng Việt), mỗi chữ cái có độ rộng thật thay vì ô vuông cố định.
- Tự xuống dòng theo từ, dấu nháy kép `"` cho lời thoại, các dòng sau thẳng hàng dưới chữ đầu tiên, chữ trong nút lựa chọn căn giữa.
- **Chưa gồm** bản dịch hình ảnh giao diện (`cgsys.ypf`): các nút và tiêu đề vẽ thành ảnh vẫn là chữ gốc.

## Lưu ý và lỗi đã biết

- Bản này chủ yếu được thử trong một bản sao của game (màn chọn, trang thoại nhiều dòng, BackLog); chưa chơi hết toàn bộ game.
  Nếu gặp lỗi, hãy mở [Issues](https://github.com/Foxiary/Monochrome-Wizard/issues) kèm ảnh chụp màn hình.
- Một lựa chọn rất dài ở BackLog có thể bị ngắt giữa từ ở mép phải.
- Lựa chọn dài nhất (khoảng 678 px) khá sát hoa văn hai đầu nút.
- `MonochromeWizard.exe` đã được chỉnh sửa (thêm một đoạn mã để vẽ chữ theo độ rộng thật), nên một số phần mềm diệt virus
  có thể cảnh báo nhầm.

Lịch sử thay đổi: xem [CHANGELOG.txt](CHANGELOG.txt).

## Công cụ tạo bản vá

Các công cụ dùng để trích chữ của game, áp bảng dịch, vẽ font và chỉnh exe nằm trong repo
[Foxiary/Otome-Translator](https://github.com/Foxiary/Otome-Translator), thư mục `engines/yuris`.

## Bản quyền

- Monochrome Wizard là sản phẩm của Dusk. Đây là bản dịch của người hâm mộ, không liên kết với nhà phát hành.
  Hãy mua và chơi bản game gốc.
- `VNMinchoP.ttf` là bản ghép đã chỉnh sửa của Newsreader 14pt Regular (© The Newsreader Project Authors) và
  Source Han Serif CN Regular (© Adobe), cả hai theo SIL Open Font License 1.1; chi tiết trong `VNMinchoP-NOTICE.txt`
  và `OFL-Newsreader.txt` đi kèm file zip.
