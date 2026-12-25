TopTree 板子，每个族维护族内除界点外的点中到上下界点最近的距离和族路径长度，容易做到 $O(n\log n)$，轻松拿下最优解。

```cpp
#include<bits/stdc++.h>
#define N 100009
#define ll long long
#define INF 0x3f3f3f3f3f3f3f3fll
using namespace std;
struct node{
	int u,v,id;
	ll up,dn,len;
	char tp;
} tr[N<<1];
int n,q;
int pos[N],fa[N<<1],ls[N<<1],rs[N<<1];
int Rt;ll w[N];
bool is[N];
unordered_map<ll,int> mp;
int ppos[N];
int compress(node x,node y,node &ret){
	assert(x.v==y.u);
	int t=x.v;
	ret.up=min(x.up,y.up+x.len);if(is[t])ret.up=min(ret.up,x.len);
	ret.dn=min(y.dn,x.dn+y.len);if(is[t])ret.dn=min(ret.dn,y.len);
	ret.len=x.len+y.len;ret.u=x.u;ret.v=y.v;ret.tp='C';
	ret.tp='C';return t;
}
int rake(node x,node y,node &ret){
	ret.u=x.u;ret.v=y.v;assert(x.u==y.u);int t=x.v;
	ret.up=min(x.up,y.up);if(is[t])ret.up=min(ret.up,x.len);
	ret.dn=min(y.dn,x.up+y.len);if(is[t])ret.dn=min(ret.dn,x.len+y.len);
	ret.len=y.len;
	ret.tp='R';return t;
}
void upd(int u){
	if(!u)return;
	if(tr[u].tp=='C'){
		compress(tr[ls[u]],tr[rs[u]],tr[u]);upd(fa[u]);
	}
	else{
		rake(tr[ls[u]],tr[rs[u]],tr[u]);upd(fa[u]);
	}
}
ll qry(int x){
	if(is[x])return 0;
	if(!pos[x]){
		ll ret=INF;
		if(x==1){
			if(is[tr[Rt].v])ret=tr[Rt].len;
			return min(tr[Rt].up,ret);
		}
		else{
			if(is[tr[Rt].u])ret=tr[Rt].len;
			return min(tr[Rt].dn,ret);
		}
	}
	int y=pos[x];ll ret=INF,u,v;
	if(tr[y].tp=='C'){
		u=tr[ls[y]].len;v=tr[rs[y]].len;
		ret=min(tr[ls[y]].dn,tr[rs[y]].up);
	}
	else{
		u=tr[ls[y]].len;v=tr[ls[y]].len+tr[rs[y]].len;
		ret=min(tr[ls[y]].dn,tr[rs[y]].up+tr[ls[y]].len);
	}
	while(fa[y]){
		int z=fa[y];
		if(tr[z].tp=='C'){
			if(y==ls[z]){
				ret=min(ret,v+(is[tr[y].v]?0:tr[rs[z]].up));
				v+=tr[rs[z]].len;
			}
			else{
				ret=min(ret,u+(is[tr[y].u]?0:tr[ls[z]].dn));
				u+=tr[ls[z]].len;
			}
		}
		else{
			if(y==ls[z]){
				ret=min(ret,tr[rs[z]].up+u);
				if(is[tr[y].v])ret=min(ret,v);
				v=u+tr[rs[z]].len;
			}
			else{
				ret=min(ret,tr[ls[z]].up+u);
				if(is[tr[ls[z]].v])ret=min(ret,u+tr[ls[z]].len);
			}
		}
		y=z;
	}
	if(is[tr[y].u])ret=min(ret,u);
	if(is[tr[y].v])ret=min(ret,v);
	return ret;
}
basic_string<int> g[N],H[N];
int ffa[N],fps[N],son[N],sz[N],top[N],tot;
basic_string<int> st[N];
void dfs1(int u){
	sz[u]=1;
	for(int v:g[u]){
		if(v==ffa[u])continue;
		ffa[v]=u;fps[v]=++tot;
		tr[tot].u=u;tr[tot].v=v;tr[tot].id=tot;
		tr[tot].up=tr[tot].dn=INF;
		int t=mp[1ll*u*n+v];
		ppos[t]=tot;tr[tot].len=w[t];
		dfs1(v);
		if(sz[v]>sz[son[u]])son[u]=v;
		sz[u]+=sz[v];
	}
}
void dfs2(int u,int tp){
	st[tp]+=u;if(son[u])dfs2(son[u],tp);
	for(int v:g[u]){
		if(v==ffa[u]||v==son[u])continue;
		dfs2(v,v);
	}
}
basic_string<int> pre[N],vec[N];
int build(int u,int l,int r){
	if(l>r)return 0;
	if(l==r)return fps[vec[u][l]];
	int L=l,R=r;
	while(L+1<R){
		int mid=L+R>>1;
		if((pre[u][mid]-pre[u][l-1])*2<=pre[u][r]-pre[u][l-1])L=mid;
		else R=mid;
	}
	int mid=L;
	L=build(u,l,mid);R=build(u,mid+1,r);
	++tot;tr[tot].id=tot;
	int t=rake(tr[L],tr[R],tr[tot]);
	pos[t]=tot;fa[L]=fa[R]=tot;
	ls[tot]=L;rs[tot]=R;
	return tot;
}
int cbuild(int u,int l,int r){
	if(l>r)return 0;
	if(l==r)return fps[vec[u][l]];
	int L=l,R=r;
	while(L+1<R){
		int mid=L+R>>1;
		if((pre[u][mid]-pre[u][l-1])*2<=pre[u][r]-pre[u][l-1])L=mid;
		else R=mid;
	}
	int mid=L;
	L=cbuild(u,l,mid);R=cbuild(u,mid+1,r);
	++tot;tr[tot].id=tot;
	int t=compress(tr[L],tr[R],tr[tot]);
	pos[t]=tot;fa[L]=fa[R]=tot;
	ls[tot]=L;rs[tot]=R;
	return tot;
}
void dfs3(int u){
	for(int x:st[u]){
		if(!son[x])continue;
		pre[x]+=0;vec[x]+=0;
		for(int v:g[x]){
			if(v==son[x]||v==ffa[x])continue;
			dfs3(v);vec[x]+=v;
		}
		for(int i=1;i<vec[x].size();i++){
			pre[x]+=(pre[x][i-1]+sz[vec[x][i]]);
		}
		int rt=build(x,1,vec[x].size()-1);
		if(rt){
			++tot;tr[tot].id=tot;
			int t=rake(tr[rt],tr[fps[son[x]]],tr[tot]);
			pos[t]=tot;fa[rt]=fa[fps[son[x]]]=tot;
			ls[tot]=rt;rs[tot]=fps[son[x]];
			fps[son[x]]=tot;
		}
	}
	vec[u].clear();pre[u].clear();
	pre[u]+=0;vec[u]+=0;
	for(int x:st[u])vec[u]+=x;
	for(int i=1;i<vec[u].size();i++)pre[u]+=pre[u][i-1]+sz[ffa[vec[u][i]]]-sz[vec[u][i]];
	if(u!=1)fps[u]=cbuild(u,1,vec[u].size()-1);
	else Rt=fps[u]=cbuild(u,2,vec[u].size()-1);
}

int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>q;
	for(int i=1,x,y;i<n;i++){
		cin>>x>>y>>w[i],g[x]+=y,g[y]+=x;mp[1ll*x*n+y]=mp[1ll*y*n+x]=i;
	}
	dfs1(1);dfs2(1,1);dfs3(1);
	for(int i=1,op,x,y,z;i<=q;i++){
		cin>>op;
		if(op==1){
			cin>>x;ll t=qry(x);
			cout<<((t>=1e17)?-1:t)<<"\n";
		}
		else if(op==3){
			cin>>x>>y>>z;int t=mp[1ll*n*x+y];
			w[t]=z;tr[ppos[t]].len=z;upd(fa[ppos[t]]);
		}
		else{
			cin>>x;
			is[x]^=1;upd(pos[x]);
		}
	}
	return 0;
}
```
