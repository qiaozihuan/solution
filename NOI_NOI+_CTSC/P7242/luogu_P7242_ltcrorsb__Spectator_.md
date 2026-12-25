[可能更好的食用体验](/article/ltcrorsb) $|$ 
[题目传送门](/problem/P7242) $|$ 
[我的其他题解](/user/523641#article.2)

------------

### ${\color{#00CD00}\text{思路}}$

如果你做过 [P4551 最长异或路径](/problem/P4551)，那你一定知道一个经典的套路：设一个点 $u$ 到根节点的边权异或和为 $s_u$，则树上两点 $(u,v)$ 之间路径中边权异或和就是 $s_u\oplus s_v$。那么原题的询问就转化为了：求 $\max\limits_{u\in\operatorname{subtree}(b)} s_a\oplus s_u$。

和 P4551 类似，我们可以对每个点都开一个 $\tt 01\,Trie$，把这个点子树内所有点的 $s$ 都放到 $\tt 01\, Trie$ 上。这样我们在查询时只需要尽可能地走相反的边就能取到最大的异或值了。

离线，先将完整的树建出来，求出每个点对应的 $\tt 01\,Trie$，同时对 $\tt Trie$ 上的每个点 $u$ 记录一个时间 $t$，表示这个结点最早在 $t$ 时刻被创建。对于询问操作同样记录询问的时间，然后在查询时避开 $\tt Trie$ 中那些 $t$ 大于询问时间的点即可。

最后说下如何求出每个点对应的 $\tt 01\,Trie$，其实很简单，先求出所有子结点对应的 $\tt Trie$ 再合并即可。合并时从根结点递归到叶子，对所有结点的 $t$ 取较小值。实测不需要启发式合并也能通过。（而且跑得还比启发式合并快？）

实现细节详见代码。

------------

### ${\color{#00CD00}\text{代码}}$

字典树是非递归写法的，似乎更符合大多数人写字典树的习惯？

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2e5 + 5;

namespace Trie{ // 01-Trie
	int idx, rt[N], f[N<<5][2], ti[N<<5]; // rt 存的是树上每个结点对应的 01-Trie 的根结点 
	int New(int t){return ti[++idx] = t, idx;} // 新建一个结点，创建时间为 t 
	void insert(int rt, int val, int t){ // 向以 rt 为根的 01-Trie 中插入 val 
		ti[rt] = min(ti[rt], t);
		for(int i=30; i>=0; i--){
			int x = val >> i & 1;
			if(!f[rt][x]) f[rt][x] = New(t);
			rt = f[rt][x], ti[rt] = min(ti[rt], t);
		}
	}
	int query(int rt, int val, int t){ // 在以 rt 为根的 01-Trie 中查询 val 的最大异或值 
		int res = 0;
		for(int i=30; i>=0; i--){
			int x = !(val >> i & 1);
			if(!f[rt][x] || ti[f[rt][x]] > t) rt = f[rt][x ^ 1];
			else res |= 1 << i, rt = f[rt][x];
		}
		return res;
	}
	void merge(int rt1, int rt2){ // 合并以 rt1, rt2 为根的两颗 01-Trie 
		if(!rt1 || !rt2) return;
		ti[rt1] = min(ti[rt1], ti[rt2]);
		if(!f[rt1][0]) f[rt1][0] = f[rt2][0];
		else merge(f[rt1][0], f[rt2][0]);
		if(!f[rt1][1]) f[rt1][1] = f[rt2][1];
		else merge(f[rt1][1], f[rt2][1]);
	}
} using namespace Trie;

int Q, n, m, s[N], ans[N];
struct qry{int x, t, id;};
vector<qry> q[N]; // 存储所有询问 
vector<int> G[N]; // 存储一棵树 
void solve(int u){ // 核心就两行（ 
	for(int v: G[u]) solve(v), merge(rt[u], rt[v]);
	for(qry i: q[u]) ans[i.id] = query(rt[u], s[i.x], i.t);
}

signed main(){
	ios::sync_with_stdio(false), cin.tie(nullptr);
	cin >> Q; insert(rt[1] = New(0), 0, 0), n = 1;
	for(int i=1; i<=Q; i++){
		string op; int x, y; cin >> op >> x >> y;
		if(op == "Query") q[y].push_back({x, i, ++m});
		if(op == "Add"){
			G[x].push_back(++n), s[n] = s[x] ^ y;
			insert(rt[n] = New(i), s[n], i);
		}
	}
	solve(1);
	for(int i=1; i<=m; i++) cout << ans[i] << "\n"; 
	return 0;
}
```
