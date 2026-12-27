# Văn bản trường học

Skill tiếng Việt cho Codex, hỗ trợ soạn và rà công văn, tờ trình, kế hoạch, biên bản và tin nhắn trong nhà trường. Cùng một nguồn số liệu, bạn có thể yêu cầu bản tóm tắt gửi ban giám hiệu và lời nhắn ngắn cho giáo viên chủ nhiệm.

## Thử nhanh

> Dùng $van-ban-truong-hoc viết hai bản từ dữ liệu giả định sau. Lúc 14 giờ, bảng tổng hợp ghi 12 lớp đã xác nhận, hệ thống ghi 11. Hạn chốt là 16 giờ cùng ngày. Viết một tin báo ban giám hiệu và một lời nhắc giáo viên chủ nhiệm.

**Báo cáo ban giám hiệu**

Lúc 14 giờ, bảng tổng hợp ghi nhận 12 lớp đã xác nhận, hệ thống ghi nhận 11 lớp. Hai nguồn còn lệch 1 lớp, cần đối chiếu trước giờ chốt lúc 16 giờ.

**Tin nhắn giáo viên**

Nhờ thầy cô chủ nhiệm kiểm tra lại trạng thái xác nhận của lớp mình trước 16 giờ hôm nay. Cảm ơn thầy cô!

## Cài cho một dự án Codex

Tải [bản ZIP từ GitHub](https://github.com/binhhieutu/van-ban-truong-hoc/archive/refs/heads/main.zip) và giải nén. Chép nguyên thư mục `skills/van-ban-truong-hoc` vào `.agents/skills/` của dự án. Nếu đã có bản tùy chỉnh, so sánh trước khi thay thế.

Kiểm tra đường dẫn sau khi chép.

```text
.agents/skills/van-ban-truong-hoc/
├── SKILL.md
├── agents/openai.yaml
└── references/hanh-chinh.md
```

Mở phiên Codex mới trong dự án, gõ `$van-ban-truong-hoc` rồi nhập yêu cầu. Skill chỉ gồm hướng dẫn và tài liệu tham chiếu. Có thể đọc [hướng dẫn chính](skills/van-ban-truong-hoc/SKILL.md) trực tiếp trên GitHub.

## Một số yêu cầu mẫu

- Rà thể thức công văn này. Chỉ ra từng vị trí cần sửa và giữ trống số đi nếu chưa được cấp.
- Lập một mẫu biên bản bàn giao để duyệt trước. Chừa cột số lượng và tình trạng cho bên nhận ghi khi kiểm đếm.
- Rút gọn thông báo cho phụ huynh. Giữ nguyên thời hạn, giải thích chữ viết tắt và lược thông tin cá nhân không cần thiết.

## Phạm vi và quyền riêng tư

[Hướng dẫn hành chính](skills/van-ban-truong-hoc/references/hanh-chinh.md) dẫn tới [Nghị định 30/2020/NĐ-CP](https://vanban.chinhphu.vn/default.aspx?docid=199378&pageid=27160). Trước khi ban hành, đối chiếu quy định hiện hành, mẫu chuyên ngành và thẩm quyền ký. Việc kiểm tra bố cục Word hoặc PDF phụ thuộc công cụ có sẵn trong môi trường sử dụng.

Dùng dữ liệu giả khi báo lỗi công khai. Giữ mẫu thật, chữ ký, thông tin liên hệ và danh sách học sinh trong nơi lưu trữ được phép. Kiểm tra cả tên tệp, ảnh chụp, bình luận và lịch sử chỉnh sửa trước khi chia sẻ.
