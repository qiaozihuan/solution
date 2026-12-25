# Solution

考虑 Boruvka。

计算最小边，显然只有两种情况：$u=x$ 或 $u \in [l,r]$。前者直接暴算，后者扫两遍算贡献。

复杂度 $O(n \log^2 n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10,INF=0x3f3f3f3f3f3f3f3f;
int n,m,p[MAXN],ans;
vector<pair<int,int>> G[MAXN];
pair<int,int> mn[MAXN<<2],tag[MAXN<<2];
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
void update(int k,int l,int r,int pos,pair<int,int> pr) {
	if(l==r) return mn[k]=pr,void();
	if(pos<=mid) update(lson,l,mid,pos,pr);
	else update(rson,mid+1,r,pos,pr);
	return mn[k]=min(mn[lson],mn[rson]),void();	
}
pair<int,int> query(int k,int l,int r,int x,int y) {
	if(x<=l&&r<=y) return mn[k];
	if(y<=mid) return query(lson,l,mid,x,y);
	if(x>mid) return query(rson,mid+1,r,x,y);
	return min(query(lson,l,mid,x,y),query(rson,mid+1,r,x,y));	
}
vector<int> bl[MAXN];
int fa[MAXN],sze[MAXN];
int find(int k) {return (fa[k]==k)?k:(fa[k]=find(fa[k]));}
set<int> pos;
struct Edge {int u,v,w;};
void merge(int u,int v) {
	u=find(u),v=find(v);
	if(sze[u]<sze[v]) swap(u,v);
	pos.erase(v),sze[u]+=sze[v];
	for(auto id:bl[v]) bl[u].push_back(id);
	vector<int>().swap(bl[v]);
	fa[v]=u;
	return ;
}
void Build(int k,int l,int r) {
	mn[k]=tag[k]={INF,0};
	if(l!=r) Build(lson,l,mid),Build(rson,mid+1,r);
	return ;
}
void push_down(int k,int l,int r) {
	return tag[lson]=min(tag[lson],tag[k]),tag[rson]=min(tag[rson],tag[k]),mn[lson]=min(mn[lson],tag[k]),mn[rson]=min(mn[rson],tag[k]),void();	
}
void Update(int k,int l,int r,int x,int y,pair<int,int> v) {
	if(x<=l&&r<=y) return tag[k]=min(tag[k],v),mn[k]=min(mn[k],v),void();
	push_down(k,l,r);
	if(x<=mid) Update(lson,l,mid,x,y,v);
	if(y>mid) Update(rson,mid+1,r,x,y,v);
	return mn[k]=min(mn[lson],mn[rson]),void();
}
pair<int,int> Query(int k,int l,int r,int pos) {
	if(l==r) return mn[k];
	push_down(k,l,r);
	if(pos<=mid) return Query(lson,l,mid,pos);
	return Query(rson,mid+1,r,pos);	
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,n) cin>>p[i],fa[i]=i,bl[i].push_back(i),sze[i]=1,pos.insert(i);
	ffor(i,1,m) {
		int x,l,r;
		cin>>x>>l>>r,G[x].push_back({l,r});	
	}
	while(pos.size()>1) {
		ffor(i,1,n) update(1,1,n,i,{p[i],i});
		vector<Edge> vc;
		map<int,pair<int,int>> mn;
		for(auto id:pos) {
			for(auto t:bl[id]) update(1,1,n,t,{INF,t});
			pair<int,int> ot={INF,0};
			for(auto t:bl[id]) for(auto pr:G[t]) {
				auto psl=query(1,1,n,pr.first,pr.second);
				psl.first+=p[t],ot=min(ot,psl);
			}
			if(ot.first!=INF) if(mn.count(id)) mn[id]=min(mn[id],ot); else mn[id]=ot;	
			for(auto t:bl[id]) update(1,1,n,t,{p[t],t});
		}
		Build(1,1,n);
		vector<int> mzx;
		for(auto id:pos) mzx.push_back(id);
		for(auto id:mzx) {
			pair<int,int> ot={INF,0};
			for(auto t:bl[id]) {
				auto pr=Query(1,1,n,t);
				pr.first+=p[t],ot=min(ot,pr);
			}
			if(ot.first!=INF) if(mn.count(id)) mn[id]=min(mn[id],ot); else mn[id]=ot;	
			for(auto t:bl[id]) for(auto pr:G[t]) Update(1,1,n,pr.first,pr.second,{p[t],t});
		}
		reverse(mzx.begin(),mzx.end());
		Build(1,1,n);
		for(auto id:mzx) {
			pair<int,int> ot={INF,0};
			for(auto t:bl[id]) {
				auto pr=Query(1,1,n,t);
				pr.first+=p[t],ot=min(ot,pr);
			}
			if(ot.first!=INF) if(mn.count(id)) mn[id]=min(mn[id],ot); else mn[id]=ot;	
			for(auto t:bl[id]) for(auto pr:G[t]) Update(1,1,n,pr.first,pr.second,{p[t],t});
		}
		for(auto pr:mn) vc.push_back({pr.first,pr.second.second,pr.second.first});
		for(auto pr:vc) {
			int u=pr.u,v=pr.v,w=pr.w;
			if(find(u)!=find(v)) merge(u,v),ans+=w;
		}
	}
	cout<<ans;
	return 0;
}
```

不知为啥写的很丑。可能是我太困了。 /shui
