# VN Stock AI — Hướng dẫn Deploy

## Cấu trúc file
```
vn-stock-app/
├── api/
│   ├── analyze.js   ← API proxy cho scan/deep
│   └── chat.js      ← API proxy cho chat
├── public/
│   └── index.html   ← Toàn bộ giao diện
├── vercel.json      ← Cấu hình Vercel
└── README.md
```

## Deploy lên Vercel (15 phút)

### Bước 1 — Tạo tài khoản GitHub
1. Vào https://github.com → Sign up (miễn phí)
2. Xác nhận email

### Bước 2 — Upload code lên GitHub
1. Đăng nhập GitHub → nhấn **"New repository"**
2. Đặt tên: `vn-stock-ai` → nhấn **"Create repository"**
3. Nhấn **"uploading an existing file"**
4. Upload toàn bộ folder `vn-stock-app` (kéo thả)
5. Nhấn **"Commit changes"**

### Bước 3 — Deploy Vercel
1. Vào https://vercel.com → Sign up bằng GitHub
2. Nhấn **"New Project"**
3. Chọn repo `vn-stock-ai` → nhấn **"Import"**
4. Nhấn **"Deploy"** — chờ ~1 phút

### Bước 4 — Thêm API Key
1. Trong Vercel dashboard → nhấn vào project
2. Vào **Settings → Environment Variables**
3. Nhấn **"Add New"**
   - Name: `ANTHROPIC_API_KEY`
   - Value: dán API key của bạn (sk-ant-api03-...)
4. Nhấn **"Save"**
5. Vào **Deployments → Redeploy** để áp dụng

### Bước 5 — Lấy link dùng
Vercel tự tạo link dạng: `https://vn-stock-ai-xxx.vercel.app`
→ Dùng được trên mọi thiết bị, kể cả iPhone!

## Lấy Anthropic API Key
1. Vào https://console.anthropic.com
2. Đăng ký → vào **API Keys** → **Create Key**
3. Nạp credit tối thiểu $5 tại Settings → Billing
4. Copy key dạng `sk-ant-api03-...`

## Tính năng
- 🔍 **Scan** nhiều mã cùng lúc, xếp hạng cơ hội
- 🔬 **Phân tích sâu** checklist Value/Growth/Safety
- 📋 **Danh mục** theo dõi với cảnh báo rủi ro
- 💬 **Chat AI** tự do về bất kỳ cổ phiếu nào
- ⚡ Powered by Claude Haiku (~5-15 giây/request)
