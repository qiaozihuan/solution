## 题意

给出一棵树、所有树上边和若干非树边。每条边有权值范围 $[l_i,r_i]$，求给每条边赋 $[1,m]$ 中不重复的权值，且使树边形成最小生成树的方案。

## 思路

可以先考虑 $m=n-1$ 的情况。进行一个堆上的扫描线：枚举 $i$，将当前 $l$ 小于 $i$ 的边加入堆，堆按 $r$ 排序，取出堆顶作为当前答案 $i$ 即可。无解条件是堆为空或堆顶 $r$ 小于当前枚举的 $i$。

在树上时，类似严格次小生成树，形成树边权值之间的偏序关系。对于一个非树边 $(u,v)$ 的限制，我们希望 $(u,v)$ 树上最短路径中的所有树边都在这个非树边之前被考虑。于是考虑对树边和非树边的限制 $[l_i,r_i]$ 进行更改。对一条非树边，让它晚于 $(u,v)$ 路径上的所有树边被考虑，充分条件是它的 $l$ 一定大于 $(u,v)$ 路径上所有树边的 $l_i$ 值，并且路径上所有树边的 $r_i$ 都小于这个非树边的 $r$ 值。

### 必要性证明

收紧后，对于一条非树边，当 $(u,v)$ 路径上所有树边的 $l_i$ 取到最大值时，非树边的 $l$ 至少为 $\max(l_i)+1$ 才行，所以原来有解，缩完后也一定有解。同理，收紧树边的 $r$ 时，至多为能影响到该树边的所有非树边的 $\min(r_i)-1$ 才行，保证原来有解，缩后也有解。

### 充分性证明

当按上述方式缩边后，在互相影响的树边和非树边中，由于非树边的 $l$ 大于树边的 $l$，所以会更晚加入堆；又因为树边的 $r$ 小于非树边的 $r$，一定会先于非树边被考虑。

## 代码

维护一个查询树上 $\max$ 的操作和一个对树上链取 $\min$ 的操作，使用 ST 表和树剖维护，最后放入堆即可。时间复杂度为 $O(n \log^2 n)$，加一点优化后接近 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ls(u) (u<<1)
#define rs(u) ((u<<1)+1)
#define ll(u) (tr[u].l)
#define rr(u) (tr[u].r)
#define mid ((l+r)>>1)
const int N=5e5+10;
int T,n,m,dep[N],f[N][23],siz[N],son[N],tl[N],nx[N];
int id[N],wt[N],top[N],ma[N][23],cnt,ans[N],dfn[N];
struct qw{int u,v,l,r,id;};
vector<qw> a[N],b,c;
struct tre{int l,r,mx,laz;}tr[N<<4];
inline bool cwp(qw x,qw y){return x.r<y.r;}
inline bool cmp(qw x,qw y){if(x.l!=y.l) return x.l<y.l;return x.r<y.r;}
void build(int u,int l,int r){
	tr[u].l=l,tr[u].r=r,tr[u].laz=N<<2;
	if(l==r) return tr[u].mx=wt[l],void();
	build(ls(u),l,mid);build(rs(u),mid+1,r);
	tr[u].mx=max(tr[ls(u)].mx,tr[rs(u)].mx);
}
void update(int u,int l,int r,int k){
	if(tr[u].mx<=k) return;
	if(l<=ll(u)&&rr(u)<=r){tr[u].laz=min(tr[u].laz,k);tr[u].mx=min(tr[u].mx,k);return;}
	if(l<=(tr[u].l+tr[u].r)>>1) update(ls(u),l,r,k);
	if(r>(tr[u].l+tr[u].r)>>1) update(rs(u),l,r,k);
	tr[u].mx=min(tr[u].laz,max(tr[ls(u)].mx,tr[rs(u)].mx));
}
int query(int u,int v){
	int an=tr[u].laz;
	if(tr[u].l==tr[u].r) return min(an,tr[u].mx);
    else if(v<=((tr[u].l+tr[u].r)>>1)) return min(an,query(ls(u),v));
    else return min(an,query(rs(u),v));
}
void upde(int x,int y,int k){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		update(1,id[top[x]],id[x],k);
		x=f[top[x]][0];if(x==0) break;
	}
	if(dep[x]>dep[y]) swap(x,y);
	if(x!=y) update(1,id[x]+1,id[y],k);
}
inline int lcs(int x,int y){
	int an=-1;
	if(dep[x]<dep[y]) swap(x,y);
	for(int i=20;i>=0;i--) if(dep[f[x][i]]>=dep[y]) an=max(an,ma[x][i]),x=f[x][i];
	if(x==y) return an;
	for(int i=20;i>=0;i--) if(f[x][i]!=f[y][i]) an=max(an,max(ma[x][i],ma[y][i])),x=f[x][i],y=f[y][i];
	return max(an,max(ma[x][0],ma[y][0]));
}
void dfs1(int u,int fa,int deep){
	dep[u]=deep;f[u][0]=fa;siz[u]=1;int ms=-1;
	for(int i=1;i<=20;i++) f[u][i]=f[f[u][i-1]][i-1];
	for(int i=1;i<=20;i++) ma[u][i]=max(ma[u][i-1],ma[f[u][i-1]][i-1]);
	for(auto v:a[u]){
		if(v.v==fa) continue;
		ma[v.v][0]=v.l;tl[v.v]=v.r;nx[v.v]=v.id;
		dfs1(v.v,u,deep+1);
		siz[u]+=siz[v.v];
		if(siz[v.v]>ms) son[u]=v.v,ms=siz[v.v];
	}
}
void dfs2(int u,int tf){
	wt[++cnt]=tl[u];id[u]=cnt;top[u]=tf;if(nx[u]!=0) dfn[nx[u]]=cnt;
	if(!son[u]) return;
	dfs2(son[u],tf);
	for(auto v:a[u]) if(v.v!=f[u][0]&&v.v!=son[u]) dfs2(v.v,v.v);
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(nullptr);
	cin>>T;while(T--){
		n=m=cnt=nx[1]=tl[1]=0;cin>>n>>m;
		b.clear();c.clear();
		memset(siz,0,(n+1)*sizeof(siz[0]));memset(son,0,(n+1)*sizeof(son[0]));
		memset(ma,0,(n+1)*sizeof(ma[0])),memset(f,0,(n+1)*sizeof(f[0])),memset(dep,0,(n+1)*sizeof(dep[0]));
		for(int i=1;i<=m;i++){
			int u,v,l,r;cin>>u>>v>>l>>r;
			if(i<n) a[u].push_back({0,v,l,r,i}),a[v].push_back({0,u,l,r,i}),c.push_back({u,v,l,r,i});
			else b.push_back({u,v,l,r,i});
		}
		dfs1(1,0,1);dfs2(1,1);build(1,1,n);sort(b.begin(),b.end(),cwp);
		for(int i=0;i<b.size();i++) b[i].l=max(b[i].l,lcs(b[i].u,b[i].v)+1);
		for(int i=0;i<b.size();i++) upde(b[i].u,b[i].v,b[i].r-1);
		for(int i=0;i<n-1;i++) c[i].r=query(1,dfn[i+1]);
		for(auto no:b) c.push_back(no);
		sort(c.begin(),c.end(),cmp);
		int ok=1;
		priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;
		for(int i=1,j=0;i<=m;i++){
			while(j<m&&c[j].l<=i) pq.push({c[j].r,c[j].id}),j++;
			if(pq.empty()||pq.top().first<i){ok=0;break;}
			else ans[pq.top().second]=i,pq.pop();
		}
		if(!ok){cout<<"NO\n";}
		else{cout<<"YES\n";for(int i=1;i<=m;i++) cout<<ans[i]<<' ';cout<<'\n';}
		for(int i=1;i<=n;i++) a[i].clear();
	} 
}
```
