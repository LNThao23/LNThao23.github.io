tags: [type/setup, status/active, internal/livegency, team/design]
created: 2026-11-27
target_user: Thảo (Joy), intern design UI/UX dưới Trường
setup_by: Collins ngồi kèm trực tiếp
tool: figma-console-mcp@1.46.0 (Figma Desktop Bridge)
Kit Figma Desktop Bridge cho Joy: mockup HTML (AI làm) → Figma có prototype
Collins cầm file này ngồi cài cùng Joy trên máy Windows của Joy. Joy đang dùng Codex (và Copilot) để làm mockup HTML, nên kit dùng luôn Codex, không cần Claude. Làm theo thứ tự Phần 1 → 4, khoảng 45 phút.
Hiểu trước cách nó chạy (nói Joy nghe 1 phút)
File HTML  →  Codex đọc code  →  server figma-console (chạy trên máy)  →  plugin "Figma Desktop Bridge" trong Figma desktop  →  frame + prototype trong file Figma
Bridge không có nút "import HTML". Codex đọc HTML rồi tự dựng lại từng section thành frame auto-layout thật, chữ thật, sửa tay được. Xong thì Codex nối prototype (bấm chuyển trang, hover, popup, cuộn tới section) bằng API của Figma.
Cần đủ 3 thứ: Figma desktop (bản web không chạy plugin dev), plugin đang mở trong đúng file, và Codex đã gắn server.
Không cần token Figma, không cần gói Figma trả tiền. Tài khoản Figma của Joy phải có quyền sửa file đó.
Tool nào dùng được: Codex và Antigravity có hướng dẫn chính thức của tác giả (README v1.46.0). Copilot trong VS Code (Agent mode) cũng gắn được vì nó hỗ trợ MCP, nhưng tác giả không viết hướng dẫn riêng, để làm dự phòng. Claude Code thì Collins và Lãm đang dùng ổn.
Cố định bản 1.46.0 (Collins đang chạy bản này). Bản 2.0.0 mới ra 26/11/2026, chưa dùng.
Phần 1. Cài nền trên Windows (Joy tự gõ, Collins nhìn)
Mở PowerShell (bấm Start, gõ PowerShell).
Node.js (server chạy bằng Node):
node --version
Ra v18 trở lên là được, bỏ qua bước này. Chưa có thì:
winget install OpenJS.NodeJS.LTS
Cài xong tắt PowerShell mở lại, gõ lại node --version cho chắc.
Figma desktop: tải ở https://www.figma.com/downloads/ , đăng nhập tài khoản Figma của Joy.
Codex: Joy đã có. Kiểm Joy đang dùng Codex ở đâu (app, CLI, hay extension trong VS Code). Cả 3 dùng chung 1 file cấu hình nên gắn 1 lần là đủ.
Phần 2. Gắn Bridge vào Codex
Mở file cấu hình Codex bằng Notepad:
notepad $env:USERPROFILE\.codex\config.toml
Notepad hỏi tạo file mới thì bấm Yes.
Dán đoạn này xuống cuối file, lưu lại (Ctrl+S):
[mcp_servers.figma-console]
command = "cmd"
args = ["/c", "npx", "-y", "figma-console-mcp@1.46.0"]
startup_timeout_sec = 60
tool_timeout_sec = 300
Dùng cmd /c vì trên Windows gọi thẳng npx hay bị lỗi không tìm thấy lệnh hoặc bị PowerShell chặn script.
2 dòng timeout là tác giả dặn: mặc định Codex chờ 10 giây/60 giây, quá ngắn, server chưa kịp chạy đã bị ngắt.
Chạy thử server 1 lần để nó tạo thư mục plugin:
cmd /c npx -y figma-console-mcp@1.46.0
Chờ khoảng 20 giây cho tải xong, rồi Ctrl+C tắt. Kiểm thư mục plugin:
dir $env:USERPROFILE\.figma-console-mcp\plugin\manifest.json
Thấy file là được.
Tắt hẳn Codex rồi mở lại (VS Code thì Reload Window) để Codex nạp server mới.
Dự phòng nếu dùng Copilot (VS Code): Ctrl+Shift+P → "MCP: Open User Configuration" → dán:
{
  "servers": {
    "figma-console": {
      "type": "stdio",
      "command": "cmd",
      "args": ["/c", "npx", "-y", "figma-console-mcp@1.46.0"]
    }
  }
}
Rồi trong khung chat Copilot chọn chế độ Agent, bấm biểu tượng tool, bật figma-console. Chưa ai trong team test đường này.
Phần 3. Gắn plugin trong Figma (làm 1 lần)
Mở Figma desktop, tạo 1 file Design trống tên "Test Bridge Joy".
Menu Figma (góc trái trên) → Plugins → Development → Import plugin from manifest...
Chọn file C:\Users\<tên máy>\.figma-console-mcp\plugin\manifest.json. Không thấy thư mục .figma-console-mcp thì dán thẳng đường dẫn vào ô tên file.
Chạy plugin: Plugins → Development → Figma Desktop Bridge. Cửa sổ plugin hiện chấm xanh/Connected là đã nối với server. Để cửa sổ plugin mở suốt lúc làm (thu nhỏ được).
Phần 4. Test trên file nháp (bắt buộc trước khi đụng file thật)
Trong Codex, Joy gõ lần lượt:
Kiểm kết nối Figma bằng figma_get_status → phải ra tên file "Test Bridge Joy".
Dán lệnh test prototype:
Trong file Figma đang mở, tạo 2 frame 1440x900 tên "Home" và "Contact" đặt cạnh nhau. Trong Home tạo 1 nút "Liên hệ" là component có 2 variant Default và Hover (Hover đổi màu nền đậm hơn). Nối prototype: rê chuột vào nút thì đổi sang Hover, bấm nút thì chuyển sang frame Contact với hiệu ứng Smart Animate 300ms. Đặt Home làm điểm bắt đầu flow. Xong chụp màn hình kiểm lại.
Joy bấm Present (nút ▶️ góc phải trên), rê chuột vào nút xem đổi màu, bấm xem chuyển trang. Chạy đúng là xong phần cài.
Phần 5. Cách Joy dùng hằng ngày
5.1 Tạo thư mục làm mockup có sẵn luật cho Codex
Codex tự đọc file AGENTS.md trong thư mục đang mở (Copilot trong VS Code cũng đọc). Tạo thư mục ví dụ D:\Joy-Mockups\, trong đó tạo file AGENTS.md, dán nguyên khối dưới. Từ đó mỗi mockup để vào 1 thư mục con của nó.
# Luật đưa mockup HTML vào Figma (qua figma-console / Figma Desktop Bridge)

## Trước khi làm
- Gọi figma_get_status, xác nhận đúng tên file Figma. Sai file thì dừng, hỏi lại.
- File thật (không phải file nháp): chạy figma.saveVersionHistoryAsync("Before import <tên trang> (Codex, dd/mm HH:MM)") trước lệnh ghi đầu tiên.
- Đọc hết HTML + CSS trước. Liệt kê ra: các trang/màn hình, các section mỗi trang, màu, font, cỡ chữ, khoảng cách, các chỗ có tương tác (link, nút, hover, menu, popup, tab, anchor cuộn). Đưa danh sách này cho Joy xem trước khi dựng.

## Dựng layout
- Mỗi trang = 1 frame gốc, rộng 1440 (desktop). Joy yêu cầu mobile thì thêm frame 390.
- Dựng **từng section một**, mỗi lần figma_execute chỉ 1 section, xong chụp figma_take_screenshot kiểm rồi mới làm section sau. Không dựng cả trang trong 1 script.
- Dùng auto layout cho mọi container (flex/grid trong CSS → auto layout ngang/dọc, gap, padding đúng số px trong CSS). Con bên trong để "fill container" khi CSS là width 100%/flex 1.
- Chữ là text layer thật, nội dung giữ nguyên chữ trong HTML. Gọi figma.loadFontAsync trước khi tạo chữ. Font trong HTML không có trong Figma thì dùng Inter và ghi lại để báo Joy.
- Màu, cỡ chữ, bo góc, đổ bóng lấy đúng giá trị trong CSS. Màu dùng lặp lại nhiều lần thì tạo thành biến (variables) để Joy sửa 1 chỗ.
- Đặt tên layer theo nội dung: "Header", "Hero", "Card / Gói Pro", "Button / Primary". Không để "Frame 12".
- Nút, card, item menu lặp lại → tạo component rồi dùng instance.
- Ảnh: link ảnh online thì dùng figma.createImageAsync(url) làm image fill. Ảnh nằm trong máy hoặc không tải được thì để khối xám đúng kích thước, đặt tên "IMG / <tên file ảnh>", cuối cùng báo Joy danh sách ảnh cần tự kéo vào.
- Icon SVG inline trong HTML thì dùng figma.createNodeFromSvg(svgString).

## Nối prototype
- Link sang trang khác: setReactionsAsync với trigger ON_CLICK, action { type: "NODE", destinationId: <frame trang đích>, navigation: "NAVIGATE", transition: { type: "SMART_ANIMATE", easing: { type: "EASE_OUT" }, duration: 0.3 } }.
- Link anchor (#section) trong cùng trang: navigation "SCROLL_TO" tới section đó.
- Hover (CSS :hover): component có variant Default và Hover; trên variant Default đặt trigger ON_HOVER, action NODE navigation "CHANGE_TO" sang variant Hover.
- Popup/modal: frame riêng, nút mở dùng navigation "OVERLAY" (căn giữa, có nền mờ, bấm ra ngoài thì đóng); nút đóng trong popup dùng action { type: "CLOSE" }.
- Menu/tab đổi trạng thái: làm thành component có variant, dùng ON_CLICK + CHANGE_TO.
- Header dính khi cuộn (position: fixed/sticky): đặt header thành phần tử cố định khi cuộn.
- Gán điểm bắt đầu flow: figma.currentPage.flowStartingPoints = [{ nodeId: <frame trang chủ>, name: "<tên flow>" }].

## Xong việc
- Chụp màn hình từng frame, so với trang HTML (Joy mở HTML trong trình duyệt để so). Lệch thì sửa, tối đa 3 vòng.
- Báo Joy: đã dựng những trang nào, danh sách tương tác đã nối (cái gì bấm → đi đâu), chỗ nào chưa làm được (font thiếu, ảnh thiếu, hiệu ứng CSS/JS phức tạp Figma không có).
- Không xoá, không sửa layer có sẵn trong file nếu Joy không bảo.
5.2 Lệnh Joy gõ mỗi lần
Mở Figma desktop đúng file, bật plugin Desktop Bridge. Mở thư mục D:\Joy-Mockups\ trong Codex, gõ:
Đưa mockup trong thư mục <tên-thư-mục> (file index.html, about.html...) vào file Figma đang mở theo AGENTS.md. Cho tao xem danh sách trang, section và tương tác trước rồi mới dựng.
Sửa sau đó thì nói thẳng: "Section Hero chữ to quá, giảm còn 48px", "nút Đăng ký bấm thì mở popup form".
Sự cố hay gặp
Triệu chứng	Cách xử lý
Codex báo không kết nối được Figma	Plugin chưa mở, hoặc đang mở ở file khác. Mở lại plugin trong đúng file
Không có mục "Development" trong Plugins	Đang dùng Figma bản web. Phải dùng app desktop
Codex không thấy tool figma_*	Chưa tắt mở lại Codex sau khi sửa config.toml, hoặc dán sai cú pháp. Mở lại file kiểm dấu ngoặc, dấu phẩy
Server chạy rồi bị ngắt, báo timeout	Thiếu 2 dòng startup_timeout_sec / tool_timeout_sec
Không có thư mục .figma-console-mcp	Chưa chạy bước 2.3
Codex dựng cả trang 1 lần, ra lệch	Nhắc lại "làm từng section, chụp kiểm từng section theo AGENTS.md"
Hover/click không chạy khi Present	Hỏi Codex "liệt kê reactions trên nút X", hay gặp là đặt reaction lên instance chứ không phải variant
Giới hạn nói trước với Joy
Hiệu ứng CSS/JS phức tạp (parallax, animation theo cuộn, slider tự chạy, form thật) Figma prototype không làm được y hệt. Codex sẽ báo, Joy chọn làm gần đúng hay bỏ.
Codex dựng tốt khung, chữ, màu, khoảng cách. Phần "đẹp" (căn chỉnh tinh, chọn ảnh, cân thị giác) vẫn là việc Joy. Bridge giúp bỏ khâu vẽ lại tay, không thay mắt designer.
Mỗi lần dựng 1 trang tốn khá nhiều lượt Codex. Trang dài thì làm vài section rồi nghỉ, tránh hết hạn mức gói ChatGPT giữa chừng.
Checklist ngày cài
Node ≥ 18
Figma desktop, đã đăng nhập
config.toml có figma-console bản 1.46.0 + 2 dòng timeout
Có manifest.json, đã import plugin vào Figma
Test file nháp: get_status đúng file, hover + click chạy khi Present
Thư mục D:\Joy-Mockups\ có AGENTS.md
Thử 1 mockup thật của Joy (file nháp, không phải file khách)
Links
[[ACTIVE_DASHBOARD]]
[[Team_Context]] (Thảo = Joy, intern design dưới Trường)
[[Liam_Claude_Kit_Update_v1.2_Skills_Figma]] (bản cài Bridge cho Lãm bằng Claude Code, 21/11)
Nguồn: README figma-console-mcp@1.46.0 (npm), docs https://docs.figma-console-mcp.southleft.com/setup