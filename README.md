# Phân tích Doanh thu Superstore

## Tổng quan
Dự án phân tích dữ liệu bán hàng của Superstore (10,000+ đơn hàng) nhằm:
- Đánh giá hiệu quả kinh doanh tổng thể
- Xác định sản phẩm chủ lực và sản phẩm thua lỗ
- Phân tích tác động của chiết khấu đến lợi nhuận
- Đề xuất chiến lược kinh doanh

## Công nghệ sử dụng
- Python (Pandas, Matplotlib, Seaborn): Làm sạch dữ liệu, phân tích thống kê
- Power BI: Xây dựng Dashboard tương tác
- Jupyter Notebook: Ghi chú và trình bày quy trình phân tích

## Dashboard Preview

### Trang 1: Tổng quan
![Tổng quan](images/dashboard_overview.png)

### Trang 2: Phân tích sản phẩm
![Phân tích sản phẩm](images/dashboard_products.png)

### Trang 3: Địa lý & Khách hàng
![Địa lý & Khách hàng](images/dashboard_geo.png)

## 🔍 Insights chính

1. **Doanh thu & Lợi nhuận**
   - Tổng doanh thu: **2.3 triệu USD**
   - Tổng lợi nhuận: **286K USD** (tỷ lệ 12.4%)

2. **Sản phẩm**
   - **Technology** là danh mục đóng góp doanh thu cao nhất
   - **Tables** và **Bookcases** là 2 sản phẩm bị lỗ nhiều nhất

3. **Chiết khấu**
   - Chiết khấu >30% khiến lợi nhuận âm ở hầu hết sản phẩm

4. **Địa lý & Khách hàng**
   - Khu vực **West** và **East** chiếm 60% doanh thu
   - Phân khúc **Consumer** là khách hàng chính (51% doanh thu)

## Đề xuất giải pháp

1. **Giảm chiết khấu** cho Tables và Bookcases xuống dưới 20%
2. **Tập trung marketing** vào khu vực West/East và phân khúc Consumer
3. **Đẩy mạnh** danh mục Technology

##  Cấu trúc dự án
superstore-sales-analysis/
├── README.md
├── data/
│ ├── data.csv
│ └── superstore_cleaned.csv
├── notebooks/
│ ├── 01_data_cleaning.ipynb
│ └── 02_eda_analysis.ipynb
├── dashboard/
│ └── Superstore_Dashboard.pbix
└── images/
└── dashboard_*.png


## Cách chạy lại dự án

```bash
# Clone repository
git clone https://github.com/[username]/superstore-sales-analysis

# Cài đặt thư viện
pip install pandas numpy matplotlib seaborn jupyter

# Chạy Jupyter Notebook
jupyter notebook