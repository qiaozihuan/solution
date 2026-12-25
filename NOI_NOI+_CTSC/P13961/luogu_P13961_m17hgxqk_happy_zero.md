如果直接做的话，无法确定什么时候牌满了，而这个又是必须的，因为牌是否满了的操作效果的不同的。不过好的一点是，操作效果只和牌是否满了有关系，和 $k$ 无关。

一个重要的观察是，手牌数量单调不减，因为打出一张牌一定摸 $\ge 1$ 张牌，从这个可以推出，存在一个 $x$，使得摸到 $[1,x]$ 时牌未满，$[x+1,m]$ 时牌是满的。**$x$ 前后是独立的，所以不需要一开始就得知 $x$（枚举显然复杂度不行），只需要想办法分别做前后后拼起来。**

第一部分。

先把 dp 需要的信息列出来：当前摸完了 $[1,i]$ 的牌，有 $j$ 张手牌，后空翻有 $x$ 张，快斩有 $y$ 张是否可行。状态超了，先想办法缩减状态。

**首先去掉可以被其他信息表示的信息**。在这题中，设初始手牌和 $[1,i]$ 中有 $s_i$ 张后空翻，那么 $j=n+s_i-x$，所以在保留 $i,x$ 时可以去掉 $j$，状态已经变成 $O(n^3)$ 的。

**然后是经典地，现在状态只记了可行性，太浪费了，考虑把一个信息扔进去。**$x$ 要用来表示 $j$ 不行，所以尝试 $y$。$y$ 的作用仅仅是推进摸牌进程，在 $i,x$ 相同时肯定越多越好，所以就可以设 $f_{i,x}$ 表示摸了 $i$ 张牌，有 $x$ 张后空翻时最多有多少张快斩，转移容易做到 $O(1)$。

其实这一部分还有别的做法，但上述做法比较无脑。

第二部分。

其实和第一部分差不多，还更简单了，因为不需要关注手牌。设 $g_{i,x,y}$ 表示还需要摸 $[i,n]$，有 $x$ 张后空翻，$y$ 张快斩是否能打完，此时 $y$ 在可行的前提下越小越好，因为前一部分能剩 $\ge y$ 张两部分才能拼起来，也可以扔到 dp 的答案中，转移也容易做到 $O(1)$。

拼起来就比较简单了。枚举 $i,x$，要求 $f_{i,x}\ge g_{i,x}$，此时 $k$ 为 $n+s_i-x$，更新答案。

总复杂度 $O(m(n+m))$。

:::info[code 1.5k]{open}
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2505;
const int INF = 1e9;  
int f[N][N << 1], g[N][N << 1], s[N];
char a[N];
inline void chmax(int &x, int y) { if (x < y) x = y; }
inline void chmin(int &x, int y) { if (x > y) x = y; }
inline void solve() {
	int n, m; cin >> n >> m;
	int c1 = 0, c2 = 0; 
	for (int i = 1; i <= n; i++) {
		char x; cin >> x;
		c1 += x == 'B', c2 += x == 'Q';
	}
	for (int i = 1; i <= m; i++) 
		cin >> a[i], s[i] = s[i - 1] + (a[i] == 'B');
	for (int i = 0; i <= m + 1; i++)
		for (int j = 0; j <= n + m + 3; j++) 
			f[i][j] = -INF, g[i][j] = INF;  
	f[0][c1] = c2;
	for (int i = 0; i <= m; i++) 
		for (int j = 0; j <= n + m; j++) {
			if (f[i][j] < 0) continue; 
			if (j) chmax(f[i + 2][j - 1 + (a[i + 1] == 'B') + (a[i + 2] == 'B')], 
				f[i][j] + (a[i + 1] == 'Q') + (a[i + 2] == 'Q'));
			if (f[i][j]) chmax(f[i + 1][j + (a[i + 1] == 'B')], f[i][j] - (a[i + 1] != 'Q')); 
		}
	for (int i = 0; i <= n + m; i++) g[m + 1][i] = 0;
	for (int i = m; i ; i--)
		for (int j = 0; j <= n + m; j++) {
			if (j) chmin(g[i][j], max(0, g[i + 1 + (i != m)][j + (a[i] == 'B') - 1] - (a[i] == 'Q')));
			chmin(g[i][j], max(0, g[i + 1][j + (a[i] == 'B')] - (a[i] == 'Q')) + 1); 
		} 
	int ans = INF; 
	for (int i = 0; i <= m; i++) 
		for (int j = 0; j <= s[i] + c1; j++)
			if (f[i][j] >= g[i + 1][j])
				ans = min(ans, n + s[i] + c1 - j);
	if (ans == INF) cout << "IMPOSSIBLE\n";
	else cout << ans << '\n'; 
}
int main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int T; cin >> T;
	while (T--) solve(); 
	return 0; 
}
```
:::
