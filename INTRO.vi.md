# DIT-01: test phần cứng PC miễn phí, chạy từ USB

Bản tiếng Anh: [INTRO.md](INTRO.md). Hướng dẫn chi tiết hơn: [README.vi.md](README.vi.md).

DIT-01 là công cụ test phần cứng PC. Máy boot từ USB, DIT-01 tự nạp vào RAM rồi cho CPU, RAM, card đồ họa (GPU + VRAM) và SSD NVMe chạy tải nặng. Trong lúc chạy, từng kết quả đều được kiểm tới từng bit.

Dùng để burn-in và nghiệm thu: máy mới ráp, linh kiện cũ, máy sau sửa chữa, máy "thỉnh thoảng" mới lỗi.

- Chỉ PASS khi mọi kết quả khớp từng bit với đáp án tính riêng. Không dung sai, không lấy mẫu.
- Có lỗi thì báo rõ lỗi ở phần nào: CPU, RAM, GPU, VRAM, đường PCIe tới GPU, SSD... Phần bị lỗi hiện màu đỏ trên màn hình.
- 6 bài test: CPU + RAM, CPU + SSD, GPU + VRAM, CPU AVAIL / POWER, SYSTEM POWER và COMBINED STRESS (chạy tất cả cùng lúc).
- GPU: NVIDIA từ GTX 900 tới RTX đời mới, AMD Radeon, Intel Arc và GPU tích hợp.
- Giao diện tiếng Việt hoặc tiếng Anh, dùng chuột hoặc bàn phím.

Miễn phí cho mọi người, kể cả cửa hàng và doanh nghiệp. Không được sửa đổi, bán lại hay phân tích ngược.

Dự án vibe code: phần lớn code do AI (ChatGPT, Claude, Copilot) viết theo chỉ đạo của tác giả.

Cách dùng nhanh:

1. Tải ISO, ghi dạng thô vào USB từ 4 GB (Rufus chế độ DD Image hoặc balenaEtcher, không dùng Ventoy). Ghi sẽ xóa sạch USB.
2. Boot máy từ USB, chọn bài test, bấm START.
3. Xem kết quả trong phân vùng DIT-RESULTS trên USB.

Hướng dẫn đầy đủ có trong file README (tiếng Việt và tiếng Anh) đi kèm bản tải về.

Tải về (v1.2.071, bản phát hành đầu tiên): https://github.com/baodaicse/PC-DIT/releases

Đây là bản đầu tiên, vẫn đang được hoàn thiện, không bảo hành. Mọi người dùng thử có góp ý gì cứ để lại bình luận.
