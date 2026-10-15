**NOTE**
- Nếu chưa xem lý thuyết đồ thị vui lòng xem lại lý thuyết đồ thị
- Nếu chưa xem BFS và DFS vui lòng xem lại DFS và BFS
- Bài sẽ sử dụng cả ma trận kê, danh sách cạnh, danh sách kề tùy theo tình huống

Bây giờ ta sẽ đến với phần kiến thức về Loang

# Ý tưởng

Hãy tưởng tượng về trò chơi quen thuộc: mê cung. 
- Với trò chơi mê cung thì nếu như chúng ta dò đường nếu gặp đường cụt thì sẽ quay lại và cứ như thế đến khi tìm thấy được đích để thoát khỏi mê cung hay là đích đến một điểm nào đó trong mê cung
- Nếu ta mô phỏng trò chơi mê cung lại thành một bảng nhỏ để khi rót nước thì nước có thể chảy qua bảng thì ta sẽ thấy rằng nước sẽ đi và lấp dần các bước đi mà nó gặp, nếu như nước đi tới chỗ cụt thì khi nước đã lấp đầy ô cụt nó sẽ tràn sang các ô lân cận

Ý tưởng của loang cũng như vậy, nó sẽ đi liên tục ra các ô xung quanh nó để tìm kiếm đường thoát ra hay đường tới đích của đồ thị

# Triển khai

- B1: Đưa dữ liệu vào
  - Nếu dữ liệu được cho là ma trận kề thì lưu ma trận kề 
  - Nếu được cho là danh sách kề, danh sách cạnh thì xem xét giữ nguyên hoặc đưa về ma trận kề, nên đưa về ma trận kề nếu có thể để tiện trong việc loang
- B2: Loang
  - Như đã giải thích ý tưởng là đi về các ô xung quanh thì ta sẽ di chuyển về 4 hướng (lên, xuống, trái, phải), ô nào chưa đi qua thì ta tiến hành loang vào ô đó, ô nào đã loang rồi thì bỏ qua
  - Có thể thăm các điểm bằng DFS hoặc BFS nhưng khuyên dùng là BFS
  - Để tiện hơn ta có thể tạo mảng dx, dy với mỗi mảng gồm 4 phần tử $0, 1, 0, -1$ (thay đổi để phù hợp 4 hướng lên, xuống, trái, phải)
- B3: Giải yêu cầu bài toán

# Ví dụ

## Bài toán: Ốc sên ăn rau
Một khu vườn hình chữ nhật có kích thước NxM (N dòng, M cột). Ta đánh số các dòng từ 1 đến N theo chiều từ trên xuống dưới và các cột từ 1 đến M theo chiều từ trái qua phải để chia khu vườn thành các ô. Trong các ô đó, ngoài những ô là đất để người nông dân trồng rau vẫn có những ô là đá không thể trồng rau được. Một chú ốc sên xuất phát từ ô (x,y) (x là vị trí dòng, y là vị trí cột). Nếu ô xuất phát là đất, chú ốc sên có thể di chuyển sang 4 ô kề cạnh với ô đó (bên trái, bên phải, bên trên, bên dưới) và đương nhiên không thể di chuyển vào ô đá được. Trường hợp ô xuất phát là đá thì chú ốc sên không thể di chuyển đến ô nào khác.

**Yêu cầu:** Hãy tính xem chú ốc sên có thể di chuyển đến nhiều nhất là bao nhiêu ô để ăn rau?

## Dữ liệu vào: Từ tệp văn bản OCSEN.INP gồm:

- Dòng thứ nhất gồm 4 số nguyên N, M, X, Y (mỗi số cách nhau một khoảng trắng) (4 ≤ N ≤ 2000, 1 ≤ Y ≤ M ≤ 2000)
- Trong N dòng tiếp theo, mỗi dòng gồm M số nguyên 0 hoặc 1 Y (mỗi số cách nhau một khoảng trắng). Số 0 nghĩa là ô đó trồng rau, số 1 nghĩa là ô đá.

## Dữ liệu ra: Ghi ra tệp văn bản OCSEN.OUT gồm:
- 1 số nguyên là số lượng ô rau lớn nhất mà chú ốc sên có thể di chuyển đến để ăn rau. Nếu chú ốc sên không ăn được ô rau nào thì ghi kết quả là -1.

## Sample Input 
```
4 5 2 4 
0 0 1 0 0 
0 1 0 0 1 
1 0 0 0 0 
0 1 0 0 1 
```

## Sample Output
```
10
```

# Ràng buộc:

- Sub1: có 50% test tương ứng 50% số điểm của bài toán với N, M < 10;
- Sub2: có 30% test tương ứng 30% số điểm của bài toán với N, M ≤ 100;
- Sub3: có 20% test tương ứng 20% số điểm của bài toán với N, M ≤ 2 x 10³.;
 
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;

long long m, n, x, y;
long long d[2010][2010];
long long a[2010][2010];
queue<pair<long long, long long>>q;
long long ans = 0;
long long dx[4] = {1, 0, -1, 0};
long long dy[4] = {0, 1, 0, -1};

#define fi first
#define se second

void bfs()
{
	while(!q.empty())
	{
		ans++;
		auto f = q.front();
		for(long long k = 0; k < 4; k++)
		{
			if(d[f.fi + dx[k]][f.se + dy[k]] == 0 &&
				a[f.fi + dx[k]][f.se + dy[k]] == 0)
			{
				q.push({f.fi + dx[k], f.se + dy[k]});
				d[f.fi + dx[k]][f.se + dy[k]] = 1;
			}
		}

		q.pop();
	}
}

int main()
{
	ios_base::sync_with_stdio(0); cin.tie(0);

	cin >> m >> n >> x >> y;
	memset(a, 1, sizeof(a));
	memset(d, 0, sizeof(d));
	for(long long i = 1; i <= m; i++)
	{
		for(long long j = 1; j <= n; j++)
		{
			cin >> a[i][j];
		}
	}

	if(a[x][y] == 1)
	{
		cout << 0;
		return 0;
	}

	q.push({x, y});
	d[x][y] = 1;
	bfs();

	cout << ans;
}
```

# Ứng dụng
- Kỹ thuật này có thể ứng dụng để giải các bài toán trên ma trận yêu cầu tìm vùng phủ sóng, vùng liên thông hay tìm đường đi.
- Tùy yêu cầu đề bài mà phần loang có thể thay đổi
- Một số bài toán như trượt băng (chỉ được đổi hướng khi gặp chướng ngại vật) thì có thể cách hàm BFS hoạt động phải thay đổi, hay kết nối giữa 2 vùng liên thông có thể phải BFS nhiều lần (1 lần để tìm vùng và 1 lần để tìm đường nối 2 vùng)
- Va rất nhiều dạng đề khác

