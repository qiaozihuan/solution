高阶套路题，学到了哦。

考虑如果度数较小怎么做？每次更新高度，可以枚举出边，考察每条边是否断裂，如果断裂就记录断裂时间。

问题转化为一个图，每次断裂一条边。给定两个点，求第几次操作使得两点不联通。贪心地，可以求图关于断裂时间的最大生成树，在树上倍增，求两点之间路径最小值。当然也可以 kruskal 重构树做。

但是可能面临度数较大的情况，此时可以考虑给图定向。

注意到没有两条线段相交。~~这是为了防止电缆缠结。~~ 这说明，图是简单联通无向平面图。

平面图有一个奇妙的性质，存在一个点使得度数 $\le 5$ ，[证明](https://oi-wiki.org/graph/planar/) 。显然，平面图删去一个点仍是平面图。所以可以每次找出度数最小的点，对未定向的边定向，再删除该点，类似拓扑排序。这样使得所有点的出度 $\le 5$ 。显然可以用 set 维护上述过程。

然后考虑更新，首先对于出边，可以枚举，暴力判断。

对于入边。推一下式子可以知道，对于有向边 $(u,v,L)$  不断裂，仅当 $z_u-\sqrt{L^2-(x_u-x_v)^2-(y_u-y_v)^2} \le z_v \le z_u+\sqrt{L^2-(x_u-x_v)^2-(y_u-y_v)^2}$ ，即 $z_v$ 在一个区间内。可以对每个点记录入边的所有区间 $[l,r]$ ，每次取 $l >  z_u$ 和 $r < z_u$ 的区间，删除这条入边。显然也可以用 set 维护上述过程。

因为度数可以视为常数，复杂度为 $O(n \log n)$ 。

```
#include<bits/stdc++.h>
using namespace std;
using pii=pair<int,int>;
using spi=set<pii>::iterator;
using ll=long long;
using ld=long double;
constexpr int N=2e6,Lg=21,inf=1e9;
int T,n,x[N],y[N],m,u,v,l,k,hi,q,t,tot,jf,js,fa[N],pat,res;
ld z[N];
int h[N],to[N<<1],w[N<<1],nxt[N<<1],ec;
int H[N],To[N<<1],W[N<<1],Nxt[N<<1],Ec;
int d[N],dep[N],Fa[Lg][N],rm[Lg][N];
set<pii> sl[N],sr[N],Q;
spi it;
vector<pii> tr[N];
bitset<N> vis;
map<pair<int,int>,int> mp;
struct edge{
	int u,v,l;
	bool operator<(edge E){
		return l>E.l;
	}
}e[N];
void add(int u,int v,int l){
	to[ec]=v,w[ec]=l,nxt[ec]=h[u],h[u]=ec,ec++;
	to[ec]=u,w[ec]=l,nxt[ec]=h[v],h[v]=ec,ec++;
	return;
}
ld pf(ld x){
	return x*x;
}
ld lim(int u,int v,int l){
	return sqrtl(pf(l)-pf(x[u]-x[v])-pf(y[u]-y[v]));
}
void Add(int u,int v,int l){
	mp[{u,v}]=Ec,To[Ec]=v,W[Ec]=l,Nxt[Ec]=H[u],H[u]=Ec,Ec++;
	sl[v].insert({ceil(-lim(u,v,l)),u});
	sr[v].insert({floor(lim(u,v,l)),u});
	return;
}
int find(int x){
	if(x!=fa[x])fa[x]=find(fa[x]);
	return fa[x];
}
void dfs(int x){
	vis[x]=1;
	int tf,ts;
	for(int i=0;i<tr[x].size();i++){
		tf=tr[x][i].first,ts=tr[x][i].second;
		if(tf!=Fa[0][x]){
			Fa[0][tf]=x,rm[0][tf]=ts,dep[tf]=dep[x]+1,dfs(tf);
		}
	}
	return;
}
int path(int x,int y){
	res=inf;
	for(int i=Lg-1;i>=0;i--){
		if(dep[Fa[i][x]]>=dep[y]){
			res=min(res,rm[i][x]),x=Fa[i][x];
		}
	}
	for(int i=Lg-1;i>=0;i--){
		if(dep[Fa[i][y]]>=dep[x]){
			res=min(res,rm[i][y]),y=Fa[i][y];
		}
	}
	if(x==y)return res;
	for(int i=Lg-1;i>=0;i--){
		if(Fa[i][x]!=Fa[i][y]){
			res=min(res,rm[i][x]),x=Fa[i][x];
			res=min(res,rm[i][y]),y=Fa[i][y];
		}
	}
	res=min(res,min(rm[0][x],rm[0][y]));
	return res;
}
pair<int,int> fm(int x,int y){
	return {x,y};
}
int main(){
	scanf("%d",&T);
	while(T--){
		scanf("%d",&n);
		for(int i=0;i<n;i++)scanf("%d%d",&x[i],&y[i]);
		scanf("%d",&m);
		for(int i=0;i<n;i++)h[i]=-1,d[i]=0;
		for(int i=0;i<ec;i++)to[i]=0,w[i]=0,nxt[i]=0;
		ec=0;
		for(int i=0;i<m;i++){
			scanf("%d%d%d",&u,&v,&l),u--,v--,add(u,v,l);
			d[u]++,d[v]++;
		}
		for(int i=0;i<n;i++)H[i]=-1,sl[i].clear(),sr[i].clear();
		for(int i=0;i<Ec;i++)To[i]=0,W[i]=0,Nxt[i]=0;
		Ec=0,vis.reset(),mp.clear();
		for(int i=0;i<n;i++)Q.insert({d[i],i});
		while(!Q.empty()){
			t=Q.begin()->second,Q.erase(Q.begin());
			for(int i=h[t];i>=0;i=nxt[i]){
				if(!vis[i>>1]){
					Q.erase ({d[to[i]],to[i]}),d[to[i]]--;
					Q.insert({d[to[i]],to[i]});
					Add(t,to[i],w[i]),vis[i>>1]=1;
				}
			}
		}
		for(int i=0;i<n;i++)z[i]=0;
		vis.reset(),tot=0;
		scanf("%d",&k);
		for(int i=0;i<k;i++){
			scanf("%d%d",&v,&hi),v--;
			for(int j=H[v];j>=0;j=Nxt[j]){
				if(vis[j])continue;
			    sl[To[j]].erase
				({ceil (z[v]-lim(v,To[j],W[j])),v});
				sr[To[j]].erase
				({floor(z[v]+lim(v,To[j],W[j])),v});
				if(z[To[j]]<ceil (z[v]+hi-lim(v,To[j],W[j]))){
					e[tot]={v,To[j],i},tot++,vis[j]=1;
					continue;
				}
				if(z[To[j]]>floor(z[v]+hi+lim(v,To[j],W[j]))){
					e[tot]={v,To[j],i},tot++,vis[j]=1;
					continue;
				}
				sl[To[j]].insert
				({ceil (z[v]+hi-lim(v,To[j],W[j])),v});
				sr[To[j]].insert
				({floor(z[v]+hi+lim(v,To[j],W[j])),v});
			}
			it=sl[v].upper_bound({z[v]+hi,inf});
			for(spi j=it;j!=sl[v].end()  ;j++){
				jf=j->first,js=j->second;
				e[tot]={js,v,i},tot++,vis[mp[{js,v}]]=1;
				sr[v].erase
				({floor(z[js]+lim(js,v,W[mp[{js,v}]])),js});
			}
			sl[v].erase(it,sl[v].end());
			it=sr[v].lower_bound({z[v]+hi,0});
			for(spi j=sr[v].begin();j!=it;j++){
				jf=j->first,js=j->second;
				e[tot]={js,v,i},tot++,vis[mp[{js,v}]]=1;
				sl[v].erase
				({ceil (z[js]-lim(js,v,W[mp[{js,v}]])),js});
			}
			sr[v].erase(sr[v].begin(),it);
			z[v]+=hi;
		}
		for(int i=0;i<n;i++){
			for(int j=H[i];j>=0;j=Nxt[j]){
				if(!vis[j])e[tot]={i,To[j],inf},tot++;
			}
		}
		for(int i=0;i<n;i++)fa[i]=i,tr[i].clear();
		vis.reset();
		sort(e,e+m);
		for(int i=0;i<m;i++){
			if(find(e[i].u)!=find(e[i].v)){
				tr[e[i].u].emplace_back(fm(e[i].v,e[i].l));
				tr[e[i].v].emplace_back(fm(e[i].u,e[i].l));
				fa[find(e[i].u)]=find(e[i].v);
			}
		}
		rm[0][0]=inf,dfs(0);
		for(int i=1;i<Lg;i++){
			for(int j=0;j<n;j++){
				Fa[i][j]=Fa[i-1][Fa[i-1][j]];
				rm[i][j]=min(rm[i-1][j],rm[i-1][Fa[i-1][j]]);
			}
		}
		scanf("%d",&q);
		for(int i=0;i<q;i++){
			scanf("%d%d",&u,&v),u--,v--,pat=path(u,v);
			printf("%d\n",pat==inf?-1:pat+1);
		}
	}
	return 0;
}
```
