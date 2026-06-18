# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

## Nội dung Prompt sau khi tối ưu

```text
Bạn hãy đóng vai một Giảng viên Java giàu kinh nghiệm, có phong cách giảng dạy trực quan và dễ hiểu.

Dựa trên đoạn tài liệu về Garbage Collection (GC) trong Java được cung cấp, hãy thực hiện các yêu cầu sau:

1. Tóm tắt kiến thức dưới dạng bảng so sánh giữa Young Generation và Old Generation.
2. Bảng phải gồm các tiêu chí:
   - Các vùng con bên trong
   - Loại đối tượng lưu trữ
   - Điều kiện kích hoạt GC
   - Tốc độ thực thi của GC
3. Sau bảng so sánh, hãy vẽ một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng từ khi được tạo bằng từ khóa new tại Eden Space, đi qua Survivor Space và được thăng cấp lên Old Generation.
4. Trình bày ngắn gọn, dễ ghi nhớ, phù hợp cho sinh viên ôn tập trước khi thi.
```

## Phản hồi từ AI sau khi chạy thử Prompt

```markdown
# Tóm tắt Garbage Collection (GC) trong Java

## Bảng so sánh Young Generation và Old Generation

| Tiêu chí | Young Generation | Old Generation |
|-----------|------------------|----------------|
| Các vùng con bên trong | Eden Space, Survivor S0, Survivor S1 | Không được chia nhỏ trong tài liệu |
| Loại đối tượng lưu trữ | Đối tượng mới được tạo và các đối tượng có thời gian sống ngắn | Các đối tượng tồn tại lâu, đã sống sót qua nhiều lần Minor GC |
| Điều kiện kích hoạt GC | Khi Eden Space đầy sẽ kích hoạt Minor GC | Khi Old Generation đầy sẽ kích hoạt Major GC hoặc Full GC |
| Tốc độ thực thi của GC | Nhanh hơn vì chỉ xử lý một phần bộ nhớ Heap | Chậm hơn vì phải quét vùng bộ nhớ lớn hơn |
| Mức độ ảnh hưởng | Ảnh hưởng ít đến ứng dụng | Có thể gây Stop-The-World và làm dừng ứng dụng trong thời gian đáng kể |

---

## Sơ đồ ASCII mô tả vòng đời của đối tượng

+------------------+
| new Object()     |
+------------------+
          |
          v
+------------------+
| Eden Space       |
+------------------+
          |
          | Eden đầy
          v
+------------------+
| Minor GC         |
+------------------+
          |
          | Nếu còn được tham chiếu
          v
+------------------+
| Survivor S0/S1   |
+------------------+
          |
          | Sống sót qua nhiều lần
          | Minor GC
          v
+------------------+
| Old Generation   |
+------------------+
          |
          | Old Generation đầy
          v
+------------------+
| Major / Full GC  |
+------------------+

---

## Ghi nhớ nhanh

- Đối tượng mới → Eden.
- Eden đầy → Minor GC.
- Sống sót nhiều lần → Survivor.
- Đủ tuổi → Old Generation.
- Old Generation đầy → Major/Full GC.
- Full GC chậm và có thể gây Stop-The-World.
```
