# Smart Outfit Recommender — `frontend` (nhánh `DuongQuynh`)

Mã nguồn, kho hình ảnh (Kaggle Fashion Product Images Dataset + ảnh studio) và bản build tĩnh của giao diện **Smart Outfit Recommender — Nhóm 2** (tương ứng giao diện chạy tại `http://127.0.0.1:5173/`).

## 🔗 Xem trực tiếp giao diện (không cần cài đặt)

Bản build tĩnh (`frontend/dist/index.html`) đã cấu hình đường dẫn tương đối (`base: './'`) để hiển thị đầy đủ JS, CSS, animation và hình ảnh:

- **GitHack (Khuyên dùng):**
  https://raw.githack.com/duongquynh16042007-cell/SmartOufits/DuongQuynh/frontend/dist/index.html

- **HTML Preview (`htmlpreview.github.io`):**
  https://htmlpreview.github.io/?https://github.com/duongquynh16042007-cell/SmartOufits/blob/DuongQuynh/frontend/dist/index.html

## 📁 Cấu trúc thư mục

- `src/` — Mã nguồn React 19 + TypeScript + Tailwind CSS v4 + Framer Motion
- `public/` — 65 ảnh cục bộ (Kaggle Fashion Dataset & ảnh sàn diễn / sào treo / quỹ đạo giày 3D)
- `dist/` — Bản build tĩnh sẵn sàng mở trực tiếp qua trình duyệt / GitHack / HTML Preview
- `package.json`, `vite.config.ts`, `tsconfig.json`, `index.html` — Cấu hình dự án Vite

## 💻 Chạy mã nguồn trên máy cá nhân

```bash
cd frontend
npm install
npm run dev
```

Mở trình duyệt tại `http://127.0.0.1:5173/`.
