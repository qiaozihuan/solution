[Problem Link](https://www.luogu.com.cn/problem/P8499)

**题目大意**

> 给定两棵有根树 $G,H$，记 $n=|G|,k=|H|-|G|$，求是否能在 $H$ 上删除 $k$ 个节点使得 $G,H$ 同构。
>
> 数据范围：$n\le 5\times 10^5,k\le 5$。

**思路分析**

直接 dp 状态难以接受，考虑自上而下地搜索设 $f_{i,j}$ 表示能否使得 $G$ 中 $i$ 子树和 $H$ 中 $j$ 子树同构。

用树哈希判断子树同构，当 $H$ 是叶子时返回，否则相当于对 $i,j$ 的所有儿子对应子树求完美匹配。

我们发现如果有两个子树 $x,y$ 已经同构，那么直接匹配这两个子树肯定可以，否则我们可以用 $y$ 匹配的子树匹配上 $x$ 匹配的子树从而调整出一组 $x,y$ 匹配的解。

那么 $i$ 剩下未匹配的子树 $\le k$ 棵，$\mathcal O(k!)$ 爆搜每种匹配并记搜优化即可。

可以证明被访问到的 $f_{i,j}$ 总量是 $\mathcal O(n2^k)$ 的。

时间复杂度 $\mathcal O(n2^kk!)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
using namespace std;
const int MAXN=1e5+5;
struct Tree {
	int n,rt,fa[MAXN],siz[MAXN];
	vector <int> E[MAXN];
	ull f[MAXN];
	ull P(ull x) {
		x^=x<<13,x^=x>>7,x^=x<<17;
		return x*x*29+x*13+37;
	}
	void dfs(int u) {
		f[u]=siz[u]=1;
		for(int v:E[u]) dfs(v),siz[u]+=siz[v],f[u]+=P(f[v]);
		sort(E[u].begin(),E[u].end(),[&](int x,int y){ return f[x]<f[y]; });
	}
	void init() {
		cin>>n;
		for(int i=1;i<=n;++i) E[i].clear(),siz[i]=f[i]=0;
		for(int i=1;i<=n;++i) {
			cin>>fa[i];
			if(~fa[i]) E[fa[i]].push_back(i);
			else rt=i;
		}
		dfs(rt);
	}
}	G,H;
int k;
map <array<int,2>,bool> DP;
bool dp(int x,int y) {
	if(H.siz[y]==1) return true;
	if(DP.count({x,y})) return DP[{x,y}];
	if(G.siz[x]<H.siz[y]) return false;
	vector <int> &g=G.E[x],&h=H.E[y],s,t;
	auto ig=g.begin(),ih=h.begin();
	while(ig!=g.end()&&ih!=h.end()) {
		if(G.f[*ig]==H.f[*ih]) ++ig,++ih;
		else if(G.f[*ig]<H.f[*ih]) s.push_back(*ig++);
		else t.push_back(*ih++);
	}
	s.insert(s.begin(),ig,g.end()),t.insert(t.begin(),ih,h.end());
	if(s.size()<t.size()||s.size()>k) return false;
	int z=s.size();
	vector <int> p(z);
	iota(p.begin(),p.end(),0),t.resize(z,0);
	do {
	    bool ok=true;
		for(int i=0;i<z;++i) {
			ok&=dp(s[i],t[p[i]]);
			if(!ok) break;
		}
		if(ok) return DP[{x,y}]=true;
	} while(next_permutation(p.begin(),p.end()));
	return DP[{x,y}]=false;
}
void solve() { DP.clear(),G.init(),H.init(),cout<<(dp(G.rt,H.rt)?"Yes\n":"No\n"); }
signed main() {
	ios::sync_with_stdio(false);
	int T,C; cin>>C>>T>>k;
	while(T--) solve();
	return 0;
}
```
