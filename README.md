# 🔨 PromptForge

> Nơi rèn prompt AI cùng nhau — cộng đồng học, thử, và chia sẻ prompt AI hiệu quả nhất cho người Việt trẻ 16–28 tuổi.

**Group 4** · Single-file web app · Persistent localStorage

[![Demo](https://img.shields.io/badge/demo-live-D94E1F?style=flat-square)](#)
[![License](https://img.shields.io/badge/license-MIT-1A1410?style=flat-square)](#)

---

## ✨ Tính năng

| Tính năng | Mô tả |
|---|---|
| 🔐 **Đăng nhập / Đăng ký** | Tạo tài khoản bằng email, dữ liệu lưu vĩnh viễn trong trình duyệt |
| 🔍 **Khám phá prompts** | 9+ prompts seed, search, filter theo 6 lĩnh vực, sort theo vote/uses/mới |
| ⚡ **Try Live** | Chạy thử prompt với GPT-4o / Gemini Pro / Llama 3.1 — demo engine thông minh |
| 🔨 **Tạo prompt** | Đăng prompt mới, được +50 XP và mở khóa huy hiệu |
| 🔱 **Fork & Cải tiến** | Clone prompt của người khác với lineage (cha/con) |
| ▲ **Vote & 💬 Comment** | Upvote, bình luận, tác giả nhận XP |
| 🛤 **4 Lộ trình học** | Marketing · Sinh viên · Developer · Designer (14 bài học) |
| 🏅 **XP / Level / Badges** | 7 levels, 6 badges, gamification đầy đủ |
| 👤 **Profile** | Stats, badges, lịch sử prompt |

---

## 🚀 Deploy

Đây là **single-file HTML** — không cần build, không cần backend.

### Option A — GitHub Pages (đang đọc README này)
1. Vào tab **Settings** của repo
2. Sidebar → **Pages**
3. Source: chọn **Deploy from a branch** → branch `main` → folder `/ (root)` → **Save**
4. Đợi 1–2 phút, URL sẽ là: `https://<username>.github.io/<repo-name>`

### Option B — Netlify Drop (nhanh nhất)
1. Kéo thả file `index.html` vào https://app.netlify.com/drop
2. Có ngay URL `https://xxx.netlify.app`

### Option C — Local
Tải file `index.html` về máy → double-click → mở bằng trình duyệt.

---

## 🛠 Tech Stack

- **Vanilla JavaScript** — không framework, không build step
- **localStorage** — persistent data layer (không cần server)
- **Modern CSS** — custom theme "Modern Blacksmith Workshop"
- **Google Fonts** — Fraunces (serif) + DM Sans + JetBrains Mono
- **Font Awesome 6** — icons

---

## 📐 Theme

**Modern Blacksmith Workshop** — phản ánh ẩn dụ "rèn prompt như rèn kim loại":

| Tone | Hex | Vai trò |
|---|---|---|
| Ink | `#1A1410` | Primary text, dark bg |
| Cream | `#FAF6EE` | Background |
| Ember | `#D94E1F` | Accent (lửa rèn) |
| Spark | `#E8B450` | Highlight |
| Coal | `#3A2F26` | Secondary dark |

---

## 📂 Cấu trúc

```
promptforge/
└── index.html      # Toàn bộ app trong 1 file (~84KB, 1300 dòng)
```

Phần trong `<script>`:
- **DB layer** — localStorage với normalize-on-load (chống corrupt data)
- **XP / Level / Badges** — gamification engine
- **Router** — view switching (home/explore/tracks/create/profile)
- **Demo AI engine** — phản hồi khác nhau theo nội dung prompt
- **Components** — render functions cho từng view

---

## 🎯 Project Context

Đây là sản phẩm demo cho môn học, dựa trên Business Model Canvas:

- **Problem:** 90% người Việt trẻ đã dùng ChatGPT nhưng phần lớn dùng như Google — bỏ lỡ 50–70% giá trị thật.
- **HMW:** Build a community-driven workshop where young Vietnamese learners can practice, test, and learn AI prompting from each other's verified work.
- **Market:** Multi-sided platform (Learners + Contributors)
- **Pricing:** Premium 99k₫/tháng (1/5 ChatGPT Plus), break-even chỉ 163 user

---

## 📝 License

MIT — sử dụng tự do cho mục đích học tập và phi thương mại.

---

**Made with 🔥 by Group 4** · Hà Nội, 2026
