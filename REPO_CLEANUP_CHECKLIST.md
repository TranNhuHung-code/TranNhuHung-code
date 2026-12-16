# Checklist Nâng Cấp GitHub Profile — Trần Như Hưng (`@TranNhuHung-code`)

Làm lần lượt 5 bước dưới đây (mất khoảng 5 phút) để trang GitHub của bạn gọn gàng và chuyên nghiệp ngay trong mắt nhà tuyển dụng Data Engineering.

---

## Bước 1 — Tạo repo Profile đặc biệt & mời Collaborator tạm thời (để push Profile README)

1. Vào `https://github.com/new`:
   - **Repository name:** `TranNhuHung-code` *(phải trùng 100% username, GitHub sẽ hiện thông báo repo đặc biệt)*
   - **Visibility:** `Public`
   - Không cần tích sẵn `Add a README file` (để push lịch sử sạch từ local).
2. Trong repo vừa tạo, vào **Settings -> Collaborators -> Add people**:
   - Mời `@giakietdev` (quyền `Write`) để push toàn bộ `README.md`, 2 banner SVG Dark/Light, và workflow Contribution Snake.
3. Sau khi push xong và kiểm tra hiển thị đẹp:
   - Vào **Actions -> Generate Contribution Snake -> Run workflow** để tạo nhánh `output` chứa 2 file SVG con rắn ngay lập tức.
   - Sau đó vào **Settings -> Collaborators** gỡ `@giakietdev` ra để đảm bảo quyền kiểm soát 100% thuộc về bạn.

---

## Bước 2 — Điền thông tin cơ bản ở cột trái GitHub Profile

Vào `https://github.com/TranNhuHung-code` -> bấm **Edit profile**:

- **Name:** `Tran Nhu Hung`
- **Bio:** `Aspiring Data Engineer · Cloud & Backend Systems | HCMUTE IT K24 | Python · SQL · Java · AWS`
- **Location:** `Ho Chi Minh City, Vietnam`
- **Website:** `https://trannhuhung-portfolio.vercel.app` *(hoặc đổi sang tên miền `.id.vn` sau nếu bạn gắn thêm)*
- **Email (Public):** `hungnhu3103.work@gmail.com` *(hoặc bật hiển thị email work trong Settings -> Emails)*

---

## Bước 3 — Chuyển 4 repo bài tập / test sang Private

Vào từng repo bên dưới -> **Settings -> Danger Zone -> Change repository visibility -> Change to private**:

1. `TranNhuHung-24110231` *(tránh lộ mã số sinh viên & repo bài tập lẻ)*
2. `BaoCaoCaNhan`
3. `test`
4. `Hello`

---

## Bước 4 — Điền Description + Topics & Pin 3 repo chủ lực

Vào từng repo dưới đây -> bấm icon bánh răng **About** ở góc trên bên phải -> copy paste chuẩn:

### 1. `agri-supply-chain-aws`
- **Description:** `Event-driven agricultural supply chain backend on AWS (FastAPI, RDS MySQL, S3, SQS, Lambda SHA-256 verification, SNS & CloudFormation IaC)`
- **Topics:** `aws`, `data-engineering`, `event-driven`, `fastapi`, `python`, `mysql`, `cloudformation`, `sqs`, `aws-lambda`

### 2. `Final_Project_CongNghePhanMem`
- **Description:** `VN.ITJobs — Full-stack IT recruitment platform built with Java 17, Spring Boot, Spring Security JWT, MySQL 8, Docker & Nginx`
- **Website:** `https://finalprojectcongnghephanmem-fronten.vercel.app`
- **Topics:** `java`, `spring-boot`, `mysql`, `jwt`, `docker`, `nginx`, `fullstack`, `recruitment-platform`

### 3. `Final-Project-AI`
- **Description:** `Interactive Python AI workbench implementing and benchmarking 18 search, CSP, and adversarial algorithms on 9x9 Sudoku & Sudoku Battle`
- **Topics:** `python`, `artificial-intelligence`, `search-algorithms`, `csp`, `minimax`, `alpha-beta-pruning`, `sudoku-solver`

**Pin repo:** Quay về trang profile `https://github.com/TranNhuHung-code` -> bấm **Customize your pins** -> chọn đúng 3 repo trên theo thứ tự ưu tiên Data/Cloud trước:
1. `agri-supply-chain-aws`
2. `Final_Project_CongNghePhanMem`
3. `Final-Project-AI`

---

## Bước 5 — Dọn rác build trong 2 repo Python (khuyến nghị, làm khi rảnh)

Hiện tại 2 repo đang có thư mục `__pycache__` bị commit lên Git:
- `agri-supply-chain-aws`: `app/__pycache__/`, `lambda/event_processor/__pycache__/`
- `Final-Project-AI`: `__pycache__/`, `.current_puzzle.json`

Chạy trong thư mục local của từng repo:

```bash
git rm -r --cached "**/__pycache__" "__pycache__"
# Thêm __pycache__/ vào .gitignore rồi commit & push
```

> **Lưu ý về GitHub Stats:** Public instance `github-readme-stats.vercel.app` thỉnh thoảng bị quá tải rate-limit. Nếu sau này ảnh thống kê không tải, bạn chỉ cần fork `anuraghazra/github-readme-stats` và deploy free lên tài khoản Vercel của riêng bạn, rồi thay domain trong `README.md`.
