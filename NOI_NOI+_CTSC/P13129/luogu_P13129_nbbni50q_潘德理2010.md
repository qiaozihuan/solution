看看这题是在让我们做什么。

每次修改一条从 $x$ 点到根的路径，对于这条链上的所有二元组，如果其左值为 $c$ 则不操作，否则将左值改为 $c$，右值改为 $z$。

看到路径操作我们可以想到树剖。每条重链开一个 vector，存放三元组 $(l,r,val)$，以维护左值连续段。另外使用一个支持区间覆盖，单点查询的线段树维护所有点的右值。每次修改时会修改一些重链的前缀，我们将重链对应的 vector 的这一部分取下来，全部弹出 vector 并检查其左值是否为 $c$。如果不是，还需要在线段树上将这一部分的右值改为 $z$。最后将新的左值连续段放回 vector 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
struct sgt{
	#define mid ((le+ri)>>1)
	#define ls (u<<1)
	#define rs ((u<<1)|1)
	#define lp ls,le,mid
	#define rp rs,mid+1,ri
	int s[N<<2];
	void push_down(int u){
		if(s[u]){
			s[ls]=s[u];
			s[rs]=s[u];
			s[u]=0;
		}
	}
	void upd(int u,int le,int ri,int x,int y,int k){
		if(x<=le&&ri<=y){
			s[u]=k;
			return;
		}
		push_down(u);
		if(x<=mid) upd(lp,x,y,k);
		if(y>mid) upd(rp,x,y,k);
	}
	int que(int u,int le,int ri,int x){
		if(le==ri){
			return s[u];
		}
		push_down(u);
		if(x<=mid) return que(lp,x);
		return que(rp,x);
	}
}t;
int n,q;
vector<int> e[N];
int sz[N],fr[N],dep[N],hs[N];
int dfn[N],dc,top[N],len[N];
vector<array<int,3>> seg[N];
void dfs0(int u,int fa){
	sz[u]=1;
	dep[u]=dep[fa]+1;
	for(int v:e[u]){
		if(v==fa) continue;
		dfs0(v,u);
		sz[u]+=sz[v];
		if(sz[v]>sz[hs[u]]) hs[u]=v;
	}
}
void dfs1(int u,int t){
	top[u]=t;
	dfn[u]=++dc;
	len[t]++;
	if(!hs[u]) return;
	dfs1(hs[u],t);
	for(int v:e[u]){
		if(v==hs[u]) continue;
		dfs1(v,v);
	}
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>q;
	for(int i=2;i<=n;i++){
		cin>>fr[i];
		e[fr[i]].push_back(i);
	}
	dfs0(1,0);
	dfs1(1,1);
	for(int i=1;i<=n;i++){
		if(i==top[i]){
			seg[i].push_back({dfn[i],dfn[i]+len[i]-1,0});
		}
	}
	for(int j=1;j<=q;j++){
		int op,x,k;
		cin>>op>>x;
		if(op==1){
			cin>>k;
			while(x){
				int u=top[x];
				int w=dfn[x];
				while(!seg[u].empty()){
					auto [l,r,val]=*(--seg[u].end());
					seg[u].pop_back();
					if(r<=w){
						if(val!=k){
							t.upd(1,1,n,l,r,j);
						}
						if(r==w) break;
					}
					else{
						seg[u].push_back({w+1,r,val});
						if(val!=k){
							t.upd(1,1,n,l,w,j);
						}
						break;
					}
				}
				seg[u].push_back({dfn[u],w,k});
				x=fr[top[x]];
			}
		}
		else if(op==2){
			int u=top[x];
			int w=dfn[x];
			auto it=upper_bound(seg[u].begin(),seg[u].end(),array<int,3>{w+1,0,0},greater<array<int,3>>());
			auto [l,r,val]=*it;
			cout<<val<<" "<<t.que(1,1,n,w)<<"\n";
		}
		
	}
}
```
