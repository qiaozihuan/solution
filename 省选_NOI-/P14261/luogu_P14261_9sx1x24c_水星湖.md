怎么写了依托史。



下称 $r$ 相同的为一行。首先注意到，对于一行的所有点，一个人如果选了一个，就一定会选所有，否则显然不优。因此我们只关心一行中 $c$ 最大的点，令 $a_i=\max_{r_j=i} c_j$。 

考虑确定下来奶龙选哪些行之后，奶龙怎样走时间最短。设奶龙拿的行号构成集合 $S$，那么最小代价应该是 $2(\max_{i\in S}i+\sum_{i\in S}a_i)-\max_{i\in S} (a_i+r_i)$，不过其实我们并不关心这个值是多少，而是如何走能得到这个值，容易发现最终一定是确定一行作为最后的放那一行，在走的过程中先把这一行跳过放其他行，最后再折返回来放这一行这样一个过程，也可以根据这个过程推出上面的式子。这个过程中，设 $k_i$ 表示横坐标在 $i$ 和 $i+1$ 之间变化的次数，显然 $k$ 是先一段 $1$，后面一段 $2$，然后一段 $0$（长度可以为 $0$）。

知道是怎么走的之后就可以 dp 了。设 $f_{i,j,0/1/2,0/1/2}$ 表示考虑了前 $i$ 行，奶龙走 $j$ 的时间，小七走的时间最短是多少。两个 $0/1/2$ 分别表示 后面不走了（这样之后就没有任何贡献，否则哪怕不选这一行也会有 $1/2$ 的贡献）/ 还没有遍历到最后到达的行 / 已经到达过最后到达的行 三种状态，比较巧妙的地方在于 $0/1/2$ 的其实和从第 $i$ 行走到第 $i+1$ 行的 $1$ 对两人走的时间的贡献是一致的，写起来可能会更优美，但是我没这么写，不过至少不容易写错了。

放个代码。不过应该没有人想看 30 条转移。
::::success[code]

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

const int N = 500 + 5;
int n, m, a[N];
inline void chkmin(int &x, int y) {
	if (x > y) x = y;
}
void solve() {
	cin >> n;
	int mxx = 0;
	memset(a, 0, sizeof(a));
	for(int i = 1; i <= n; i++) {
		int x, y; cin >> x >> y;
		a[x] = max(a[x], y);
		mxx = max(mxx, x);
	}
	int inf = 1e7;
	array<array<int, 3>, 3> init;
	for (auto &a : init) a.fill(inf);
	vector<array<array<int, 3>, 3>> f(260000, init), g(260000, init);
	f[0][1][1] = 0;//1->2->0 1->0
	// mxx=500;
	long long cnt=0; int mx = 1;
	for(int i = 1; i <= mxx; i++) {
		for(int j = 0; j < mx; j++) {
			//f[j][1][1]->[1][1] [1][2] [2][1] [1][0] [0][1]
			chkmin(g[j + 1 + a[i] * 2][1][1], f[j][1][1] + 1);
			chkmin(g[j + 1][1][1], f[j][1][1] + 1 + a[i] * 2);
			chkmin(g[j + 1][1][2], f[j][1][1] + 1 + a[i]);
			chkmin(g[j + 1 + a[i]][2][1], f[j][1][1] + 1);
			chkmin(g[j + 1 + a[i]][0][1], f[j][1][1] + 1);
			chkmin(g[j + 1][1][0], f[j][1][1] + a[i] + 1);
			//f[j][0][0] X
			//f[j][2][2]->[2][2] [2][0] [0][2]
			chkmin(g[j + 2 + a[i] * 2][2][2], f[j][2][2] + 2);
			chkmin(g[j + 2][2][2], f[j][2][2] + 2 + a[i] * 2);
			chkmin(g[j + 2][2][0], f[j][2][2] + 2 + a[i] * 2);
			chkmin(g[j + 2 + a[i] * 2][0][2], f[j][2][2] + 2);
			//f[j][0][1]-> [0][1] [0][0] [0][2]
			chkmin(g[j][0][1], f[j][0][1] + 1 + 2 * a[i]);
			chkmin(g[j][0][0], f[j][0][1] + 1 + a[i]);
			chkmin(g[j][0][2], f[j][0][1] + 1 + a[i]);
			//f[j][1][0]-> [1][0] [2][0] [0][0]
			chkmin(g[j + 1 + 2 * a[i]][1][0], f[j][1][0]);
			chkmin(g[j + 1 + a[i]][2][0], f[j][1][0]);
			chkmin(g[j + 1 + a[i]][0][0], f[j][1][0]);
			//f[j][2][0]-> [2][0] [0][0]
			chkmin(g[j + 2 + 2 * a[i]][2][0], f[j][2][0]);
			chkmin(g[j + 2 + 2 * a[i]][0][0], f[j][2][0]);
			//f[j][0][2]-> [0][2] [0][0]
			chkmin(g[j][0][2], f[j][0][2] + 2 + a[i] * 2);
			chkmin(g[j][0][0], f[j][0][2] + 2 + a[i] * 2);
			//f[j][1][2]-> [1][2] [0][2] [2][2] [1][0]
			chkmin(g[j + 1 + a[i] * 2][1][2], f[j][1][2] + 2);
			chkmin(g[j + 1][1][2], f[j][1][2] + 2 + a[i] * 2);
			chkmin(g[j + 1 + a[i]][0][2], f[j][1][2] + 2);
			chkmin(g[j + 1 + a[i]][2][2], f[j][1][2] + 2);
			chkmin(g[j + 1][1][0], f[j][1][2] + 2 + a[i] * 2);
			//f[j][2][1]-> [2][1] [2][0] [0][1] [2][2]
			chkmin(g[j + 2 + a[i] * 2][2][1], f[j][2][1] + 1);
			chkmin(g[j + 2][2][1], f[j][2][1] + a[i] * 2 + 1);
			chkmin(g[j + 2][2][0], f[j][2][1] + 1 + a[i]);
			chkmin(g[j + 2 + 2 * a[i]][0][1], f[j][2][1] + 1);
			chkmin(g[j + 2][2][2], f[j][2][1] + 1 + a[i]);
			cnt+=30;
		}
		swap(f, g);
		mx += 2 + 2 * a[i];
		mx = min(mx, 250505);
		for(int j = 0; j < mx; j++) g[j] = init;
	}
	int ans = 2e9;
	for(int i = 0; i < 260000; i++) ans = min(ans, max(i, f[i][0][0]));
	cout << ans << '\n';
	cerr<<cnt<<'\n';

}
void main() {

	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	int T; cin >> T;
	while(T--) solve();

}

#undef int

}


int main()
{
	z::main();
	return 0;
}
```
::::

Fun Fact：代码中有一个 `cerr<<cnt<<'\n'`，输出了转移的次数，最开始我的代码没有在 $j$ 那一维限制最大值，直接开到了 $252000$ 最坏要做接近 $4\times 10^9$ 次转移，但是我本地只跑了 1.5s 也不是很懂为什么，但是洛谷过不去，加上限制 $j$ 最大值的优化之后洛谷只跑了 1.2s。所以要是被卡常了也可以加上这个。
