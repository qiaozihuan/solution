[Problem Link](https://www.luogu.com.cn/problem/P6782)

**题目大意**

> 给定 $n$ 个点的树，$m$ 次询问 $(l,r,x)$ 有多少 $l\le i<j\le r$ 满足 $\mathrm{LCA}(i,j)=x$。
>
> 数据范围：$n,m\le 2\times 10^5$。

**思路分析**

一个最快且最短（可能）的做法。

要算的就是 $x$ 子树有多少 $[l,r]$ 中的点，以及 $x$ 每个儿子的子树有多少 $[l,r]$ 中的点。

朴素想法就是按 dfn 序拆成区间，再差分成前缀，相当于动态加点，查询 $[l,r]$ 中节点个数。

如果暴力对每个儿子查询答案，$\deg_x$ 较大时无法处理，因此可以根号分治。

对于 $\deg_x\le B$ 的询问，Sqrt-Tree 做到 $\mathcal O(1)$ 查询即可。

然后对于 $\deg_x>B$ 的询问，按 $x$ 分别处理。

把 $x$ 子树的所有点按编号排序，染色为属于哪个儿子的子树，询问就是区间有多少同色点对。

可以用莫队维护，复杂度 $n\sqrt m$，但 $\sum n$ 依然无法接受。

可以想到对这样的 $x$ 的 $siz$ 前 $B$ 大子树用刚才的 Sqrt-Tree 处理，这样 $\sum n$ 就可以接受了。

由于数据没有特意构造，取较小的 $B$ 相当快，最优解中 $B=3$。

注意离线的时候要做到线性空间，可以参考代码。

时间复杂度应该不会超过 $\mathcal O((n+m)\sqrt n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=2e5+5,B=3;
int n,m,rt,ql[MAXN],qr[MAXN],lst[MAXN],pre[MAXN],ed[MAXN];
ll ans[MAXN];
basic_string <int> G[MAXN],Q[MAXN],at[MAXN];
int siz[MAXN],dfn[MAXN],efn[MAXN],dcnt,rk[MAXN];
struct SqrtTree {
	int s1[MAXN],s2[MAXN],s3[MAXN];
	void add(int x,int y) {
		for(int i=((x>>7)<<7);i<=x;++i) s1[i]+=y;
		for(int i=((x>>14)<<7);i<(x>>7);++i) s2[i]+=y;
		for(int i=0;i<(x>>14);++i) s3[i]+=y;
	}
	int qry(int x) { return s1[x]+s2[x>>7]+s3[x>>14]; }
	int qry(int l,int r) { return qry(l)-qry(r+1); }
}	T;
void dfs1(int u,int fz) {
	siz[u]=1;
	for(int v:G[u]) if(v^fz) dfs1(v,u),siz[u]+=siz[v];
	if(fz) G[u].erase(find(G[u].begin(),G[u].end(),fz));
	sort(G[u].begin(),G[u].end(),[&](int x,int y){ return siz[x]>siz[y]; });
}
void dfs2(int u) {
	dfn[u]=++dcnt,rk[dcnt]=u;
	for(int v:G[u]) if(v) dfs2(v);
	efn[u]=dcnt;
}
bitset <MAXN> vis;
int a[MAXN],tp,cl[MAXN],ct[MAXN];
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>rt;
	for(int i=1,u,v;i<n;++i) cin>>u>>v,G[u].push_back(v),G[v].push_back(u);
	for(int i=1,x;i<=m;++i) cin>>ql[i]>>qr[i]>>x,Q[x].push_back(i);
	dfs1(rt,0),dfs2(rt);
	for(int u=1;u<=n;++u) {
		at[dfn[u]-1].push_back(u);
		at[dfn[u]].push_back(u);
		if((int)G[u].size()<=B) {
			for(int v:G[u]) at[efn[v]].push_back(u);
		} else {
			for(int i=0;i<B;++i) at[efn[G[u][i]]].push_back(u);
			at[efn[u]].push_back(u);
		}
	}
	for(int i=1;i<=n;++i) {
		T.add(rk[i],1);
		for(int u:at[i]) for(int x:Q[u]) {
			int c=T.qry(ql[x],qr[x])-lst[x];
			if(i>=dfn[u]) ans[x]+=1ll*pre[x]*c,pre[x]+=c;
			lst[x]+=c,ed[x]=c;
		}
	}
	for(int u=1;u<=n;++u) if((int)G[u].size()>B+1) {
		for(int x:Q[u]) ans[x]+=1ll*ed[x]*(ed[x]-1)/2;
		for(int i=B;i<(int)G[u].size();++i) {
			for(int v=G[u][i],j=dfn[v];j<=efn[v];++j) cl[rk[j]]=i-B,vis.set(rk[j]);
		}
		for(int i=vis._Find_first();i<=n;i=vis._Find_next(i)) a[++tp]=i;
		vector <int> op;
		for(int x:Q[u]) {
			ql[x]=lower_bound(a+1,a+tp+1,ql[x])-a;
			qr[x]=upper_bound(a+1,a+tp+1,qr[x])-a-1;
			if(ql[x]<=qr[x]) op.push_back(x);
		}
		int D=tp/sqrt(op.size()+1)+1;
		sort(op.begin(),op.end(),[&](int x,int y){
			int dx=(ql[x]-1)/D,dy=(ql[y]-1)/D;
			if(dx^dy) return dx<dy;
			return dx&1?qr[x]>qr[y]:qr[x]<qr[y];
		});
		int L=1,R=0; ll tot=0;
		auto add=[&](int x) { tot+=ct[cl[x]]++; };
		auto del=[&](int x) { tot-=--ct[cl[x]]; };
		for(int x:op) {
			while(L>ql[x]) add(a[--L]);
			while(R<qr[x]) add(a[++R]);
			while(L<ql[x]) del(a[L++]);
			while(R>qr[x]) del(a[R--]);
			ans[x]-=tot;
		}
		tp=0,memset(ct,0,(G[u].size()-B)<<2),vis.reset();
	}
	for(int i=1;i<=m;++i) cout<<ans[i]<<"\n";
	return 0;
}
```
