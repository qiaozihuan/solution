对于树上路径边权异或和，可以转化为 $dis_x \oplus dis_v$，其中 $dis_i$ 表示 $i$ 到根的路径上的边权异或和。  
于是，`Query` 操作就变成了 $b$ 的子树中的点的 $dis$ 异或上 $dis_a$ 的最大值。  
加上 `Add` 操作后，因为在序列上用树状数组套01-trie还是很好维护的，所以考虑把树拍到序列上。  
那要怎么做呢？可以离线建树搞一个 $dfn$ 序，初始时树套树只有一个 $dis_1$，也就是 $0$，`Add` 操作就是在 $x$ 插入一个 $dis_x$，`Query` 就是区间内异或最大值。  
时间复杂度 $O(n \log_2 n \log_2 V)$。  
code:  
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned ll
#define ui unsigned int
#define i128 __int128
#define lid (id << 1)
#define rid (id << 1 | 1)
const int N = 2e5+5;
namespace tianyu{
	int n, q;
	struct Quee{
		string op;
		int x, y;
	}Q[N];
	int root[N];
	int trie[N * 200][2], siz[N * 200], tot;
	int now;
	vector<int> G[N];
	int dis[N];
	int dfn[N], end[N], tt;
	void dfs(int u){
		dfn[u] = ++tt;
		for (int v : G[u]){
			dfs(v);
		}
		end[u] = tt;
	}
	void insert(int p, int x){
		if (!root[p]) root[p] = ++tot;
		int u = root[p];
		for (int i = 30;i >= 0;i--){
			int a = (x >> i) & 1;
			if (!trie[u][a]) trie[u][a] = ++tot;
			u = trie[u][a];
			++siz[u];
		}
	}
	int ql[N], qr[N];
	int query(int x){
		int res = 0;
		for (int i = 30;i >= 0;i--){
			int a = (x >> i) & 1;
			int s = 0;
			for (int i = 1;i <= qr[0];i++) s += siz[trie[qr[i]][!a]];
			for (int i = 1;i <= ql[0];i++) s -= siz[trie[ql[i]][!a]];
			if (s){
				res |= (1 << i);
				a = !a;
			}
			for (int i = 1;i <= qr[0];i++) qr[i] = trie[qr[i]][a];
			for (int i = 1;i <= ql[0];i++) ql[i] = trie[ql[i]][a];
		}
		return res;
	}
	void update(int p){
		for (int i = dfn[p];i <= n;i += i & -i){
			insert(i, dis[p]);
		}
	}
	int query(int l, int r, int x){
		ql[0] = qr[0] = 0;
		--l;
		for (int i = r;i;i -= i & -i){
			qr[++qr[0]] = root[i];
		}
		for (int i = l;i;i -= i & -i){
			ql[++ql[0]] = root[i];	
		}
		return query(x);
	}
	void awa(){
		now = 1;
		n = 1;
		cin >> q;
		for (int i = 1;i <= q;i++){
			cin >> Q[i].op >> Q[i].x >> Q[i].y;
			if (Q[i].op == "Add"){
				++n;
				G[Q[i].x].emplace_back(n);
				dis[n] = dis[Q[i].x] ^ Q[i].y;
			}
		}
		dfs(1);
		update(1);
		for (int i = 1;i <= q;i++){
			if (Q[i].op == "Add"){
				update(++now);
			}
			else{
				int x = Q[i].x, y = Q[i].y;
				cout << query(dfn[y], end[y], dis[x]) << '\n';
				
			}
		}
	}
}
signed main(){
	int T = 1;
	while (T--) tianyu::awa();
	return 0;
}
```
