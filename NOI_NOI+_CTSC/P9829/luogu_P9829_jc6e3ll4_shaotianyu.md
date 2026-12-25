### 题意

给定一个 $n$ 个点 $m$ 条边的无向图，每个点上有一个颜色，颜色只有两种。每一次移动只能走异色边（连接两点颜色不同的边），且每次离开一个点时，其颜色反转。问从 $0$ 开始是否存在一种走法，能无限走下去。

### 分析

以下对所有节点编号都加了 $1$。

要想能无限走下去，必然要存在着一个环。这个环需要：长度为奇数、只存在一条同色边，且从 $1$ 开始能只走异色边走到这条同色边的一个顶点。

既然如此，不妨先考虑只包含异色边的原图 $G$ 一个子图，记为 $G'$。

对于一条同色边 $(u,v)$，考虑它是答案经过的那条同色边，则必然在 $G'$ 上存在着一条 $1 \to u \to v$ 或 $1\to v\to u$ 的路径。

于是，想到对 $G'$ 建圆方树，定 $1$ 为根。

枚举所有同色边 $(u,v)$，如果 $u$ 所连接的方点 $u'$ 和 $v$ 所连接的方点 $v'$ 存在父子关系，那么 $(u,v)$ 就是合法的。只要有一对 $(u,v)$ 合法，则答案就是 `yes`。

注意，图不一定连通，建完圆方树之后只跑以 $1$ 为根的子树。如果一对 $(u,v)$ 里有没跑到的点，那肯定不合法。

### 代码

```cpp
#include <bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(b);i++)
#define per(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int N=4e5+10;

int T,n,m,cnt,timer,tot,Q;
int dfn[N],low[N],dep[N],f[N][24];
char c[N];
stack<int> s;
vector <int> g[N],t[N];
vector <pair<int,int> > e;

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
					t[cnt].push_back(x),t[x].push_back(cnt);
					s.pop();
				}
				t[cnt].push_back(u),t[u].push_back(cnt);
			}
		}
		else low[u]=min(low[u],dfn[v]);
	}
}

void dfs(int u,int fa){
	f[u][0]=fa;dep[u]=dep[fa]+1;
	rep(i,1,20) f[u][i]=f[f[u][i-1]][i-1];
	for(auto v:t[u]){
		if(v==fa) continue;
		dfs(v,u);
	}
}

int LCA(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	int delta=dep[x]-dep[y];
	rep(i,0,20) if(delta>>i&1) x=f[x][i];
	if(x==y) return x;
	per(i,20,0){
		if(f[x][i]!=f[y][i]){
			x=f[x][i];
			y=f[y][i];
		}
	}
	return f[x][0];
}

int main(){
	cin>>T;
	while(T--){
		scanf("%d%d",&n,&m);
		cnt=n;timer=0;tot=0;
		rep(i,1,n) cin>>c[i];
		rep(i,1,m){
			int u,v;
			scanf("%d%d",&u,&v);u++,v++;
			if(c[u]==c[v]) e.push_back({u,v});
			else g[u].push_back(v),g[v].push_back(u);
		}
		tarjan(1);
		dfs(1,0);
		bool flag=0;
		for(auto pr:e){
			int u=pr.first,v=pr.second;
			if(!dfn[u]||!dfn[v]) continue;
			u=f[u][0];v=f[v][0];
			int lca=LCA(u,v);
			if(lca==u||lca==v){
				flag=1;
				break;
			}
		} 
		if(flag) printf("yes\n");
		else printf("no\n");	
		rep(i,0,cnt) dfn[i]=low[i]=dep[i]=0,g[i].clear(),t[i].clear();
		while(!s.empty()) s.pop();e.clear();
	}
	return 0;
}
```
