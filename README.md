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
- Ngày tải: *(điền ngày; notebook cũng ghi vào `data/raw/DOWNLOAD_INFO.txt`)*.
- Giấy phép: *(điền sau khi xác nhận trên trang chỉ số của World Bank. Dữ liệu mở của World Bank thường dùng CC BY 4.0, yêu cầu ghi nguồn.)*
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

## Cấu trúc thư mục

```
├── README.md
├── requirements.txt
├── data/
│   ├── raw/          # dữ liệu tải về, giữ nguyên
│   └── clean/        # dữ liệu đã làm sạch
├── notebooks/
│   └── analysis.ipynb
├── figures/          # biểu đồ xuất ra (PNG)
└── src/              # (tuỳ chọn) script riêng
```

## Xử lý dữ liệu và những điều cần lưu ý

- Notebook đánh dấu các năm tuổi thọ lệch quá 1 năm so với năm liền kề để nhóm đối chiếu thủ công.
- Điểm bị loại khỏi phân tích (nếu có) được liệt kê trong biến `EXCLUDE` của notebook và thay bằng giá trị nội suy tuyến tính. Ghi lý do ở đây:
  - *(ví dụ: tuổi thọ Việt Nam năm 2020 lệch khỏi xu hướng và khác với chuỗi của Liên Hợp Quốc, bộ nguồn đã đối chiếu: …)*
- Các biến cố có thật (sóng thần 2004 ở Indonesia, COVID-19 giai đoạn 2020–2022) **không** bị loại.
- Mức tuyệt đối của tuổi thọ khác nhau giữa các nguồn (World Bank, Liên Hợp Quốc, Bộ Y tế). Chỉ dùng một nguồn trong cùng một biểu đồ.

## Hạn chế

- Chỉ có một số nước ASEAN, chưa phải toàn khu vực.
- Tương quan giữa thu nhập và tuổi thọ không chứng minh quan hệ nhân quả.
- GDP bình quân đầu người không phản ánh phân phối thu nhập.
- World Bank có thể cập nhật lại số liệu quá khứ, nên kết quả có thể thay đổi giữa các lần tải.

- Ai làm gì

| Vai | Thành viên | Việc chính | Pull request |
|---|---|---|---|
| Điều phối | *(tên)* | Chia việc, họp nhanh, trình bày kết quả | *(#)* |
| Kỹ sư dữ liệu | *(tên)* | Lấy dữ liệu, ghi nguồn và giấy phép, làm sạch | *(#)* |
| Phân tích viên | *(tên)* | Trả lời hai câu hỏi bằng pandas | *(#)* |
| Trực quan, kể chuyện | *(tên)* | Vẽ biểu đồ, viết slide kết quả | *(#)* |
| Kiểm định, tài liệu | *(tên)* | Duyệt pull request, chạy lại notebook, viết README, rà checklist đạo đức | *(#)* |

## Quy trình làm việc trên GitHub

1. Mỗi người làm trên nhánh riêng, ví dụ `ten-ban/viec-lam`. Không đẩy trực tiếp lên `main`.
2. Commit nhỏ, thông điệp rõ.
3. Mở pull request, gắn người duyệt. Người duyệt chạy lại và comment trước khi gộp.
4. Mỗi thành viên có ít nhất một pull request đã được duyệt và gộp.

## Checklist đạo đức

- [ ] Ghi đủ nguồn dữ liệu, mã chỉ số, ngày tải.
- [ ] Đã xác nhận giấy phép dữ liệu và ghi vào README.
- [ ] Mọi điểm dữ liệu bị loại hoặc sửa đều được nêu rõ và có lý do.
- [ ] Kết luận không khẳng định quan hệ nhân quả khi chỉ có tương quan.
- [ ] Biểu đồ có tiêu đề, đơn vị, nguồn và không cắt trục gây hiểu lầm.
- [ ] Notebook chạy được từ đầu đến cuối trên máy người khác.
