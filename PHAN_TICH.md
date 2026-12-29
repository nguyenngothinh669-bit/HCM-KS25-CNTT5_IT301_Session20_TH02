# Phân tích và thiết kế: lịch khám Tâm Anh

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch khám | Không có | In toàn bộ lượt khám dạng `<i >. <BS> \| <giờ> \| <BN>` từ `0` | Lịch rỗng thì không in dòng nào |
| 2. Tra lượt khám | `code: str` | Các dòng của bác sĩ (giữ chỉ số trong lịch) + `<BS>: <k> lượt khám, từ vị trí <i> đến <j>` | Không có lượt khám: `<BS>: chưa có lượt khám (vị trí chèn <i>)`; mã sai: `Lỗi: Mã bác sĩ phải có dạng BS và 3 chữ số` |
| 3. Thêm lượt khám | `doctor`, `time_text`, `patient` (`str`) | `Đã thêm <BS> lúc <giờ> ở vị trí <i>` | `Lỗi: Mã bác sĩ phải có dạng BS và 3 chữ số`; `Lỗi: Giờ khám phải có dạng HH:MM từ 07:00 đến 17:00`; `Lỗi: Mã bệnh nhân phải có dạng BN và 4 chữ số`; `Lỗi: Bác sĩ <BS> đã có lịch lúc <giờ>` |
| 4. Thoát | Không có | `Lịch có <n> lượt khám. Tạm biệt!` | Thoát vòng lặp menu bình thường |

## 2. Luồng chương trình

1. Khởi tạo `visits = make_visits()`.
2. Lặp vô hạn:
   - In menu 1–4 (`show_menu()`).
   - Đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
   - Bọc xử lý trong `try ... except ValueError`:
     - `1`: `show_rows(visits, 0)`.
     - `2`: chuẩn hóa `doc = check_doctor(...)`, gọi `visits_of(visits, doc)`, in các lượt hoặc thông báo chưa có kèm vị trí chèn.
     - `3`: nhập bác sĩ, giờ, bệnh nhân; gọi `add_visit` và in vị trí đã chèn.
     - `4`: in `Lịch có <n> lượt khám. Tạm biệt!` và `return`.
     - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.
   - Khi bắt `ValueError`, in `Lỗi: <thông báo>` và quay lại menu.

## 3. first_position và after_last: giải thuật, chạy tay

- **Giải thuật**:
  - **B1**: Khởi tạo `lo = 0`, `hi = len(visits)`.
  - **B2**: Trong khi `lo < hi`:
    - Tính `mid = (lo + hi) // 2`.
    - Ở `first_position`: nếu `visits[mid][0] >= doctor` thì `hi = mid`, ngược lại `lo = mid + 1`.
    - Ở `after_last`: nếu `visits[mid][0] > doctor` thì `hi = mid`, ngược lại `lo = mid + 1`.
  - **B3**: Trả về `lo`.
- **Điểm khác nhau duy nhất**: điều kiện so sánh `>=` (ở `first_position`, thu hẹp về trái cả khi bằng `doctor` để tìm vị trí đầu) và `>` (ở `after_last`, đẩy `lo` qua phải khi bằng `doctor` để tìm vị trí ngay sau lượt cuối).

- **Chạy tay trên dữ liệu mẫu** (`len = 8`, `BS104` ở chỉ số `2, 3, 4`, `BS108` ở chỉ số `5`):
  - **`first_position(v, "BS104")`**:
    - Vòng 1: `lo=0, hi=8, mid=4`, `v[4]="BS104" >= "BS104"` → `hi=4`.
    - Vòng 2: `lo=0, hi=4, mid=2`, `v[2]="BS104" >= "BS104"` → `hi=2`.
    - Vòng 3: `lo=0, hi=2, mid=1`, `v[1]="BS101" < "BS104"` → `lo=2`. `lo == hi == 2` → trả **`2`**.
  - **`after_last(v, "BS104")`**:
    - Vòng 1: `lo=0, hi=8, mid=4`, `v[4]="BS104" <= "BS104"` → `lo=5`.
    - Vòng 2: `lo=5, hi=8, mid=6`, `v[6]="BS112" > "BS104"` → `hi=6`.
    - Vòng 3: `lo=5, hi=6, mid=5`, `v[5]="BS108" > "BS104"` → `hi=5`. `lo == hi == 5` → trả **`5`**.
  - **`first_position(v, "BS105")`** và **`after_last(v, "BS105")`**:
    - Cả hai đều hội tụ về `lo = 5` (vì `v[4]="BS104" < "BS105"` và `v[5]="BS108" > "BS105"`), trả **`5`** và **`5`** → `0` lượt, vị trí chèn `5`.

## 4. So với cách "gặp là dừng rồi đi hai phía"

- Cách "gặp là dừng rồi đi ngược, đi xuôi": nếu một bác sĩ có `k` lượt khám (trường hợp xấu nhất toàn bộ lịch `k = n`), sau khi tìm nhị phân $O(\log n)$ vẫn phải duyệt tuyến tính $O(k)$ bước để gom đủ đầu/cuối; ngoài ra dễ sai biên khi lùi/tiến quá `0` hoặc `len(visits)` (dễ sót lượt đầu hoặc lỗi chỉ số).
- Cách hai lần tìm kiếm nhị phân (`first_position` và `after_last`):
  - Thời gian tìm đoạn `[start, end)`: luôn $O(\log n)$ bất kể `k` lớn đến đâu (số lượt là `end - start` trong $O(1)$).
  - Bộ nhớ phụ: $O(1)$ cho hai chỉ số (và $O(k)$ nếu cắt lát `visits[start:end]`).

## 5. Thêm lượt khám và Big-O

- `add_visit` dùng `first_position` và `after_last` để khoanh đoạn `[start, end)` của bác sĩ ($O(\log n)$), sau đó tìm nhị phân theo giờ `visits[mid][1]` ngay trong đoạn `[start, end)` ($O(\log k)$) để kiểm tra trùng giờ và tìm vị trí chèn `lo`, rồi `visits.insert(lo, ...)` ($O(n)$ do dịch phần tử trong list).
- **Tổng Big-O**:
  - Tra cứu (`first_position`, `after_last`): $O(\log n)$ thời gian, $O(1)$ bộ nhớ phụ.
  - Thêm (`add_visit`): $O(\log n + n) = O(n)$ thời gian (do thao tác `list.insert`), $O(1)$ bộ nhớ phụ.
