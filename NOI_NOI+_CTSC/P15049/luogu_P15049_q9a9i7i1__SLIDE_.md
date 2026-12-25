有回溯操作，启示我们建操作树。一个结点表示一个时刻的状态。第 $i$ 次操作如果是前两种类型，就 $i-1\rarr i$，否则 $x_i\rarr i$。这样，从 $0$ 开始 dfs，每到达一个操作二就在并查集上连边，离开时撤销，就可以仅用可撤销并查集得到每个时刻的图。

查询第 $k$ 小，考虑值域分块，每个集合记录各个值域块总次数，设块长为 $B$，单次 $\mathcal O(\frac{n}{B})$ 合并，$\mathcal O(B+\frac{n}{B})$ 查询。

启发式合并总复杂度 $\mathcal O(\frac{n^2}{B}\log n)$，查询总复杂度 $\mathcal O(qB+\frac{nq}{B})$。假设 $n,q$ 为同一数量级，总复杂度 $\mathcal O(\frac{n+q}{B}n\log n+qB)=\mathcal O(\frac{n^2}{B}\log n+nB)$。$B$ 取 $\sqrt{n\log n}$ 时有最优复杂度 $\mathcal O(n\sqrt{n\log n})$。但考虑常数因素，$B$ 要开得稍大。

:::success[AC 代码]{open}
```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define mid ((l+r)>>1)
#define bmid ((l+r+1)>>1)
#define pb push_back
#define eb emplace_back
using namespace std;
using ll= long long;
#ifndef ONLINE_JUDGE
template <typename tp>
void _debug(const tp& t) {cerr<<t<<'\n';}
template <typename tp,typename... args>
void _debug(const tp& t, const args&... rest) {cerr<<t<<' ';_debug(rest...);}
#define debug(...) _debug(#__VA_ARGS__ " =", __VA_ARGS__)
#define gc() getchar()
#else
#define debug(...) 0
#define gc() getchar_unlocked()
#endif
inline int read() {
	register int ret=0;
	register char c=gc();
	while(c<'0') c=gc();
	while(c>='0') {
		ret=(ret<<1)+(ret<<3)+(c^48);
		c=gc();
	}
	return ret;
}
const int N=500001,H=N<<2,B=1000,inf=1000000000,mod=1000000007;
#define kk(x) ((x-1)/B+1)
int lf[N],ri[N],info[N][N/B+2];
void ad(int u,int v) {
	for(int i=1;i<N/B+2;i++)
		info[u][i]+=info[v][i];
}
void su(int u,int v) {
	for(int i=1;i<N/B+2;i++)
		info[u][i]-=info[v][i];
}
int top,fa[N],siz[N],stk[N];
int find(int u) {
	return fa[u]==u?u:find(fa[u]);
}
void mg(int u,int v) {
	u=find(u),v=find(v);
	if(u==v) return stk[++top]=0,void();
	if(siz[u]<siz[v]) u^=v^=u^=v;
	stk[++top]=v,fa[v]=u,siz[u]+=siz[v],ad(u,v);
}
void back() {
	const int v=stk[top--],u=fa[v];
	if(v) fa[v]=v,siz[u]-=siz[v],su(u,v);
}
vector<int> g[N];
int n,q,op[N],a[N],b[N],ans[N];
int Kth(int u,int k) {
	if(siz[u]<k) return -1;
	int t=-1,su=0;
	for(int i=1;i<=kk(n);i++) {
		if(su+info[u][i]>=k) {t=i;break;}
		su+=info[u][i];
	}
	const int l=lf[t],r=min(ri[t],n);
	k-=su;
	for(int i=l;i<=r;i++)
		if(find(i)==u)
			if(!--k) return i;
}
void dfs(int u) {
	if(op[u]==2) mg(a[u],b[u]);
	if(op[u]==1) ans[u]=Kth(find(a[u]),b[u]);
	for(int& v: g[u])
		dfs(v);
	if(op[u]==2) back();
}
int main() {
//	freopen("p15049_19.in","r",stdin);
	cin.tie(nullptr)->sync_with_stdio(false);
	n=read();q=read();read();
	for(int i=1;i<N;i++) {
		if(!lf[kk(i)]) lf[kk(i)]=i;
		ri[kk(i)]=i;
	}
	for(int i=1;i<=q;i++) {
		op[i]=read();
		a[i]=read();
		if(op[i]==3) g[a[i]].pb(i);
		else {
			b[i]=read();
			g[i-1].pb(i);
		}
	}
	for(int i=1;i<=n;i++) fa[i]=i,siz[i]=1,info[i][kk(i)]++;
	dfs(0);
	for(int i=1;i<=q;i++)
		if(op[i]==1)
			cout<<ans[i]<<'\n';
	return 0;
}
```
:::
