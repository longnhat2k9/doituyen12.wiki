**[NOTE]** Trước khi bắt đầu
- Nếu chưa đọc lý thuyết đồ thị hãy đọc trước khi đọc bài này
- Các kỹ thuật này chủ yếu sử dụng danh sách kề để lưu trữ đồ thị

# 1. DFS
## Ý tưởng
- Ta nhận thấy từ $s$ có thể đi đến $t$ nếu $u$ là đỉnh kề của $s$ và $t$ là đỉnh kề của $u$. Từ đây ta sẽ suy ra từ $s$ có thể đi đến $u$, từ $u$ có thể đi đến $v$,... và cứ thế cho đến khi không đi được nữa.
- Đánh dấu các đỉnh đã đi qua để tránh đi lại

## Cách triển khai
- B1: Tạo danh sách kề
- B2: Tạo hàm DFS
  - Đánh dấu đỉnh đang thăm
  - Duyệt lần lượt các đỉnh kề với đỉnh đang thăm
    - Nếu đỉnh đó chưa thăm thì tiếp tục gọi đệ quy hàm DFS tới điểm đó
    - Nếu đỉnh đó đã thăm thì bỏ qua không thăm lại
- B3: Gọi hàm DFS từ hàm main bằng đỉnh bắt đầu

## Ví dụ

### Đề bài
Cho đồ thị vô hướng G có $n$ đỉnh từ $1$ đến $n$ và $m$ cạnh nối đỉnh $i$ và $j$ $(1 \le n, m \le 1000, 1 \le i, j \le n)$. Liệt kê tất cả các đỉnh từ $1$ có thể đi tới nó.

### Example Input 1
```
6 8
1 2
1 3
1 4
2 4
3 4
3 5
3 6
5 6
```

### Example Output 1
```
1 2 3 4 5 6
```

### Example Input 2
```
10 8
1 2
2 4
2 5
4 8
4 9
3 7
3 6
6 10
```

### Example Output 2
```
1 2 4 5 8 9
```
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;

int d[100000];
long long n, k;
vector<long long>adj[100000];

void dfs(long long u)
{
	d[u] = 1;
	for(auto &v : adj[u])
	{
		if(d[v] == 0) dfs(v);
	}
}

int main()
{
	ios_base::sync_with_stdio(0); cin.tie(0);

	memset(d, 0, sizeof(d));

	cin >> n >> k;
	long long u, v;
	for(long long i = 0; i < k; i++)
	{
		cin >> u >> v;
		adj[u].push_back(v);
		adj[v].push_back(u);
	}

	d[1] = 1;
	dfs(1);

	for(long long i = 1; i <= n; i++)
	{
		if(d[i] == 1) cout << i << " ";
	}
}
```

# 2. BFS
## Ý tưởng
- Với ý tưởng như DFS nhưng thay vì ta đi thẳng tới đỉnh cuối cùng rồi quay trở lại thì ta thay đổi cách duyệt bằng cách duyệt dần các đỉnh kề với đỉnh đang duyệt cho đến khi đến khi không thể tiếp tục
- Mấu chốt để thay đổi cách duyệt từ việc chạy thẳng đến cuối thành đi hết các đỉnh kề trước khi đi sâu là sử dụng hàng đợi (queue)
## Triển khai
- B1: Tạo danh sách kề 
- B2: Tạo hàm BFS
  - Taọ vòng while điều kiện là hàng đợi không rỗng
  - Lấy giá trị trên cùng của queue
  - Duyệt từng đỉnh kề của đỉnh đang thăm
    - Nếu đỉnh đó chưa thăm thì đánh dấu đã thăm cho đỉnh đó và đẩy nó vào cuối hàng đợi
    - Nếu đỉnh đó đã thăm thì bỏ qua
  - Xóa đỉnh nằm ở đầu hàng đợi (đỉnh đang thăm) để chuyển sang đỉnh khác
- B3: Xử lý trong hàm main và gọi BFS
  - Đánh dấu điểm đầu là đã thăm
  - Đẩy điểm đầu vào hàng đợi 
  - Gọi BFS

## VD
### Đề bài
Cho đồ thị vô hướng G có $n$ đỉnh từ $1$ đến $n$ và $m$ cạnh nối đỉnh $i$ và $j$ $(1 \le n, m \le 1000, 1 \le i, j \le n)$. Liệt kê tất cả các đỉnh từ $1$ có thể đi tới nó.

### Example Input 1
```
6 8
1 2
1 3
1 4
2 4
3 4
3 5
3 6
5 6
```

### Example Output 1
```
1 2 3 4 5 6
```

### Example Input 2
```
10 8
1 2
2 4
2 5
4 8
4 9
3 7
3 6
6 10
```

### Example Output 2
```
1 2 4 5 8 9
```
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;

long long n, k;
vector<long long>adj[100000];
int d[100000];
queue<long long>q;

void bfs()
{
	long long u;
	while(!q.empty())
	{
		u = q.front();
		d[u] = 1;
		for(auto &v : adj[u])
		{
			if(d[v] == 0) q.push(v);
		}
		q.pop();
	}
}

int main()
{
	ios_base::sync_with_stdio(0); cin.tie(0);

	memset(d, 0, sizeof(d));
	cin >> n >> k;
	long long u, v;
	for(long long i = 0; i < k; i++)
	{
		cin >> u >> v;
		adj[u].push_back(v);
		adj[v].push_back(u);
	}

	q.push(1);
	bfs();

	for(long long i = 1; i <= n; i++)
	{
		if(d[i] == 1) cout << i << " ";
	}
}
```