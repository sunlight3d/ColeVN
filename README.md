# 🚛 ColeVN - Cổng Tài Nguyên & Báo Cáo Thực Hành Logistics AI

Trung tâm điều hành và lưu trữ tập trung các Dashboard tương tác, bài thực hành kiểm toán cước 3 chiều và công cụ tự động hóa nghiệp vụ Logistics (COLE Logistics & AI Academy).

---

## 🌐 Trang Chủ Cổng Portal (Live Web)
👉 **[Truy cập Master Portal tại đây](https://sunlight3d.github.io/ColeVN/)**

### 📍 Các liên kết chuyên đề trực tiếp:
1. **Lab 2 - Dashboard Điều phối & KPI Vận tải Tuần 47:** [https://sunlight3d.github.io/ColeVN/lab2/](https://sunlight3d.github.io/ColeVN/lab2/)
2. **Lab 1 - Master Sheet Điều vận Hoàn chỉnh (.xlsx):** `assets/Lab1_Trucking_Master_Sheet_HoanChinh.xlsx`
3. **Kỹ năng Tự động hóa Excel Header & Auto Height (.zip):** `assets/thangloi-logistics-chuan-hoa-excel-header.zip`

---

## 🏗️ Cấu Trúc Thư Mục Mở Rộng (Dễ dàng thêm link mới)

Repo được thiết kế theo cấu trúc module đa liên kết:

```text
ColeVN/
├── index.html                  # Trang chủ Master Portal (Tìm kiếm, phân loại và điều hướng)
├── README.md                   # Tài liệu hướng dẫn
├── assets/                     # Kho lưu trữ các file tải về (.xlsx, .zip, .docx...)
│   ├── Lab1_Trucking_Master_Sheet_HoanChinh.xlsx
│   └── thangloi-logistics-chuan-hoa-excel-header.zip
└── lab2/                       # Module chuyên đề Lab 2
    ├── index.html              # Dashboard Web tương tác
    └── Lab2_BaoCao_KPI_Tuan47.xlsx
```

---

## 💡 Hướng Dẫn Thêm Báo Cáo / Link Mới Trong Tương Lai

Khi có bài thực hành hoặc dashboard mới (ví dụ `lab3`, `lab4`, `tools`...):

1. **Tạo thư mục mới** trong repo, ví dụ: `lab3/`
2. **Đặt file web** thành `lab3/index.html` (kèm file tài liệu nếu có).
3. **Thêm 1 thẻ card mới** vào danh sách trong file `index.html` gốc (chỉ cần copy thẻ `<article class="project-card">` và điền tiêu đề, link `./lab3/`).
4. **Commit & Push** lên GitHub:
   ```bash
   git add .
   git commit -m "feat: Add Lab 3 interactive audit report"
   git push origin main
   ```
   Hệ thống GitHub Pages sẽ tự động kích hoạt link mới: `https://sunlight3d.github.io/ColeVN/lab3/`!
