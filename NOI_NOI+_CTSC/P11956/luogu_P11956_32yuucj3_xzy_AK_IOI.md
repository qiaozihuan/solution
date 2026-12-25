给一种无脑树剖双 $\log $ 解法。

#### 思路分析


将操作离线，考虑答案的式子，我们发现每一个点 $u$ 一定是连到两个直径端点之一长度最大，这样连出来的是一个树多了一条直径，我们减一次直径即可。

根据经典结论，两个连通块合并时新的直径一定是原四个点里面选两个组合，则易求出每个时刻的直径，考虑答案，不难发现可以断掉直径中间那条边然后算，其中必然有一边是一颗子树，设为 $T_u$，另一边就是 $S\setminus T_u$，那么 $T_u$ 的贡献是好求的，直接维护树状数组即可，是单 $\log $ 的，另一边考虑将 lca 的深度求出来，有经典做法，我们将每一个点 $u$ 到 $1$ 的所有边全部加上 $1$，则 $\sum_i dep_{{\rm LCA}(u,i)}$ 就是 $u$ 节点到 $1$ 所有边权之和，这样树剖维护即可，总时间复杂度为 $\mathcal{O}(n\log^2 n)$。


#### 完整代码


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=(k);i<=(n);i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=4e5+10;
const int M=21;
const int inf=1e18;
const int mod=1e9+7;
struct bit{
	int tr[N];
	void upd(int x,int d){x++;
		while (x<=N-7) tr[x]+=d,x+=lowb(x);
	}
	int qry(int x){x++;
		int ans=0;
		while (x) ans+=tr[x],x-=lowb(x);
		return ans;
	}
}S,D;
struct node{
	int l,r,sum,tag;
}tr[N<<2];
int n,q,a,b,_n,l,r;
vector<int>T[N];
int top[N],fa[N],son[N],sz[N],dep[N];
int tot,ld[N],rd[N],td[N];
int fp[N][M];
void atg(int p,int d){
	tr[p].sum+=d*(tr[p].r-tr[p].l+1);
	tr[p].tag+=d;
}
void pushup(int p){
	tr[p].sum=tr[ls(p)].sum+tr[rs(p)].sum;
}
void pushdown(int p){
	atg(ls(p),tr[p].tag),atg(rs(p),tr[p].tag);
	tr[p].tag=0;
}
void bld(int p,int l,int r){
	tr[p].l=l,tr[p].r=r;
	if (l==r) return;
	int mid=(l+r)>>1;
	bld(ls(p),l,mid),bld(rs(p),mid+1,r);
}
void upd(int p,int l,int r,int d){
	if (l<=tr[p].l && tr[p].r<=r){
		atg(p,d);
		return;
	}
	pushdown(p);
	int mid=(tr[p].l+tr[p].r)>>1;
	if (l<=mid) upd(ls(p),l,r,d);
	if (mid+1<=r) upd(rs(p),l,r,d);
	pushup(p);
}
int qry(int p,int l,int r){
	if (l<=tr[p].l && tr[p].r<=r) return tr[p].sum;
	int mid=(tr[p].l+tr[p].r)>>1,ans=0;
	pushdown(p);
	if (l<=mid) ans+=qry(ls(p),l,r);
	if (mid+1<=r) ans+=qry(rs(p),l,r);
	return ans;
}
void dfs1(int u,int p){
//	cout<<u<<" -> "<<p<<'\n';
	dep[u]=dep[p]+1;
	sz[u]=1;
	fa[u]=fp[u][0]=p;
	F(i,1,20) fp[u][i]=fp[fp[u][i-1]][i-1];
	F(i,0,(int)T[u].size()-1){
		if (T[u][i]==p) continue;
		dfs1(T[u][i],u);
		if (sz[T[u][i]]>sz[son[u]]) son[u]=T[u][i];
		sz[u]+=sz[T[u][i]];
	}
}
void dfs2(int u,int h){
	top[u]=h;
	tot++,ld[u]=rd[u]=tot;
	td[tot]=u;
	if (son[u]) dfs2(son[u],h),rd[u]=max(rd[u],rd[son[u]]);
	F(i,0,(int)T[u].size()-1){
		if (T[u][i]!=fa[u] && T[u][i]!=son[u]) dfs2(T[u][i],T[u][i]),rd[u]=max(rd[u],rd[T[u][i]]);
	}
}
inline int lca(int x,int y){
	while (top[x]!=top[y]){
		if (dep[top[x]]<dep[top[y]]) swap(x,y);
		x=fa[top[x]];
	}
	return (dep[x]<dep[y]?x:y);
}
inline int dis(int x,int y){return dep[x]+dep[y]-2*dep[lca(x,y)];}
inline int gk(int x,int k){
//	cout<<x<<" "<<k<<" WDAS AS \n";
	R(i,20,0) if ((k>>i)&1) x=fp[x][i];
//	cout<<x<<" ASRSA \n";
	return x;
}
inline void up(int x,int d){
	while (top[x]!=1){
		upd(1,ld[top[x]],ld[x],d);
//		cout<<ld[top[x]]<<' '<<ld[x]<<'\n';
		x=fa[top[x]];
	}
	upd(1,1,ld[x],d);
//	cout<<"\n\n";
}
inline int qy(int x){
	if (!x) return 0;
	int ans=0;
	while (top[x]!=1){
		ans+=qry(1,ld[top[x]],ld[x]);
		x=fa[top[x]];
	}
	ans+=qry(1,1,ld[x]);
	return ans;
}
signed main(){	
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>q;
	_n=n;
	F(i,1,n-1) cin>>a>>b,T[a].pu(b),T[b].pu(a);
	F(i,1,q) cin>>a,T[a].pu(i+n),T[i+n].pu(a);
	n+=q;
	dfs1(1,0);
	dfs2(1,1);
	l=1,r=1;S.upd(1,1),D.upd(1,1);
	if (_n==1) cout<<1<<'\n';
	bld(1,1,n);
	up(1,1);
	int sdep=dep[1];
	F(i,2,n){
		S.upd(ld[i],1);
		D.upd(ld[i],dep[i]);
		sdep+=dep[i];
		if (dis(l,i)>dis(l,r)) r=i;
		else if (dis(r,i)>dis(l,r)) l=i;
		int ans=0;
		if (dep[l]<dep[r]) swap(l,r);
		int u=gk(l,dis(l,r)/2);
		int L=lca(l,r);
		ans+=(S.qry(rd[u])-S.qry(ld[u]-1))*(dep[r]-2*dep[L]);
		ans+=D.qry(rd[u])-D.qry(ld[u]-1);
		up(i,1);
		ans-=2*qy(fa[u]);
		ans+=(S.qry(rd[u])-S.qry(ld[u]-1))*dep[fa[u]]*2;
		ans+=(i-S.qry(rd[u])+S.qry(ld[u]-1))*dep[l];
		ans+=sdep-D.qry(rd[u])+D.qry(ld[u]-1);
		if (i>=_n) cout<<ans-dis(l,r)<<'\n';
	}
	return 0;
}

```
