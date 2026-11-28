# 🚛 ColeVN - Cổng Báo Cáo & Dự Án Doanh Nghiệp (COLE Academy)

Kho lưu trữ tập trung các cổng chuyên đề, báo cáo điều hành và công cụ chuyển đổi số bằng AI cho các doanh nghiệp đối tác của COLE Academy.

---

## 🌐 Các Đường Dẫn Trực Tiếp (Live Web trên GitHub Pages)

* 🏢 **Trang Chủ Cổng Tổng (ColeVN Hub):**  
  👉 **[https://sunlight3d.github.io/ColeVN/](https://sunlight3d.github.io/ColeVN/)**

* 🚛 **Cổng Chuyên Đề Thắng Lợi Logistics:**  
  👉 **[https://sunlight3d.github.io/ColeVN/ThangLoiLogistics/](https://sunlight3d.github.io/ColeVN/ThangLoiLogistics/)**

* 📊 **Dashboard Điều Phối & KPI Tuần 47 (Lab 2):**  
  👉 **[https://sunlight3d.github.io/ColeVN/ThangLoiLogistics/lab2/](https://sunlight3d.github.io/ColeVN/ThangLoiLogistics/lab2/)**

---

## 🏗️ Cấu Trúc Thư Mục Chuẩn Hóa

```text
ColeVN/
├── index.html                           # Cổng Master Portal của COLE VN (điều hướng các doanh nghiệp)
├── README.md                            # Tài liệu hướng dẫn
├── lab2/                                # Chuyển hướng tự động sang ThangLoiLogistics/lab2/
│   └── index.html
└── ThangLoiLogistics/                   # Thư mục chuyên đề Thắng Lợi Logistics
    ├── index.html                       # Cổng riêng Thắng Lợi Logistics (Lab 1 -> Lab 5)
    ├── assets/                          # Kho tài nguyên tải về (.xlsx, .zip)
    │   ├── Lab1_Trucking_Master_Sheet_HoanChinh.xlsx
    │   └── thangloi-logistics-chuan-hoa-excel-header.zip
    └── lab2/                            # Báo cáo thực hành Lab 2
        ├── index.html                   # Dashboard Web tương tác
        └── Lab2_BaoCao_KPI_Tuan47.xlsx  # File Excel công thức sống
```

---

## 💡 Hướng Dẫn Thêm Doanh Nghiệp / Bài Lab Mới

1. **Thêm bài Lab mới cho Thắng Lợi Logistics:**
   - Tạo thư mục `ThangLoiLogistics/lab3/`, `ThangLoiLogistics/lab4/`...
   - Đặt file web vào thành `index.html`.
   - Cập nhật danh mục trong `ThangLoiLogistics/index.html`.

2. **Thêm Doanh nghiệp / Đối tác mới:**
   - Tạo thư mục ngang hàng với `ThangLoiLogistics/` (ví dụ `ColeVN/DoanhNghiepMoi/`).
   - Thêm thẻ Card giới thiệu trong `index.html` gốc.
