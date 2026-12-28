# PC-DIT: DIT-01, hệ thống test phần cứng PC khởi động từ USB

DIT-01 test phần cứng PC từ một USB. Máy boot từ USB, DIT-01 tự nạp vào RAM, rồi cho CPU, RAM, card đồ họa (GPU +
VRAM) và SSD NVMe chạy tải nặng. Trong lúc chạy, DIT-01 kiểm từng kết quả xem có đúng tuyệt đối hay không. Dùng để
burn-in và nghiệm thu: máy mới ráp, linh kiện cũ, máy sau sửa chữa, và những máy "thỉnh thoảng" mới lỗi.

Bản tiếng Anh: [README.md](README.md).

> **Dự án vibe code.** Phần lớn code của DIT-01 do các trợ lý AI (ChatGPT, Claude và Copilot) viết theo chỉ đạo của
> tác giả.
> Mỗi bản phát hành được kiểm bằng test tự động và boot thử trong máy ảo (QEMU) có Secure Boot; các bản trước đã chạy
> trên máy thật. Đọc phần giới hạn bên dưới trước khi dựa vào kết quả.

Repo này chỉ có các trang chữ: README này, bài giới thiệu ngắn ([INTRO.vi.md](INTRO.vi.md)) và bản tiếng Anh của chúng.
File tải về nằm ở mục **[Releases](../../releases)**. Mã nguồn của DIT-01 không được công bố.

## Tải về

Mỗi bản phát hành gồm:

| File | Là gì |
|---|---|
| `dit-01-noble-amd64-nvidia-gui.iso` | ISO khởi động, **bản GUI** (màn hình đồ họa, dùng chuột hoặc bàn phím) |
| `dit-01-noble-amd64-nvidia-gui.iso.sha256` | Mã SHA-256 của ISO |
| `README.md`, `README.vi.md` | Hướng dẫn đầy đủ (tiếng Anh, tiếng Việt); cũng có trong ISO |
| `NVIDIA-DRIVER-LICENSE.txt`, `THIRD-PARTY-NOTICES.txt`, `RUST-STDLIB-NOTICES.html`, `PACKAGES.txt` | Giấy phép và danh sách gói; cũng có trong ISO |

## Bắt đầu nhanh

1. **Kiểm file tải về.** Windows PowerShell: `Get-FileHash .\dit-01-noble-amd64-nvidia-gui.iso -Algorithm SHA256`.
   Kết quả phải trùng với mã trong file `.sha256`.
2. **Ghi ISO vào USB (từ 4 GB) dạng ảnh thô.** Rufus: khi được hỏi, chọn **"Write in DD Image mode"**. balenaEtcher
   và `dd` cũng được. **Không** dùng Ventoy hay Rufus "ISO Image mode". Ghi ISO sẽ xóa sạch USB.
3. **Boot máy từ USB** (menu boot: thường là F8, F11, F12 hoặc Esc). UEFI bật hay tắt Secure Boot đều được, hoặc BIOS
   cũ. Chọn bài test, xem cấu hình, bấm **START**.
4. **Xem kết quả** trong phân vùng **DIT-RESULTS** (FAT32) của USB: `fail-summary.csv` (mỗi lần chạy một dòng, mở bằng
   Excel) và report đầy đủ trong `runs/`. Đừng bao giờ format phân vùng này.

Nếu màn hình đứng, **Alt+F2** mở console cứu hộ, **Alt+F1** để quay lại.

## Các bài test

| Bài test | Chạy tải và kiểm gì |
|---|---|
| **CPU + RAM** | Lấp gần hết RAM trống bằng mẫu test và kiểm từng word; kiểm tính toán CPU (FMA/AVX, số nguyên, AES) so với đáp án biết trước |
| **CPU + SSD** | Ghi một file test tạm vào hệ thống file sẵn có trên mỗi SSD NVMe, đọc lại và kiểm chính xác, rồi xóa |
| **GPU + VRAM** | Lấp đầy VRAM và kiểm; tính ma trận trên GPU và kiểm toàn bộ kết quả với một phép tính riêng trên CPU |
| **CPU AVAIL / POWER** | Đổi tải CPU thật nhanh, kiểm từng bước, để bắt CPU và VRM lỗi khi tải thay đổi |
| **COMBINED STRESS** | Tất cả cùng lúc, thêm chuỗi dữ liệu SSD → RAM → PCIe → GPU → CPU, sai một bit là đổi mọi thứ phía sau |
| **SYSTEM POWER** | CPU và mọi GPU cùng chạy hết công suất, mỗi bên tự kiểm kết quả của mình |

**PASS được tính thế nào:** mọi kết quả phải trùng khớp từng bit với một đáp án tính riêng. Không có dung sai, không lấy
mẫu. Tốc độ, mức tải và nhiệt độ chỉ để hiển thị, không bao giờ quyết định PASS hay FAIL. Mỗi lỗi được đếm vào đúng
linh kiện nơi nó được thấy: CPU, RAM, Link-GPU n (đường PCIe), GPU n, VRAM n, SSD n, v.v. Sự kiện phần cứng do hệ thống
báo (lỗi và reset của driver GPU, PCIe AER, machine check, NVMe SMART) cũng được ghi vào report.

## Cần chuẩn bị gì

- PC x86 64-bit (Intel hoặc AMD), UEFI hoặc BIOS cũ. Nên có từ 8 GB RAM.
- Màn hình Full HD cho bản GUI (màn nhỏ hơn thì GUI thu nhỏ; dưới 1024×576 thì vào menu chữ). Bàn phím, chuột, hoặc
  cả hai.
- GPU: NVIDIA từ GTX 900 tới RTX hiện nay qua CUDA (driver 580.196.07 có sẵn trong ISO); AMD Radeon và Intel
  Arc/iGPU qua Vulkan (Mesa).
- Bài SSD: SSD NVMe đã có hệ thống file ext4, NTFS hoặc exFAT và còn chỗ trống.

## An toàn

- Chỉ CPU + SSD và COMBINED ghi vào ổ đĩa của máy: một file test tạm trên mỗi SSD NVMe được chọn, xóa khi xong. Hai bài
  này không bao giờ format ổ. Công cụ riêng **Format SSD** xóa toàn bộ một ổ, và chỉ chạy sau khi gõ 4 ký tự cuối của
  số serial ổ đó.
- Đây là bài test chịu tải: linh kiện yếu có thể hỏng trong lúc test. Giới hạn nhiệt độ mặc định tắt; hãy chắc tản
  nhiệt hoạt động tốt. Sao lưu dữ liệu quan trọng trước khi test một ổ.
- SYSTEM POWER và pha POWER của COMBINED nâng giới hạn công suất GPU lên mức tối đa card cho phép và khóa xung bộ nhớ;
  cả hai được trả lại khi xong, khởi động lại máy cũng xóa chúng.

## Giới hạn

- Bản phát hành mới nhất đã kiểm bằng test tự động và trong máy ảo, chưa chạy trên máy thật.
- GPU AMD mới chạy trên một mẫu card; GPU Intel chưa chạy trên máy thật.
- Không test: cổng màn hình, USB, mạng, Wi-Fi, âm thanh, quạt, ổ SATA và ổ cứng HDD.
- PASS chỉ nói về lần chạy đó trên các linh kiện đã test. Kết quả không phải giấy chứng nhận hay cam kết bảo đảm.

## Điều khoản sử dụng

DIT-01 © 2026 DIT-01. Giữ toàn bộ bản quyền.

- **Miễn phí** cho mọi người, kể cả cửa hàng và doanh nghiệp.
- Được chia sẻ bản sao nguyên vẹn của một bản phát hành, nhưng phải kèm đủ mọi file của nó.
- Không được sửa đổi ISO hay chương trình DIT-01, không được bán DIT-01 hay đưa vào sản phẩm thu phí, không được phân
  tích ngược chương trình DIT-01, trừ khi luật cho phép bất kể điều khoản này.
- **Không bảo hành.** Người dùng tự chịu rủi ro.
- Các phần của bên thứ ba (gói Ubuntu, driver NVIDIA, thư viện Rust, font chữ) giữ giấy phép riêng: xem các file giấy
  phép trong mỗi bản phát hành. DIT-01 không do Canonical, NVIDIA, AMD hay Intel làm ra, xác nhận hay hỗ trợ.

Hướng dẫn đầy đủ, với mọi thiết lập, các loại kết luận và hệ thống bên trong ISO, là file `README.vi.md` trong mỗi bản
phát hành.
