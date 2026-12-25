介绍一个 $\mathcal O(n\log^2 n)$ 的做法。

首先看到要求的东西就很容易想到二分，于是你给每个颜色赋一个随机权值然后就可以用和哈希二分答案了。

然后问题就是求一条路径上颜色小于等于 $k$ 的所有点的随机权值和是多少，可以拆成三条以根为起点的路径，于是可以用可持久化线段树维护。

然后就做完了。

### Code
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const int N=1e5+10;
int n,m;
int c[N];
ull tr[N<<5],val[N];
vector<int> g[N];
int rt[N];
int cnt,ls[N<<5],rs[N<<5];
mt19937_64 rnd(114514);
void build(int l,int r,int &p){
	p=++cnt;
	if(l==r) return;
	int mid=l+r>>1;
	build(l,mid,ls[p]),build(mid+1,r,rs[p]);
}
void upd(int o,int &p,int l,int r,int x){
	p=++cnt;
	tr[p]=tr[o],ls[p]=ls[o],rs[p]=rs[o];
	if(l==r) return tr[p]+=val[x],void();
	int mid=l+r>>1;
	if(x<=mid) upd(ls[o],ls[p],l,mid,x);
	else upd(rs[o],rs[p],mid+1,r,x);
	tr[p]=tr[ls[p]]+tr[rs[p]];
}
ull qry(int p,int l,int r,int x){
	if(x==0) return 0;
	if(r<=x) return tr[p];
	int mid=l+r>>1;
	ull sum=qry(ls[p],l,mid,x);
	if(mid<x) sum+=qry(rs[p],mid+1,r,x);
	return sum;
}
int p1,dfn[N],rnk[N];
int lg[N],st[21][N];
void dfs(int x,int fa){
	rnk[dfn[x]=++p1]=x;
	st[0][dfn[x]]=dfn[fa];
	upd(rt[fa],rt[x],1,n,c[x]);
	for(int v:g[x]){
		if(v==fa) continue;
		dfs(v,x);
	}
}
int lca(int x,int y){
	if(x==y) return x;
	x=dfn[x],y=dfn[y];
	if(x>y) swap(x,y);
	int lc=lg[y-x];
	return rnk[min(st[lc][x+1],st[lc][y-(1<<lc)+1])];
}
ull chk(int x,int y,int k){
	int lc=lca(x,y);
	return qry(rt[x],1,n,k)+qry(rt[y],1,n,k)-qry(rt[lc],1,n,k)*2+val[c[lc]]*(c[lc]<=k);
}
int main(){
	cin>>n;
	for(int i=1;i<=n;i++) val[i]=rnd();
	for(int i=1,x,y;i<n;i++){
		cin>>x>>y;
		g[x].push_back(y);
		g[y].push_back(x);
	}
	for(int i=1;i<=n;i++) cin>>c[i];
	build(1,n,rt[0]);
	dfs(1,0);
	for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
	for(int j=1;j<=20;j++){
		for(int i=1;i+(1<<j)-1<=n;i++){
			st[j][i]=min(st[j-1][i],st[j-1][i+(1<<j-1)]);
		}
	}
	cin>>m;
	while(m--){
		int x1,y1,x2,y2;
		cin>>x1>>y1>>x2>>y2;
		int l=0,r=n;
		while(l<r){
			int mid=l+r+1>>1;
			if(chk(x1,y1,mid)==chk(x2,y2,mid)) l=mid;
			else r=mid-1;
		}
		cout<<l<<"\n";
	}
	return 0;
}
```
