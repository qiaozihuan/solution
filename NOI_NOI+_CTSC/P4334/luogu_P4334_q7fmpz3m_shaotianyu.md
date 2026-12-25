### 题意

对一个简单无向连通图做 $q$ 次询问，每次问两个点 $s,t$ 和一个点 $u$ 或一条边 $(u,v)$，删掉所问点或边后会不会使 $s,t$ 不连通。


### 解答

直接做并不好做，因为原图是无向图，图上路径不唯一，无法直接 LCA 快速判定必经点 / 必经边；边双缩树只能处理割边，不能处理割点（必经点），两套询问没法统一在一棵树上解决。

再考虑到必经问题一直是圆方树所解决的经典问题，于是我们先对原图建圆方树。

首先看点的询问，判断 $u$ 是否是 $s$ 到 $t$ 路径上的必经点，由于这三个点都是原图上的点，即圆点，在圆方树上只需判断 $u$ 是否在 $s$ 到 $t$ 的简单路径上。

而由树的性质，我们有：若 $\operatorname{dis}(i,j)+\operatorname{dis}(j,k)=\operatorname{dis}(i,k)$，则 $j$ 在 $i$ 到 $k$ 的简单路径上，其中 $\operatorname{dis}(i,j)$ 是圆方树上 $i$ 到 $j$ 的简单路径长度。这个很好判断，只要预处理出深度，计算一下 LCA 即可。

再看边的询问。只有 $(u,v)$ 是原图上的割边，才有可能出现删掉它之后存在点不连通，于是我们可以预处理出原图的割边，如果 $(u,v)$ 不是割边，直接判 `yes`。反之，若 $(u,v)$ 是 $s$ 到 $t$ 的必经边，那么 $u$ 和 $v$ 必然是必经点。判断是否是必经点就是点的询问在做的事情。

于是这题就做完了，注意圆方树空间开 $2$ 倍。

### 代码

```cpp
#include <bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(b);i++)
#define per(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int N=2e5+10;

int n,m,c,cnt,timer,tot,Q;
int dfn[N],low[N],ans[N],dep[N],f[N][20];
stack<int> s;
vector <int> g[N],t[N];
set <pair<int,int> > cut;

void tarjan(int u){
	low[u]=dfn[u]=++timer;
	s.push(u);
	for(auto v:g[u]){
		if(!dfn[v]){
			tarjan(v);
			low[u]=min(low[u],low[v]);
			if(low[v]==dfn[u]){
				cnt++;
				int x=0;
				while(x!=v){
					x=s.top();
					t[cnt].push_back(x);
					t[x].push_back(cnt);
					s.pop();
				}
				t[cnt].push_back(u);
				t[u].push_back(cnt);
			}
		}
		else low[u]=min(low[u],dfn[v]);
	}
}

void dfs1(int u,int fa){
	f[u][0]=fa;dep[u]=dep[fa]+1;
	rep(i,1,19) f[u][i]=f[f[u][i-1]][i-1];
	for(auto v:t[u]){
		if(v==fa) continue;
		dfs1(v,u);
	}
}

int LCA(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	int delta=dep[x]-dep[y];
	rep(i,0,19) if(delta>>i&1) x=f[x][i];
	if(x==y) return x;
	per(i,19,0){
		if(f[x][i]!=f[y][i]){
			x=f[x][i];
			y=f[y][i];
		}
	}
	return f[x][0];
}

int dis(int x,int y){
	return dep[x]+dep[y]-2*dep[LCA(x,y)];
}

int chk(int s,int e,int u){
	return (dis(s,u)+dis(u,e)==dis(s,e));
}

void dfs2(int u,int f){
	dfn[u]=low[u]=++tot;
	for(auto v:g[u]){
		if(v==f) continue;
		if(!dfn[v]){
			dfs2(v,u);
			if(low[v]>dfn[u]) cut.insert(make_pair(u,v)),cut.insert(make_pair(v,u));
			low[u]=min(low[u],low[v]);
		}
		else low[u]=min(low[u],dfn[v]);
	}
}

int main(){
	cin>>n>>m;
	cnt=n;
	rep(i,1,m){
		int u,v;
		cin>>u>>v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	tarjan(1);
	dfs1(1,0);
	memset(dfn,0,sizeof(dfn));
	memset(low,0,sizeof(low));
	dfs2(1,0);
	cin>>Q;
	rep(i,1,Q){
		int op,s,t,u,v;
		cin>>op;
		if(op==1){
			cin>>s>>t>>u>>v;
			if(cut.find(make_pair(u,v))!=cut.end()){
				if(chk(s,u,v)&&chk(t,v,u)||chk(s,v,u)&&chk(t,u,v)) cout<<"no\n";
				else cout<<"yes\n";
			}
			else cout<<"yes\n";
		}
		else{
			cin>>s>>t>>u;
			if(chk(s,t,u)) cout<<"no\n";
			else cout<<"yes\n";
		}
	}
	return 0;
}
```
