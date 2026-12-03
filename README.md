# AI Workflow Factory

AI Workflow Factory là ứng dụng trên Mac để chạy workflow AI và hỗ trợ triển khai Odoo. Bạn có thể tạo workflow bằng trình soạn thảo trực quan, giao mục tiêu cho Agent, hoặc dùng Odoo Workspace để hỏi đáp theo tài liệu dự án, soạn tài liệu và kiểm thử addon trên môi trường dev. App và dữ liệu dự án nằm trên máy Mac. Các tính năng AI cần kết nối nhà cung cấp model trong app.

**[Tải bản mới nhất](https://github.com/haoqt/ai-workflow-factory-app/releases/latest)** · [Lịch sử phát hành](https://github.com/haoqt/ai-workflow-factory-app/releases) · [English](#english)

## Cài đặt trên macOS

Yêu cầu **Mac dùng chip Apple Silicon (dòng M)** và **macOS 13 Ventura trở lên**.

1. Mở [bản phát hành mới nhất](https://github.com/haoqt/ai-workflow-factory-app/releases/latest). Trong **Assets**, tải tệp có đuôi `_aarch64.dmg`.
2. Mở tệp DMG và kéo **AI Workflow Factory** vào **Applications (Ứng dụng)**.
3. Mở **AI Workflow Factory** từ **Applications**. Để dùng AI, vào **Providers** và kết nối nhà cung cấp bạn muốn dùng. Sau đó mở **Workspace** cho dự án Odoo hoặc **Workflows** để tạo quy trình AI.

### Khi macOS chặn lần mở đầu tiên

Bản phát hành hiện chưa được Apple notarize. Nếu macOS báo không thể xác minh nhà phát triển, hãy kiểm tra bạn đã tải đúng tệp từ repo này. Khi đã xác minh nguồn tải và muốn tiếp tục, thử mở app rồi vào **System Settings → Privacy & Security → Open Anyway** và xác nhận. Xem [hướng dẫn chính thức của Apple](https://support.apple.com/en-us/102445).

### Cập nhật

Trong app, vào **Settings → Tùy chỉnh → Cập nhật → Kiểm tra**. Nếu có bản mới, bấm **Cập nhật và khởi động lại**. Để cập nhật thủ công, thoát app, tải DMG mới và thay bản trong **Applications**.

DMG là bộ cài. Tệp `.app.tar.gz`, `.sig` và `latest.json` phục vụ cập nhật trong app. Mỗi bản phát hành có `SHA256SUMS.txt` để đối chiếu checksum.

## English

AI Workflow Factory is a local-first Mac app for AI workflows and Odoo delivery. Build workflows visually, give an Agent a goal, or use Odoo Workspace to ask questions about project documents, draft deliverables, and test addons in a development environment. Connect a model provider in the app to use AI features.

1. On an **Apple Silicon Mac (M-series)** with **macOS 13 Ventura or later**, download the `_aarch64.dmg` asset from the [latest release](https://github.com/haoqt/ai-workflow-factory-app/releases/latest).
2. Open the DMG, drag **AI Workflow Factory** to **Applications**, then launch it from there. Connect your model provider under **Providers**.
3. If macOS blocks the first launch because it cannot verify the developer, confirm you downloaded the DMG from this repository. The app is currently not notarized. After attempting to open it, use **System Settings → Privacy & Security → Open Anyway** if you trust the download and want to proceed. See [Apple’s instructions](https://support.apple.com/en-us/102445).

For updates, open **Settings → Preferences → Updates → Check**, then choose **Update and restart** when available. To update manually, quit the app and replace the copy in **Applications** using the new DMG.
