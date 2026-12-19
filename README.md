# Nhom-7-Viet-Nam-va-ASEAN# 
Phân tích thu nhập và tuổi thọ của Việt Nam so với một số nước ASEAN từ năm 2000, dùng dữ liệu World Bank WDI.
Câu hỏi
1. Thu nhập bình quân đầu người của Việt Nam thay đổi ra sao so với khu vực từ năm 2000?
2. Tuổi thọ có đi cùng thu nhập không?
Kết luận:
> Nhóm điền sau khi chạy xong notebook (mỗi câu 1–2 dòng, kèm con số).
- **Câu 1:**
-  Việt Nam tăng nhanh nhất khu vực. GDP bình quân đầu người năm 2025 gấp khoảng 3,55 lần năm 2000 (chỉ số 355), trong khi Indonesia là 249, Singapore 203, Thái Lan 193. Khoảng cách thu hẹp: so với Thái Lan từ 34% lên 64%, so với Indonesia từ 66% lên 95%.
- **Câu 2:** …
- Tuổi thọ và thu nhập đi cùng chiều (hệ số tương quan khoảng 0,87), thu nhập gấp đôi đi cùng tuổi thọ cao hơn khoảng 2,9 năm.
Việt Nam luôn nằm cao hơn đường xu hướng của các nước còn lại: khoảng 6,0 năm (2000), 4,8 năm (2010), 3,3 năm (2020), 3,1 năm (2024). Khoảng cách này đang giảm dần.
Dữ liệu:
- GDP bình quân đầu người | NY.GDP.PCAP.KD | USD, giá cố định 2015 
- Tuổi thọ khi sinh, tổng | SP.DYN.LE00.IN | năm 

- Nguồn: World Bank, World Development Indicators (https://databank.worldbank.org/source/world-development-indicators).
- Nước: Việt Nam, Thái Lan, Indonesia, Singapore, Malaysia, Philippines, Campuchia.
- Giai đoạn: 2000 đến năm mới nhất có số liệu.
- Ngày tải: 16/12/2026
Cách chạy:
```bash
git clone <địa-chỉ-repo>
cd Nhom-7-Viet-Nam-va-ASEAN
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/analysis.ipynb
```
Trong Jupyter chọn *Kernel → Restart & Run All*. Lần đầu notebook cần Internet để tải dữ liệu từ API của World Bank; các lần sau đọc lại từ `data/raw/`. Muốn tải lại dữ liệu mới, đặt `REFRESH = True` trong ô cấu hình.


| Vai | Thành viên | Việc chính | Pull request |
|---|---|---|---|
| Điều phối | Trương Kim Anh Thư | Chia việc, họp nhanh, trình bày kết quả | *(#)* |
| Kỹ sư dữ liệu | Nguyễn Ngọc Mai | Lấy dữ liệu, ghi nguồn và giấy phép, làm sạch | *(#)* |
| Phân tích viên | Vũ Bảo Gia | Trả lời hai câu hỏi bằng pandas | *(#)* |
| Trực quan, kể chuyện | Phạm Tiến Dũng | Vẽ biểu đồ, viết slide kết quả | *(#)* |
| Kiểm định, tài liệu | Mai Thị Hoàng Anh | Duyệt pull request, chạy lại notebook, viết README, rà checklist đạo đức | *(#)* |

