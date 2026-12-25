**题意**：给定一个 $N \times M$ 的网格，现在要在该网格图中构造一棵生成树，使其直径为 $K$。

首先答案的上界一定为 $N \times M - 1$，接下来，由于左下角和右下角的最短距离是矩形边长，下界为 $N + M - 2$。

![1.png](https://www.helloimg.com/i/2025/01/10/6780dc819c3b5.png)

尝试构造一个长度接近上界的，需要先将周围的点按照上右下左的方向连接，于是我们希望剩下的节点不会影响答案。我们可以采用如图所示的做法。在该图中，虚线表示不影响直径的点和边。

这样构造有一定问题。当直径过小时，可能存在两条虚线长度相加大于直径的情况。因此，我们对于 $k \le 2N + M$ 时进行新的构造，如图所示。

![2.png](https://www.helloimg.com/i/2025/01/10/6780ddb985d15.png)

当此时直径较小时，可以在左侧加点，使其满足，如图所示。

![3.png](https://www.helloimg.com/i/2025/01/10/6780dc81d15cf.png)

但是，当 $M$ 为偶数时，该方法可能会失效，如图，红色的部分会代替直径，使直径偏大。此时，若 $N$ 是奇数则右转 $90\degree$。若两者均为偶数则无解。

![4.png](https://www.helloimg.com/i/2025/01/10/6780dc819a18b.png)

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1005;
int n, m, d, used[N][N];
int dx[] = {-1, 0, 1, 0};
int dy[] = {0, 1, 0, -1};

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);

	cin >> n >> m >> d;

	if(d >= n * m){
		cout << "NIE\n";
		return 0;
	}
	if(d < n + m - 2){
		cout << "NIE\n";
		return 0;
	}

	if(n == 1){
		cout << "TAK\n";
		for(int i = 2; i <= m; i++)
			cout << "1 " << i - 1 << " 1 " << i - 0 << "\n";
		return 0;
	}
	if(m == 1){
		cout << "TAK\n";
		for(int i = 2; i <= n; i++)
			cout << i - 1 << " 1 " << i << " 1\n";
		return 0;
	}

	if(d == n + m - 2){
		if(n % 2 == 0 && m % 2 == 0){
			cout << "NIE\n";
			return 0;
		}
		if(n % 2 == 1 && m % 2 == 0 && n > 2){
			cout << "TAK\n";
			int mid = max(2, (n + 1) >> 1);
			for(int i = 1; i < m; i++){
				cout << mid << " " << i << " " << mid << " " << i + 1 << "\n";
				used[mid][i] = 1;
				used[mid][i + 1] = 1;
			}
			for(int i = 1; i < mid; i++){
				cout << i << " 1 " << i + 1 << " 1\n";
				used[i][1] = used[i + 1][1] = 1;
			}
			for(int i = mid; i < n; i++){
				cout << i << " " << m << " " << i + 1 << " " << m << "\n";
				used[i][m] = used[i + 1][m] = 1;
			}
			d -= n + m - 2;
			for(int i = 2; i <= d + 1; i++){
				cout << 1 << " " << i - 1 << " " << 1 << " " << i << "\n";
				used[1][i] = used[1][i - 1] = 1;
			}
			for(int i = 1; i < mid; i++)
				for(int j = 1; j <= m; j++)
					if(!used[i][j])
						cout << i << " " << j << " " << i + 1 << " " << j << "\n";
			for(int i = mid + 1; i <= n; i++)
				for(int j = 1; j <= m; j++)
					if(!used[i][j])
						cout << i << " " << j << " " << i - 1 << " " << j << "\n";
			return 0;
		}
	}
	cout << "TAK\n";

	if(d <= n + n + m - 3 && m > 2){
		int mid = max(2, (m + 1) >> 1);
		for(int i = 1; i < n; i++){
			cout << i << " " << mid << " " << i + 1 << " " << mid << "\n";
			used[i][mid] = 1;
			used[i + 1][mid] = 1;
		}
		for(int i = 1; i < mid; i++){
			cout << "1 " << i << " 1 " << i + 1 << "\n";
			used[1][i] = used[1][i + 1] = 1;
		}
		for(int i = mid; i < m; i++){
			cout << n << " " << i << " " << n << " " << i + 1 << "\n";
			used[n][i] = used[n][i + 1] = 1;
		}
		d -= n + m - 2;
		for(int i = 2; i <= d + 1; i++){
			cout << i - 1 << " " << 1 << " " << i << " " << 1 << "\n";
			used[i - 1][1] = used[i][1] = 1;
		}

		for(int i = 1; i <= n; i++){
			for(int j = 1; j < mid; j++)
				if(!used[i][j])
					cout << i << " " << j << " " << i << " " << j + 1 << "\n";
			for(int j = mid + 1; j <= m; j++)
				if(!used[i][j])
					cout << i << " " << j - 1 << " " << i << " " << j << "\n";
		}
		return 0;
	}

	for(int i = 1; i <= n; i++) used[i][0] = used[i][m + 1] = 1;
	for(int i = 1; i <= m; i++) used[0][i] = used[n + 1][i] = 1;
	int dir = 0, x = n, y = 1;
	if(m == 2) y = 2, dir = 3;
	used[x][y] = 1;
	while(d--){
		cout << x << " " << y << " ";
		if(used[x + dx[dir]][y + dy[dir]]) dir = (dir + 1) % 4;
		x += dx[dir], y += dy[dir];
		cout << x << " " << y << "\n";
		used[x][y] = 1;
	}

	dir = (dir + 1) % 4;
	for(int i = 1; i <= n; i++){
		for(int j = 1; j <= m; j++){
			if(!used[i][j])
				cout << i << " " << j << " " << i + dx[dir] << " " << j + dy[dir] << "\n";
		}
	}
	return 0;
}
```
