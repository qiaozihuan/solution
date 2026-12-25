[Problem Link](https://www.luogu.com.cn/problem/P11295)

**题目大意**

> 给定 $n$ 个点的树，第 $i$ 个点上有 $a_i$ 个颜色为 $c_i$ 的球。有 $m$ 个人依次从 $1$ 走到某个点，每个人会在路径上每个 $a_i>0$ 的点取一个球，求每个人最终取走了多少种颜色的球。
>
> 数据范围：$n\le 2\times 10^5,m\le 2\times 10^6$。

**思路分析**

首先对于每种颜色，仅保留深度最小的一个点产生贡献。

那么一个点有贡献，当且仅当他的所有同色祖先都被清空了。

因此我们维护出每个点在什么时候被清空，那么每个点对答案有贡献的时刻是一个区间，且容易算出。

然后离线下来就变成子树加单点查询。

现在只需要求出每个点的清空时刻，相当于查询子树第 $a_u$ 小的操作，直接二分得到答案。

时间复杂度 $\mathcal O(n\log m+m\log n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=2e5+5,MAXM=2e6+5;
vector <int> G[MAXN],opr[MAXM];
int n,m,a[MAXN],cl[MAXN],id[MAXM],hd[MAXN],pre[MAXM];
int dcnt,dfn[MAXN],rdn[MAXN],rk[MAXN],bc[MAXN],up[MAXN],ql[MAXN],qr[MAXN];
void dfs(int u,int fz) {
	dfn[u]=++dcnt,up[u]=bc[cl[u]],bc[cl[u]]=u,rk[dcnt]=u;
	for(int v:G[u]) if(v^fz) dfs(v,u);
	rdn[u]=dcnt,bc[cl[u]]=up[u];
}
int rt[MAXN];
struct ZkwSegt {;
	int ct[MAXM*22],ls[MAXM*22],rs[MAXM*22],a[MAXM*22],tot;
	void ins(int u,int l,int r,int q,int &p) {
		ct[p=++tot]=ct[q]+1;
		if(l==r) return ;
		int mid=(l+r)>>1;
		if(u<=mid) rs[p]=rs[q],ins(u,l,mid,ls[q],ls[p]);
		else ls[p]=ls[q],ins(u,mid+1,r,rs[q],rs[p]);
	}
	int qry(int k,int l,int r,int q,int p) {
		if(l==r) return l;
		int mid=(l+r)>>1,sz=ct[ls[p]]-ct[ls[q]];
		if(sz>=k) return qry(k,l,mid,ls[q],ls[p]);
		return qry(k-sz,mid+1,r,rs[q],rs[p]);
	}
}	TR;
struct FenwickTree {
	int tr[MAXN],s;
	void add(int x,int v) { for(;x<=n;x+=x&-x) tr[x]+=v; }
	int qry(int x)  { for(s=0;x;x&=x-1) s+=tr[x]; return s; }
}	FT;
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;++i) cin>>a[i];
	for(int i=1;i<=n;++i) cin>>cl[i];
	for(int i=1;i<=m;++i) cin>>id[i],pre[i]=hd[id[i]],hd[id[i]]=i;
	for(int i=1,u,v;i<n;++i) cin>>u>>v,G[u].push_back(v),G[v].push_back(u);
	dfs(1,0);
	for(int i=1;i<=n;++i) {
		rt[i]=rt[i-1];
		for(int x=hd[rk[i]];x;x=pre[x]) TR.ins(x,1,m,rt[i],rt[i]);
	}
	for(int i=1;i<=n;++i) {
		int u=rk[i];
		if(!a[u]) qr[u]=0;
		else if(TR.ct[rt[rdn[u]]]-TR.ct[rt[dfn[u]-1]]<a[u]) qr[u]=m;
		else qr[u]=TR.qry(a[u],1,m,rt[dfn[u]-1],rt[rdn[u]]);
		ql[u]=max(ql[up[u]],qr[up[u]]+1);
		if(ql[u]<=qr[u]) opr[ql[u]].push_back(u),opr[qr[u]+1].push_back(-u);
	}
	for(int i=1;i<=m;++i) {
		for(int x:opr[i]) {
			if(x>0) FT.add(dfn[x],1),FT.add(rdn[x]+1,-1);
			else FT.add(dfn[-x],-1),FT.add(rdn[-x]+1,1);
		}
		cout<<FT.qry(dfn[id[i]])<<" \n"[i==m];
	}
	return 0;
}
```
