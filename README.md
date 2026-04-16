# ASM
ML
# Unsupervised Machine Learning Project

##  Thông tin sinh viên
* **Họ và tên:** Trần Quốc Anh
* **Mã sinh viên:** 24022259
* **Giảng viên hướng dẫn:** thviet79@gmail.com

---

##  Giới thiệu dự án
Dự án tập trung vào việc nghiên cứu và triển khai các thuật toán **Học máy không giám sát (Unsupervised Learning)**. Mục tiêu chính là áp dụng các phương pháp phân cụm để giải quyết bài toán phân khúc khách hàng, từ đó tìm ra các đặc điểm chung giữa các nhóm đối tượng mà không cần dữ liệu được gán nhãn trước.

---

## 📂 Cấu trúc thư mục
Repository được tổ chức thành các thư mục riêng biệt cho từng nội dung nghiên cứu:

1. **`K-Means/`**: Triển khai thuật toán K-Means Clustering và phương pháp Elbow để tối ưu hóa số lượng cụm $k$.
2. **`Hierarchical/`**: Triển khai thuật toán phân cụm phân cấp (Agglomerative Clustering) và trực quan hóa sơ đồ cây Dendrogram.
3. **`EM-Algorithm/`**: Sử dụng thuật toán Expectation-Maximization thông qua Gaussian Mixture Models (GMM).
4. **`Customer-Segmentation/`**: 
    * `customer_segmentation.py`: Code phân tích tổng hợp trên tập dữ liệu thực tế.
    * `customer_data.csv`: Bộ dữ liệu hành vi khách hàng phục vụ cho bài toán.

---

##  Các công cụ sử dụng
Dự án được xây dựng trên ngôn ngữ Python với các thư viện chính:
* **Pandas & NumPy**: Xử lý và biến đổi dữ liệu.
* **Scikit-learn**: Triển khai các thuật toán Machine Learning.
* **Matplotlib & Seaborn**: Trực quan hóa kết quả phân cụm và phân tích thống kê.

---

##  Hướng dẫn thực hiện

### 1. Cài đặt môi trường
Đảm bảo bạn đã cài đặt Python (>= 3.8) và các thư viện cần thiết:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
