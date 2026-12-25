## 分析

这题一看就非常不可做，再一看值域怎么这么小，考虑枚举答案。枚举完之后只考虑边权不超过当前值的边，问题变成动态加边删边判连通性，因为没有重边以及删不存在的边这种东西，直接上线段树分治即可。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+10;
struct edge
{
	int u,v,w;
};
vector<edge> tr[N<<2];
int fa[N],n,q,ans[N],sz[N];
pair<int,int> qry[N];
stack<pair<int,int>> us;
stack<int> uf;
void undo(int x)
{
	while(us.size()>x)
	{
		fa[uf.top()]=uf.top();
		sz[us.top().first]=us.top().second;
		us.pop();
		uf.pop();
	}
}
int find(int x)
{
	return (fa[x]==x?x:find(fa[x]));
}
void merge(int x,int y)
{
	int fx=find(x),fy=find(y);
	if(fx==fy) return;
	if(sz[fx]>sz[fy]) swap(fx,fy);
	uf.push(fx);us.push({fy,sz[fy]});
	sz[fy]+=sz[fx];
	fa[fx]=fy;
}
void upd(int l,int r,edge x,int s=1,int t=q,int p=1)
{
	if(l<=s&&t<=r)
	{
		tr[p].push_back(x);
		return;
	}
	int m=s+t>>1;
	if(l<=m) upd(l,r,x,s,m,p<<1);
	if(r>m) upd(l,r,x,m+1,t,p<<1|1);
}
void solve(int mxval,int s=1,int t=q,int p=1)
{
	int lst=uf.size();
	int m=s+t>>1;
	for(auto E:tr[p])
	{
		int u=E.u,v=E.v,w=E.w;
		if(w>mxval) continue;
		merge(u,v);
	}
	if(s==t)
	{
		if(qry[s].first&&find(qry[s].first)==find(qry[s].second))
		ans[s]=mxval;
	}
	else solve(mxval,s,m,p<<1),solve(mxval,m+1,t,p<<1|1);
	undo(lst);
}
map<pair<int,int>,pair<int,int>> mp;
int main()
{
	cin>>n>>q;
	for(int i=1;i<=n;i++) fa[i]=i,sz[i]=1;
	for(int i=1;i<=q;i++)
	{
		int opt,x,y,w;
		cin>>opt>>x>>y;
		x++;y++;
		if(x>y) swap(x,y);
		if(!opt) cin>>w,mp[{x,y}]={i,w};
		else if(opt==1)
		{
			auto [l,v]=mp[{x,y}];
			edge tp={x,y,v};
			upd(l,i,tp);
			mp[{x,y}]={0,0};
		}
		else qry[i]={x,y};
	}
	for(auto p:mp)
	{
		if(!p.second.first) continue;
		edge tp={p.first.first,p.first.second,p.second.second};
		upd(p.second.first,q,tp);
	}
	memset(ans,-1,sizeof ans);
	for(int t=10;~t;t--) solve(t);
	for(int i=1;i<=q;i++) if(qry[i].first) cout<<ans[i]<<'\n';
}
