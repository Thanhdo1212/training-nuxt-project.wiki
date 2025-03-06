## 🏗️ Cấu trúc thư mục dự án
---

### 📂 Cấu trúc thư mục  

```bash
training-nuxt-project/
│── .nuxt/            # Thư mục build của NuxtJS
│── .output/          # Thư mục output sau khi build
│── node_modules/     # Thư viện phụ thuộc (dependencies)
│── pages/            # Thư mục chứa các trang của Nuxt
│   ├── products/     # Trang sản phẩm
│   │   ├── [id]/     # Trang chi tiết sản phẩm theo ID
│   │   │   ├── index.vue  # Component hiển thị chi tiết sản phẩm
│   │   ├── index.vue  # Trang danh sách sản phẩm
│── plugins/          # Plugin của Nuxt (nếu có)
│── public/           # Tài nguyên tĩnh (hình ảnh, favicon, v.v.)
│── server/           # Thư mục backend (nếu có API riêng)
│   ├── tsconfig.json # Cấu hình TypeScript cho server
│── stores/           # Quản lý trạng thái (Pinia/Vuex)
│   ├── ProductStore.js  # Store quản lý dữ liệu sản phẩm
│── .gitignore        # Loại bỏ các file không cần commit lên Git
│── app.vue           # File gốc của ứng dụng Vue/Nuxt
│── data.js           # Dữ liệu giả lập (nếu có)
│── nuxt.config.ts    # Cấu hình chính của NuxtJS (TypeScript)
│── package-lock.json # Quản lý phiên bản dependencies
│── package.json      # Cấu hình dependencies và scripts của dự án
│── README.md         # Tài liệu hướng dẫn sử dụng dự án
│── tsconfig.json     # Cấu hình TypeScript

