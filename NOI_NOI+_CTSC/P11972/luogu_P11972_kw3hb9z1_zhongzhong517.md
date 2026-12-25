## 题意
初始有一些障碍物，满足有至少一条不经过障碍物的 $(1,1)$ 到 $(n,m)$ 的路径。有 $q$ 次操作，每次把一个点设为障碍物，若仍然有至少一条不经过障碍物的 $(1,1)$ 到 $(n,m)$ 的路径，则输出 $1$，并将其变为障碍物，否则输出 $0$。
## 思路
一个点为 $(1,1)$ 到 $(n,m)$ 的必经之点只能为当前行只有一个全为可行点的区间且这个区间当前点左边的点下面都不可行，右边的点上面都不可行。判断十分简单，用 set 和树状数组实现，先用 set 找到区间，用树状数组判断即可。

此部分代码：
```cpp
bool check(int x, int y){
	set<int>::iterator it = st[x].lower_bound(y);
	if(tr[x].query(1, m) == m - (*it - *prev(it) - 1) && (x == 1 || tr[x - 1].query(y + 1, *it - 1) == *it - y - 1) && (x == n || tr[x + 1].query(*prev(it) + 1, y - 1) == y - *prev(it) - 1)) return 0;
	return 1;
}
```

修改也很简单，直接向上下左右的点暴力搜索，若找到一个可行点进不来或出不去，就标记为不可行。遇到不可行点停止搜索。

此部分代码：
```cpp
void update(int x, int y){
	c[x][y] = 1;
	tr[x].update(y, 1, m);
	st[x].insert(y);
    if(y > 1 && !c[x][y - 1] && (x == n || c[x + 1][y - 1])) update(x, y - 1);
    if(y < m && !c[x][y + 1] && (x == 1 || c[x - 1][y + 1])) update(x, y + 1);
    if(x > 1 && !c[x - 1][y] && (y == m || c[x - 1][y + 1])) update(x - 1, y);
    if(x < n && !c[x + 1][y] && (y == 1 || c[x + 1][y - 1])) update(x + 1, y);
}
```
## 完整代码
```cpp
#include <bits/stdc++.h>
using namespace std;
class BIT{
	private:
		int tr[1005];
		int lowbit(int x){
			return x & (-x);
		}
	public:
		void update(int x, int k, int n){
			for(int i = x; i <= n; i += lowbit(i)) tr[i] += k;
		}
		int query(int l, int r){
			int res = 0;
			for(int i = r; i > 0; i -= lowbit(i)) res += tr[i];
			for(int i = l - 1; i > 0; i -= lowbit(i)) res -= tr[i];
			return res;
		}
};
BIT tr[1005];
set<int> st[1005];
int n, m, q, c[1005][1005], dp[1005][1005];
bool check(int x, int y){
	set<int>::iterator it = st[x].lower_bound(y);
	if(tr[x].query(1, m) == m - (*it - *prev(it) - 1) && (x == 1 || tr[x - 1].query(y + 1, *it - 1) == *it - y - 1) && (x == n || tr[x + 1].query(*prev(it) + 1, y - 1) == y - *prev(it) - 1)) return 0;
	return 1;
}
void update(int x, int y){
	c[x][y] = 1;
	tr[x].update(y, 1, m);
	st[x].insert(y);
    if(y > 1 && !c[x][y - 1] && (x == n || c[x + 1][y - 1])) update(x, y - 1);
    if(y < m && !c[x][y + 1] && (x == 1 || c[x - 1][y + 1])) update(x, y + 1);
    if(x > 1 && !c[x - 1][y] && (y == m || c[x - 1][y + 1])) update(x - 1, y);
    if(x < n && !c[x + 1][y] && (y == 1 || c[x + 1][y - 1])) update(x + 1, y);
}
int main(){
	cin >> n >> m;
	for(int i = 1; i <= n; i++){
		for(int j = 1; j <= m; j++) cin >> c[i][j];
	}
	dp[1][1] = 1;
	for(int i = 1; i <= n; i++){
		for(int j = 1; j <= m; j++){
			if(i == 1 && j == 1) continue;
			if(c[i][j]) continue;
			dp[i][j] = dp[i - 1][j] | dp[i][j - 1];
		}
	}
	for(int i = 1; i <= n; i++){
		for(int j = 1; j <= m; j++){
			if(!dp[i][j]) c[i][j] = 1;
		}
	}
	memset(dp, 0, sizeof dp);
	dp[n][m] = 1;
	for(int i = n; i >= 1; i--){
		for(int j = m; j >= 1; j--){
			if(i == n && j == m) continue;
			if(c[i][j]) continue;
			dp[i][j] = dp[i + 1][j] | dp[i][j + 1];
		}
	}
	for(int i = 1; i <= n; i++){
		for(int j = 1; j <= m; j++){
			if(!dp[i][j]) c[i][j] = 1;
		}
	}
	for(int i = 1; i <= n; i++){
		st[i].insert(0);
		st[i].insert(m + 1);
		for(int j = 1; j <= m; j++){
			if(c[i][j]) tr[i].update(j, 1, m), st[i].insert(j);
		}
	}
	cin >> q;
	while(q--){
		int x, y;
		cin >> x >> y;
		if(c[x][y] == 1){
			cout << 1 << "\n";
			continue;
		}
		if(!check(x, y)){
			cout << 0 << "\n";
			continue;
		}
		cout << 1 << "\n";
		update(x, y);
	}
	return 0;
}
```
