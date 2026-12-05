# Đội agent hỗ trợ chính trị viên

| Agent | Việc làm |
|---|---|
| soan-thao-van-ban | Nghị quyết, kế hoạch, báo cáo, công văn đúng thể thức |
| soan-bai-giang | Giáo án, bài giảng GDCT, câu hỏi kiểm tra |
| tuyen-truyen | Tin bài, báo tường, khẩu hiệu, đề cương tuyên truyền |
| cong-tac-tu-tuong | Nắm, định hướng tư tưởng, kế hoạch đối thoại |
| su-kien-hoi-nghi | Kịch bản đại hội, hội nghị, maket, slide |
| kiem-tra-ra-soat | Rà soát văn bản trước khi trình ký |

Kèm theo 10 kỹ năng trong `.claude/skills/` (thể thức văn bản, nghiệp vụ CTĐ-CTCT, bài giảng GDCT, kịch bản sự kiện, maket, slide đại hội, Word, PowerPoint). Mỗi agent đã được gắn sẵn kỹ năng cần dùng, nên chạy trên máy cá nhân vẫn đủ như trên claude.ai.

Để tạo được file Word/PowerPoint trên máy, cần cài thêm (một lần):
- Python 3 và `pip install defusedxml lxml python-pptx`
- Node.js và `npm install -g docx pptxgenjs`
- LibreOffice (để chuyển sang PDF, xem trước)

Cách gọi: "Dùng agent soan-thao-van-ban soạn kế hoạch ..." hoặc giao một việc lớn để các agent phối hợp.

## Dùng cùng Agent Office

[Agent Office](https://github.com/AgentSystemLabs/agent-office) là văn phòng 3D chạy trên máy tính của đồng chí, mỗi kho GitHub là một tầng.

1. Cài Node.js 20+, git, GitHub CLI (`gh auth login`) và Claude Code (đăng nhập sẵn).
2. Cài và mở Agent Office:
   - macOS/Linux: `curl -fsSL https://raw.githubusercontent.com/AgentSystemLabs/agent-office/main/install.sh | bash`
   - Windows (PowerShell): `irm https://raw.githubusercontent.com/AgentSystemLabs/agent-office/main/install.ps1 | iex`
3. Khi được hỏi dự án đầu tiên, gõ `vananne/doi-agent-chinh-tri-vien` (hoặc vào thang máy, chọn kho này).
4. Đến một bàn trống, bấm **E**, chọn **Claude Code**. Worker này tự đọc `CLAUDE.md` và dùng được 6 agent.
5. Giao việc, ví dụ: "Soạn kế hoạch kỷ niệm 22/12 cấp tiểu đoàn". Sản phẩm nằm trong thư mục `van-ban/` của kho trên máy.

Lưu ý: chạy trên máy cá nhân, không chạy trên máy hoặc mạng có tài liệu công tác của đơn vị. Thư mục `van-ban/` không được đẩy lên GitHub.
