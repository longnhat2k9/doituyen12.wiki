Bài viết này sẽ liệt kê các khái niệm trong đồ thị

# I. Khái niệm
## 1. Khái niệm
- **Đồ thị:** cấu trúc biểu diễn đối tượng và mối quan hệ giữa chúng

**ĐỒ THỊ GỒM**
- **Đỉnh (Vertex/Node):** biểu diễn các đối tượng
- **Cạnh (Edge):** biểu diễn mối quan hệ giữa các đỉnh

## 2. Phân loại

### Đồ thị vô hướng
Là đồ thị chỉ có các đỉnh và các canh là các đường nối giữa 2 đỉnh (liên kết với nhau 2 chiều)\
<img src="https://i.ibb.co/MDrdTHy0/graph-3.png" alt="graph (3)" border="0">

### Đồ thị có hướng
Là đồ thị có các đỉnh và các canh là các đường nối giữa 2 đỉnh theo 1 chiều nhất định\
<img src="https://i.ibb.co/Jj0Hcm3P/graph-4.png" alt="graph (4)" border="0">

### Đồ thị có trọng số
Là đồ thị trên các cạnh có trọng số\
<img src="https://i.ibb.co/ymBfccmV/graph-5.png" alt="graph (5)" border="0">

## 3. Bậc của đỉnh (Degree)
- **Đồ thị vô hướng:** Bậc của một đỉnh là số cạnh nối với đỉnh đó
- **Đồ thị có hướng:** 
  - **Bậc vào:** số cạnh đi vào đỉnh
  - **Bậc ra:** số cạnh đi ra khỏi đỉnh

## 4. Đường đi và chu trình
- **Đường đi** là dãy các đỉnh liên tiếp được nối với nhau bằng cạnh
- **Chu trình** là đường đi bắt đầu và kết thúc tại cùng một đỉnh

## 5. Đồ thị liên thông
Đồ thị là liên thông khi từ 1 đỉnh bất kì có thể đi đến mọi đỉnh trong đồ thị
 
# II. Cách biểu diễn đồ thị
Gồm 3 cách:
- Ma trận kề
- Danh sách cạnh
- Danh sách kề

## 1. Ma trận kề
- Ma trận kề của đồ thị là mảng 2 chiều với các phân tử 1 và 0 với $a_{i,j} = 1$ là có đường đi từ $i$ đến $j$
- Với đồ thị vô hướng thì nó đối xứng qua trục chéo của ma trận
- Triển khai: sử dụng mảng 2 chiều đánh dấu 0, 1 tương ứng với các cạnh

**VD**

|Đồ thị|Ma trận kề|
|---|---|
|<img src="https://i.ibb.co/N6jKrZg3/graph-6.png" alt="graph (6)" border="0">|<img src="https://i.ibb.co/jP3Fxznj/Screenshot-From-2026-10-08-23-46-18.png" alt="Screenshot From 2026 10 08 23 46 18" border="0">|

## 2. Danh sách cạnh
- Là danh sách các cạnh của đồ thị được liệt kê bằng hai đỉnh u và v được cạnh đó kết nối 
- Với đồ thị vô hướng thì cạnh u -> v tương đương với cạnh v -> u nên chỉ liệt kê 1 lần
- Triển khai: Dùng mảng pair, multimap,... để lưu danh sách các cạnh lần lượt

**VD**

|Đồ thị|Danh sách cạnh|
|---|---|
|<img src="https://i.ibb.co/N6jKrZg3/graph-6.png" alt="graph (6)" border="0">|<img src="https://i.ibb.co/qY42yZ7S/Screenshot-From-2026-10-08-23-50-08.png" alt="Screenshot From 2026 10 08 23 50 08" border="0">|

## 3. Danh sách kề
- Là danh sách các đỉnh mà từ đỉnh này có thể đi trực tiếp tới đỉnh đó qua 1 cạnh
- Triển khai: tạo 2 vectơ lồng nhau hoặc sử dụng mảng có kiểu dữ liệu là vectơ 

**VD**

|Đồ thị|Danh sách kề|
|---|---|
|<img src="https://i.ibb.co/N6jKrZg3/graph-6.png" alt="graph (6)" border="0">|<img src="https://i.ibb.co/hJcMgH3c/Screenshot-From-2026-10-08-23-55-11.png" alt="Screenshot From 2026 10 08 23 55 11" border="0">|

## 4. So sánh ưu nhược điểm

|Cách biểu diễn|Ưu điểm|Nhược điểm|
|---|---|---|
|Ma trận kề|Đơn giản, dễ cài đặt, dễ kiểm tra cạnh giữa 2 đỉnh bất kì|Tốn bộ nhớ do lưu bằng mảng 2 chiều|
|Danh sách cạnh|Đơn giản, dễ cài đặt, tiết kiệm bộ nhớ|Khi cần duyệt thì phải duyệt toàn bộ từ đầu đến cuối gây tốn thời gan và tài nguyên|
|Danh sách kề|Dễ duyệt, tốn ít bộ nhớ, tốn ít tài nguyên|Việc kiểm tra giữa 2 điểm bất kì có cạnh hay không sẽ tốn thời gian hơn|

Và đến đây là hết bài viết, phần kĩ thuật xử lý sẽ được update trong bài sau

