# Solution

考虑求出整棵树的 BFS 序，设为 $u_{1,2,3,\dots,n}$，则每个限制相当于给定 $(l,r)$，要求存在 $l \le i \le r$ 满足 $L \le u_i \le R$。这样的 $l$ 和 $r$ 显然可以通过在 **DFS 序上二分**求出。

注意到所有的 $(l,r)$ **要么包含，要么相离**。因此只需要求出所有极小的限制即可。这样可以满足 $\sum r-l=O(n)$。

对于一组限制，可以将其中所有点 $u_{l \cdots r}$ 按照大小排序，得到 $O(n)$ 条形如 $x_i \le L \le R \le y_i$ 是**不行的**的性质。

转化为平面上，转化为矩形并问题，可以扫描线解决。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10;
int n,m,dep[MAXN],dfn[MAXN],rev[MAXN],tot,psl[MAXN],ptot,pre[MAXN],sze[MAXN];
vector<int> G[MAXN],occ[MAXN];
void dfs(int u) {
	psl[u]=++ptot,pre[ptot]=u,sze[u]=1;
	occ[dep[u]].push_back(ptot);
	for(auto v:G[u]) dep[v]=dep[u]+1,dfs(v),sze[u]+=sze[v];
	return ;
}
void bfs() {
	queue<int> q;
	q.push(1);
	while(!q.empty()) {
		int u=q.front(); q.pop();
		dfn[u]=++tot,rev[tot]=u;
		for(auto v:G[u]) q.push(v);
	}
	return ;
}
set<int> al;
int tag[MAXN<<2];
struct INFO {int mn,pos;}t[MAXN<<2];
struct UPD {int l,r,v;};
vector<UPD> upd[MAXN];
INFO operator +(INFO A,INFO B) {
	INFO C;
	C.mn=min(A.mn,B.mn);
	if(A.mn<=B.mn) C.pos=A.pos;
	else C.pos=B.pos;
	return C;	
}
INFO operator +(INFO A,int B) {
	return A.mn+=B,A;	
}
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
void push_down(int k,int l,int r) {return tag[lson]+=tag[k],tag[rson]+=tag[k],t[lson]=t[lson]+tag[k],t[rson]=t[rson]+tag[k],tag[k]=0,void();}
void update(int k,int l,int r,int x,int y,int v) {
	if(x<=l&&r<=y) return tag[k]+=v,t[k]=t[k]+v,void();
	push_down(k,l,r);
	if(x<=mid) update(lson,l,mid,x,y,v);
	if(y>mid) update(rson,mid+1,r,x,y,v);
	return t[k]=t[lson]+t[rson],void();	
}
void build(int k,int l,int r) {
	t[k]={0,l};
	if(l!=r) build(lson,l,mid),build(rson,mid+1,r);
	return ;	
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,2,n) {int fa;cin>>fa,G[fa].push_back(i);}
	dfs(1),bfs();
	vector<pair<int,int>> lim;
	cin>>m;
	ffor(i,1,m) {
		int u,k;
		cin>>u>>k;
		if(dep[u]+k<=n) {
			int id=lower_bound(occ[dep[u]+k].begin(),occ[dep[u]+k].end(),psl[u])-occ[dep[u]+k].begin();
			if(id<occ[dep[u]+k].size()) {
				int ll=pre[occ[dep[u]+k][id]];
				id=lower_bound(occ[dep[u]+k].begin(),occ[dep[u]+k].end(),psl[u]+sze[u])-occ[dep[u]+k].begin()-1;
				int rr=pre[occ[dep[u]+k][id]];
				lim.push_back({dfn[ll],dfn[rr]});
			}
		}
	}
	sort(lim.begin(),lim.end(),[](pair<int,int> A,pair<int,int> B) {
		return A.second-A.first<B.second-B.first;
	});
	for(auto pr:lim) {
		int l=pr.first,r=pr.second;
		auto it=al.lower_bound(l);
		if(it!=al.end()&&*it<=r) continue ;
		vector<int> vc;
		ffor(i,l,r) vc.push_back(rev[i]),al.insert(i);
		vc.push_back(0),vc.push_back(n+1);
		sort(vc.begin(),vc.end());
		ffor(j,0,vc.size()-2) if(vc[j]+1<=vc[j+1]-1) {
			upd[vc[j]+1].push_back({vc[j]+1,vc[j+1]-1,1});
			upd[vc[j+1]].push_back({vc[j]+1,vc[j+1]-1,-1});
		}
	}
	int L=-1,R=-1;
	build(1,1,n);
	ffor(i,1,n) {
		for(auto pr:upd[i]) update(1,1,n,pr.l,pr.r,pr.v);
		if(i!=1) update(1,1,n,1,i-1,1);
		if(t[1].mn==0) {
			int l=i,r=t[1].pos;
			if(L==-1||r-l<R-L) L=l,R=r;	
		}
	}
	cout<<L<<' '<<R<<'\n';
	return 0;
}
```
