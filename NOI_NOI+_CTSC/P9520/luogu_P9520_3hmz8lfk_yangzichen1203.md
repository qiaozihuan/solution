倍增优化建图。

发现如果 $x$ 的终点在 $y$ 的路径上，那么 $y$ 就要比 $x$ 先走；如果 $x$ 的起点在 $y$ 的路径上，那么 $y$ 就要比 $x$ 后走。

我们把每个人连上有向边，然后拓扑排序，如果有环，就无解，否则一定有解。（证明见楼上）

然后我们套一个倍增优化建图就过了。

时间复杂度：$O(m\log n)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;i++)
#define dFor(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
#define MAXN 120005
int n,m,u[MAXN],v[MAXN],s[MAXN],t[MAXN];
vector<int> e[MAXN];
int fa[MAXN][17],dep[MAXN];
void dfs(int u,int f){
	fa[u][0]=f;dep[u]=dep[f]+1;
	For(i,1,16){
		fa[u][i]=fa[fa[u][i-1]][i-1];
	}
	for(int v:e[u]){
		if(v!=f){
			dfs(v,u);
		}
	}
}
vector<int> g[MAXN*35];
inline int id(int i,int j,bool op){
	if(op==0) return n+(i-1)*17+j+1;
	else return n*18+(i-1)*17+j+1;
}
void init(){
	For(i,1,n){
		if(s[i]){
			g[id(i,0,0)].push_back(s[i]);
		}
		if(t[i]){
			g[t[i]].push_back(id(i,0,1));
		}
	}
	For(j,1,16){
		For(i,1,n){
			g[id(i,j,0)].push_back(id(i,j-1,0));
			g[id(i,j-1,1)].push_back(id(i,j,1));
			if(fa[i][j-1]){
				g[id(i,j,0)].push_back(id(fa[i][j-1],j-1,0));
				g[id(fa[i][j-1],j-1,1)].push_back(id(i,j,1));
			}
		}
	}
}
int LCA(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	dFor(i,16,0){
		if(dep[fa[x][i]]>=dep[y]){
			x=fa[x][i];
		}
	}
	if(x==y) return x;
	dFor(i,16,0){
		if(fa[x][i]!=fa[y][i]){
			x=fa[x][i];
			y=fa[y][i];
		}
	}
	return fa[x][0];
}
vector<int> p;
void add(int x,int y,bool op){
	dFor(i,16,0){
		if(dep[fa[x][i]]>=dep[y]){
			p.push_back(id(x,i,op));
			x=fa[x][i];
		}
	}
}
void calc(int x,int y,bool op){
	int l=LCA(x,y);
	if(op==1){
		add(x,l,op);
		add(fa[y][0],l,op);
		if(y!=l){
			p.push_back(id(l,0,op));
		}
	}else{
		add(fa[x][0],l,op);
		add(y,l,op);
		if(x!=l){
			p.push_back(id(l,0,op));
		}
	}
}
int d[MAXN*35];
bool check(){
	For(u,1,n*35){
		for(int v:g[u]){
			d[v]++;
		}
	}
	queue<int> q;
	For(u,1,n*35){
		if(d[u]==0){
			q.push(u);
		}
	}
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int v:g[u]){
			d[v]--;
			if(d[v]==0){
				q.push(v);
			}
		}
	}
	bool ans=1;
	For(u,1,n*35){
		if(d[u]!=0){
			ans=0;
			break;
		}
	}
	memset(d,0,sizeof(d));
	return ans;
}
void work(){
	cin>>n;
	For(i,1,n-1){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	cin>>m;
	dfs(1,0);
	For(i,1,m){
		cin>>u[i]>>v[i];
		s[u[i]]=i;t[v[i]]=i;
	}
	init();
	For(i,1,m){
		calc(u[i],v[i],0);
		for(int x:p){
			g[i].push_back(x);
		}
		p.clear();
		calc(u[i],v[i],1);
		for(int x:p){
			g[x].push_back(i);
		}
		p.clear();
	}
	if(check()) cout<<"Yes"<<endl;
	else cout<<"No"<<endl;
	memset(s,0,sizeof(s));
	memset(t,0,sizeof(t));
	For(i,1,n){
		e[i].clear();
	}
	For(i,1,n*35){
		g[i].clear();
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int T;
	cin>>T;
	while(T--){
		work();
	}
	return 0;
}
```
:::
