## solution

经典 trick 题，场上没看出来是图论。

显然一个区间最多用一次。

令 $C_i=A_i \oplus B_i$，根据异或性质，问题变成让 $C$ 变成 $0$ 的最少区间取反次数。

对 $C$ 异或差分得 $D_i=C_i\oplus C_{i-1}$，对区间 $[l,r]$ 取反转化成 $D_l,D_{r+1}$ 取反。

对于这类二元组问题考虑连边 $(l+1,r)$。

问题变成能否在图上选一些边，边两端点权取反，使全图点权为 $0$，点权为 $0/1$。

连通块点权和为偶才可消没。

禁用区间即删边，若删了割边，原连通块分裂则点权和奇偶会变，否则无影响。

边双缩点时处理子树点权异或和即可。

## code

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int T, dfn[N], low[N], dfnt, s[N], n, m, d[N], ans[N];
vector<pair<int, int>> e[N];
void tarjan(int u,int fa){
	dfn[u]=low[u]=++dfnt; s[u]=d[u]; 
    for (auto [v, id]:e[u]) 
        if (!dfn[v]) {
            tarjan(v, id); s[u]^=s[v];
			low[u]=min(low[u], low[v]);
            if (low[v]>dfn[u]&&s[v]) ans[id]=0;
        } else if (id!=fa) 
			low[u]=min(low[u], dfn[v]);
}
void sol () {
	cin >> n >> m;
	for (int i=1; i<=n+1; ++i) 
        e[i].clear(), d[i]=s[i]=dfn[i]=low[i]=0;
	for (int i=1; i<=m; i++) ans[i]=1;
	dfnt=0;
    string A, B;
    cin >> A >> B;
    A=" "+A; B=" "+B;
	for (int i=1; i<=n; i++)
        d[i]=(A[i]-'0')^(B[i]-'0')^(A[i-1]-'0')^(B[i-1]-'0');
	for (int i=1; i<=n; i++) d[n+1]^=d[i];
	for(int i=1, l, r; i<=m; i++)
		cin >> l >> r,
		e[l].push_back({r+1,i}),
		e[r+1].push_back({l,i});
    int ok=1;
	for (int i=1; i<=n+1; ++i)
		if (!dfn[i]) {
			tarjan(i,0);
			if (s[i]) ok=0;
		}
	for (int i=1; i<=m; ++i) cout << ans[i]*ok;
	cout << "\n";
}
int main () {
	for (cin >> T; T--; sol());
	return 0;
}
```
