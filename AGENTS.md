# AGENTS.md

Hướng dẫn cho agent làm việc trong repo này. Đọc trước khi sửa bất kỳ tệp nào.

## 1. Repo là gì

Bản thảo bài báo tiếng Việt gửi Tạp chí KHCN ĐHQG-HCM (mẫu `vnuhcmjet.cls`), chủ đề
đường ngắn nhất trên bề mặt đa diện bằng thuật toán cây phễu, ứng dụng lập tuyến cho
UAV trong mô hình thành phố và bay mô phỏng bằng Gazebo.

- Toàn bộ nội dung nằm trong `ban-thao/`.
- `Ban-thao-TCKHCN-DHQG-HCM_FunnelTree-UAV.pdf` ở gốc repo là bản sao của
  `ban-thao/main.pdf`, dùng để gửi thầy. Mỗi lần build phải cập nhật lại.
- Mã nguồn thực nghiệm nằm ở repo khác: `/mnt/data/uav-funnel-tree-gazebo`. Đây là
  nguồn đúng để đối chiếu thuật toán và số liệu, không sửa từ repo này.

Hiện trạng: 16 trang, 17 hình, 8 bảng, 5 tài liệu tham khảo.

## 2. Cấu trúc

| Tệp | Nội dung |
|---|---|
| `ban-thao/main.tex` | khai báo gói, `\input` metadata và các mục |
| `ban-thao/metadata.tex` | tên bài, tác giả, tóm tắt VI/EN, từ khóa, khung trích dẫn |
| `ban-thao/Sections/01…11` | thân bài, kết luận, danh mục, xung đột, cảm ơn, TLTK |
| `ban-thao/Figures/` | ảnh gốc lấy từ repo mã nguồn |
| `ban-thao/Figures/crop/` | ảnh đã cắt, là bản được chèn vào bài |
| `ban-thao/vnuhcmjet.cls` | định dạng tạp chí, **không sửa bố cục** |
| `ban-thao/refs.bib` | tài liệu tham khảo, IEEE |

Các mục đã bị bỏ, không thêm lại nếu người dùng không yêu cầu: phụ lục, mục
"Đóng góp của tác giả", câu cảm ơn cá nhân.

## 3. Biên dịch và kiểm tra

```bash
cd ban-thao
latexmk -silent -interaction=nonstopmode
```

Sau mỗi lần build, kiểm tra tối thiểu:

```bash
grep -n '^! ' main.log          # phải rỗng
grep -n 'Overfull\|Undefined' main.log
pdfinfo main.pdf | grep Pages
```

Nếu sửa bố cục hình, xuất trang liên quan ra ảnh để xem bằng mắt:

```bash
pdftoppm -f 12 -l 14 -r 55 -png main.pdf /tmp/opencode/xem
```

Sau khi build xong và kiểm tra đạt:

```bash
cd ..
cp ban-thao/main.pdf Ban-thao-TCKHCN-DHQG-HCM_FunnelTree-UAV.pdf
```

## 4. Nguồn số liệu

- Không được tự đổi số liệu, kể cả khi thấy lệch với archive. Mọi thay đổi số phải
  được người dùng đồng ý trước.
- Khi cần đối chiếu, đọc trực tiếp từ repo mã nguồn:
  - `algo/funnel_tree.py` — thuật toán lập tuyến (hàm `solve_targets`).
  - `results/runs/<cấu hình>/<đích>/validation.json` — sai số bám tuyến.
  - `results/runs/<cấu hình>/<đích>/telemetry_metadata.json` — telemetry.
- Đơn vị là mét của mô hình thu nhỏ (Gazebo đọc 1 đơn vị cảnh = 1 m).
- Số liệu chuẩn đang dùng: lưới 4 m đạt cả ba đích (0,399 / 0,591 / 0,601); lưới
  5 m trượt G2 (1,022); lưới 3 m trượt G2 (1,381); 9 chuyến hợp lệ, 7 đạt mốc.

## 5. Quy tắc nội dung

- **Tên bài** phải nêu bài toán và phương pháp, không dùng từ mơ hồ kiểu "lập đường",
  "kiểm chứng mô phỏng".
- **Tóm tắt** khoảng 3/4 là bài toán – phương pháp – đóng góp, 1/4 là kết quả.
- Chỉ viết những gì nhóm hiểu và đã kiểm tra. Không thêm khẳng định, con số hay
  nhận xét chưa có trong mã nguồn hoặc bảng.
- Mọi ký hiệu phải được định nghĩa trước khi dùng. Không để ký hiệu mồ côi.
- **Dòng tác giả** giữ nguyên `Phan Thành An và các tác giả khác` /
  `Phan Thanh An and other authors`. Không tự điền tên khác.
- **Thuật ngữ bị cấm** trong văn bản: Douglas–Peucker, Catmull–Rom, PD, spline,
  "hệ số bám". Mô tả bằng lời thường.
- Thuật ngữ lấy từ bài của An, Hoài và Thịnh phải dịch đúng: `straightest
  geodesic` là "đường trắc địa thẳng nhất" (không viết "đường thẳng nhất"),
  `funnel` là "phễu", `cusp` là "đỉnh phễu", `window` là "cửa sổ", `direct
  destination` là "đích trực tiếp", `occupy a vertex` là "chiếm một đỉnh".
  `polytope` viết là "khối đa diện (polytope)" ở lần đầu, sau đó chỉ "khối đa
  diện".
- **Lập tuyến là thuật toán cây phễu.** Không mô tả lập tuyến bằng A* hay Dijkstra.
  Vòng lặp chọn đỉnh chỉ là thứ tự xét các đỉnh có độ cong âm để lan truyền phễu.
  Dijkstra chỉ đúng ở phép kiểm tra cận trên trên đồ thị cạnh của lưới 3 m.
- Không nhắc "thử nghiệm trên UAV thật" theo nghĩa phủ định tuyệt đối; dùng
  "chưa thử nghiệm trên UAV thật".
- **Không dùng cụm "bài báo gốc" hay "bài gốc"** trong bản thảo: người đọc không
  biết đang nói tới bài nào. Gọi rõ "bài báo của An, Hoài và Thịnh" (bài *Optimization* 73(13),
  2024, tr. 4011–4036, DOI 10.1080/02331934.2023.2241496, khóa `an2024funnel`)
  hoặc trích `\cite{an2024funnel}` ngay tại chỗ.

## 6. Tài liệu tham khảo

- Danh mục in theo kiểu tiếng Việt, không dùng IEEE hay Vancouver:
  `[1] T. A. Phan, T. V. Hoai và V. B. Thinh. “Tên bài”. Trong: Tạp chí 73.13
  (2024), trang 4011–4036. doi: ...`
- Cách in nằm trong `ban-thao/bib-vietnamese.tex`; `vnuhcmjet.cls` chỉ chọn
  `style=numeric` để giữ nhãn `[1]`. Sửa định dạng thì sửa `bib-vietnamese.tex`,
  không sửa cls.
- Tên tác giả in theo dạng tên viết tắt trước họ: `T. A. Phan`. Dữ liệu tác giả
  nằm trong `refs.bib`, không sửa ở driver.
- Mỗi mục phải có đủ tác giả, tên bài, tạp chí, tập, số, trang, năm, DOI. Đối
  chiếu với bài gốc hoặc Crossref trước khi sửa.

## 7. Hình và bảng

- Dùng lại ảnh trong `ban-thao/Figures/crop/`. Không chèn ảnh ngoài repo, không tự
  sinh hình mới nếu người dùng không yêu cầu.
- Mỗi hình phải có câu dẫn trong văn bản, và câu dẫn phải đứng gần hình.
- Chú thích hình mô tả nội dung, không nhắc SHA, mã băm, hay "công cụ trực quan hóa".
- Hình rộng dùng `figure*[!t]`; hình cần đứng đúng chỗ dùng `[H]` (đã nạp `float`).
- Bảng rộng bọc `\begin{adjustbox}{max width=\linewidth}` để không tràn lề.
- Bảng nhiều cột hoặc cần toàn chiều rộng dùng `table*`.
- Hình minh họa đặt gần phần giới thiệu môi trường; hình đo sai số đặt trong mục kết
  quả. Không dồn hình minh họa xuống cuối mục.

## 8. Ngôn ngữ và chính tả

- Văn phong tiếng Việt, câu ngắn, không dùng từ hoa mỹ.
- "mục", "hình", "bảng", "chương" viết thường khi nằm giữa câu; chỉ viết hoa ở đầu
  câu hoặc trong tiêu đề.
- Số thập phân: bản tiếng Việt dùng dấu phẩy (0,399), bản tiếng Anh dùng dấu chấm
  (0.399). Không trộn.
- Dùng `~` giữa "Hình"/"Bảng"/"mục" và số hiệu để không ngắt dòng.
- Tham chiếu chéo bằng `\ref`/`\secref`, không gõ cứng số hình hay số mục.
- Các `\section` của lớp là unnumbered nên `\ref` trả về rỗng. Tham chiếu mục
  phải dùng `\muc{nhãn}` (giữa câu) hoặc `\Muc{nhãn}` (đầu câu); hai lệnh này in
  tên mục trong ngoặc kép, không in nghiêng tên mục.
- Riêng danh sách ở mục "Cấu trúc bài báo": tên mục in đậm kèm dấu hai chấm
  (`\textbf{\secref{...}:}`), không dùng ngoặc kép.

## 9. Git

- Thông điệp commit bằng tiếng Việt, ngắn, mô tả việc đã làm, không viết hoa vô cớ,
  không thêm tiền tố kiểu `feat:`.
- Một commit gồm thay đổi nguồn + PDF đã build lại.
- Sau khi commit thì push lên `origin main`.
- Không dùng `git add -p`, `git rebase -i`, hay lệnh mở trình soạn thảo.

## 10. Không được làm

- Không sửa bố cục trong `vnuhcmjet.cls`, không sửa `template/`, `Sample/`. Riêng
  mục 9 của cls đã đổi kiểu trích dẫn sang IEEE theo yêu cầu của nhóm.
- Không xóa hoặc ghi đè ảnh trong `Figures/` khi chưa hỏi.
- Không đổi số liệu, tên tác giả, hoặc thứ tự mục để "cho đẹp" mà không được yêu cầu.
- Không commit file phụ của LaTeX (`main.aux`, `main.log`, `main.fls`, …).
