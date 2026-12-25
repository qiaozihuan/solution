难道我真是啥必？

把环看作点，再把两个环之间公共点单独拿出来，容易发现这玩意就是点双连通分量，直接建圆方树。

考虑圆方树上 dp。

类似于树上 dp，我们设 $f_{x,0/1}$ 表示 $x$ 这个点选/不选（对于圆点）。

对于方点，不妨设置成其父亲节点选/不选时，其子树的贡献最值。

因为是仙人掌，保证了一定是圆方相连。

因此对于圆点而言，容易有更新 $f_{x,op}=\sum f_{v,op}$。

考虑如何得到方点的 $f_{x,0/1}$。

其实可以把方点周围的点排成一行，按照环上顺序依次重编号为 $1\sim m$，此外还有一个父亲节点 $p$。

假设 $p$ 不选，那么 $1\sim m$ 就进行一个普通的 dp 就可以了，如下：

$$dp_{i,0}=\max(dp_{i-1,0},dp_{i-1,1})+f_{i,0}$$

$$dp_{i,1}=dp_{i-1,0}+f_{i,1}$$

取 $\max(dp_{m,0},dp_{m,1})$。

如果 $p$ 被选，则钦定 $dp_{1,1}$ 为 $-\inf$，然后再跑一次，取 $dp_{m,0}$。

跑完两次之后就能得到 $f_{x,0/1}$ 了。

注意图可能不连通，对于每个连通块都需要这么跑。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m;
int id;
struct node{
	int nex,to;
}e[1000005];
int tot;
int he[1000005];
inline void add(int x,int y){
	e[++tot].nex=he[x];
	e[tot].to=y;
	he[x]=tot;
	return;
}
int dfn[1000005];
int low[1000005];
int  Id;
int ans;
stack<int>st;

vector<int>vec[1000005];
vector<int>g[1000005];
int h[500005][2];
inline void Tarjan(int x){
	dfn[x]=low[x]=++Id;
	st.push(x);
	for (int i=he[x];i;i=e[i].nex){
		int v=e[i].to;
		if (!dfn[v]){
			Tarjan(v);
			low[x]=min(low[x],low[v]);
			if (low[v]==dfn[x]){
				id++;
				int y;
				do{
					y=st.top();
					st.pop();
					vec[id].push_back(y);
					g[y].push_back(id);
					g[id].push_back(y);
				}while (y!=v);
				g[id].push_back(x);
				g[x].push_back(id);
			}
		}
		else{
			low[x]=min(low[x],dfn[v]);
		}
	} 
	return;
}

int f[500005][2];


inline void dfs(int x,int fa){
	if (x<=n){
		f[x][1]=1;
		f[x][0]=0;
	}
	
	for (int i=0;i<g[x].size();i++){
		int v=g[x][i];
		if (v==fa){
			continue;
		}
		dfs(v,x);
		if (x<=n){
			f[x][1]+=f[v][1];
			f[x][0]+=f[v][0];
		}
	}
	if (x<=n){
		return;
	}
	for(int i=0;i<vec[x].size();i++){
		int v=vec[x][i];
		if(i){
			h[i][1]=h[i-1][0]+f[v][1];
			h[i][0]=max(h[i-1][1],h[i-1][0])+f[v][0]; 
		}
		else{
			h[i][1]=f[v][1];
			h[i][0]=f[v][0];
		}
	}
	f[x][0]=max(h[vec[x].size()-1][0],h[vec[x].size()-1][1]);
	h[0][1]=-1e9;
	for(int i=1;i<vec[x].size();i++){
		int v=vec[x][i];
		h[i][1]=h[i-1][0]+f[v][1];
		h[i][0]=max(h[i-1][1],h[i-1][0])+f[v][0]; 
	}
	f[x][1]=h[vec[x].size()-1][0];
	return;
}


signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	id=n;
	for (int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		add(x,y);
		add(y,x);
	}
	for (int i=1;i<=n;i++){
		if (!dfn[i]){
			while (st.size()){
				st.pop();
			}
			Tarjan(i);
			dfs(i,0);
			ans+=max(f[i][0],f[i][1]);
		}
	}
	cout<<ans;
	
	return 0;
} 
```
