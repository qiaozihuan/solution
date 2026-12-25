因为是异或操作，所以整体异或上一个数答案不变。

先想一个朴素做法，记录到达位置 $i$，当前有 $j$ 个 $1$ 是否可行，和这个状态如果可行从哪里来。

答案就是 $f_{n,a_n}$ 是否可行。

可以列出转移 $f_{i,j}\to f_{i+1,ij}[\left| j-a_i \right| \le ij \le \min(j+a_i,2\times k-a_i-j)]$。注意 $ij$ 之间有一个 $2$ 的空隙。

然后你去优化，发现我只是需要知道每个点可行不可行，所以每个点如果知道可行就不用去管了。

于是你考虑使用并查集维护 $i$ 的下一个不可行的位置，路径压缩后这个 dp 的时间就是 $nk\alpha(k)$ 的。

方案构造就是倒着走，从 $f_{n,a_n}$ 移动到 $f_{1,0}$，记录沿途的节点，相邻两个节点的变换是将 $(v_{i-1}+a_i-v_{i})\div 2$ 个 $1$ 变为 $0$，把起始点钦定为全 $0$，然后按照意思模拟即可。

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
namespace xmx {
	const int N = 5e6 + 6;
	int n, k;
	int a[N];
	int nn[N];https://www.luogu.com.cn/article/ktzhcj85
	int fa[N];
	inline int find(int rt) {
		return rt == fa[rt] ? rt : fa[rt] = find(fa[rt]);
	}
	inline void solve() {
		cin >> n >> k;
		for (int i = 1; i <= n; i++) cin >> a[i];
		vector<int> lx;
		vector<unsigned char> f((size_t)(n + 1) * (k + 1));
		vector<int> g((size_t)(n + 1) * (k + 1));
		auto id = [&](int i, int j) {
			return (size_t)i * (k + 1) + j;
		};
		f[id(1, 0)] = 1;
		for (int i = 2; i <= n; i++) {
			for (int j = 0; j <= k + 2; j++)fa[j] = j;
			for (int j = 0; j <= k; j++) {
				if (f[id(i - 1, j)] == 0) continue;
				for (int ij = find(abs(j - a[i - 1])); ij <= min(j + a[i - 1], 2 * k - a[i - 1] - j); ij = find(ij)) {
					f[id(i, ij)] = 1;
					g[id(i, ij)] = j;
					fa[ij] = find(ij + 2);
				}
			}
		}
		if (f[id(n, a[n])] == 1) {
			cout << "YES\n";
			int nw = a[n];
			for (int i = n; i >= 2; i--) {
				lx.push_back(nw);
				nw = g[id(i, nw)];
			}
			lx.push_back(0);
			reverse(lx.begin(), lx.end());
			for (int i = 1; i <= k; i++) {
				nn[i] = 0;
				cout << 0;
			}
			cout << "\n";
			for (int i = 1; i < (int)lx.size(); i++) {
				int use = -(lx[i] - lx[i - 1] - a[i]) / 2;
				int ruse = a[i] - use;
				for (int j = 1; j <= k; j++) {
					if (nn[j] == 0 && ruse) {
						ruse--;
						nn[j] = 1;
					} else if (nn[j] == 1 && use) {
						use--;
						nn[j] = 0;
					}
				}
				for (int j = 1; j <= k; j++) cout << nn[j];
				cout << "\n";
			}
		} else cout << "NO\n";
	}
	signed main() {
		int T;
		cin >> T;
		while (T--) solve();
		return 0;
	}
}

signed main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	xmx::main();
	return 0;
}
```

:::
