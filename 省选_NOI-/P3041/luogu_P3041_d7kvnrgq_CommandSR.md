## 题意

[link](https://www.luogu.com.cn/problem/P3041)

## 题解

注意到增加一个串 $A$ 会增加许多后缀含 $A$ 的组合技的贡献，考虑在 AC 自动机上 DP。

首先预处理一个 $val_u$ 表示 $u$ 节点对应的所有是组合技的后缀数量。直接暴力跳 fail 指针，数据范围较小完全可以接受。

然后令 $f_{i,j}$ 表示到了 AC 自动机上的节点 $i$，已经填了前 $j$ 个位置最大数量。

设 $v$ 为 $u$ 在 AC 自动机上的子节点，有状态转移 $f_{v,j} \leftarrow f_{u,j-1}+val_v$。

注意一开始初始化所有状态为 $-inf$。

## Code

```cpp
// Problem: P3041
#include <bits/stdc++.h>
#define ll long long
#define sz(x) (int)x.size()
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
namespace ACAM {
	int ptot = 0;
	struct Node { int ch[3], fail, cnt, val; } tr[1005];
	void Insert(string s) {
		int p = 0;
		F(i, 0, sz(s)-1) {
			int j = s[i] - 'A';
			if (!tr[p].ch[j]) tr[p].ch[j] = ++ptot;
			p = tr[p].ch[j];
		}
		tr[p].cnt++;
	}
	queue<int> q;
	void Build() {
		F(i, 0, 2) if (tr[0].ch[i]) q.push(tr[0].ch[i]);
		while (!q.empty()) {
			int u = q.front(); q.pop();
			F(i, 0, 2) {
				int v = tr[u].ch[i];
				if (v) tr[v].fail = tr[tr[u].fail].ch[i], q.push(v);
				else tr[u].ch[i] = tr[tr[u].fail].ch[i];
			}
		}
	}
	void Getval() {
		F(i, 1, ptot) for (int j = i; j; j = tr[j].fail) tr[i].val += tr[j].cnt;
	}
}
using namespace ACAM;
int n, m, f[1005][1005];
int main() {
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n >> m;
	F(i, 1, n) {
		string s; cin >> s;
		Insert(s);
	}
	Build(), Getval();
	int ans = 0;
	memset(f, -0x3f, sizeof f);
	f[0][0] = 0;
	F(j, 1, m) {    
		F(u, 0, ptot) {
			F(c, 0, 2) {
				int v = tr[u].ch[c];
				f[v][j] = max(f[v][j], f[u][j-1] + tr[v].val);	
			}
		}
	}
	F(j, 1, m) F(u, 1, ptot) ans = max(ans, f[u][j]);
	cout << ans << '\n';
	return 0;
}
```
