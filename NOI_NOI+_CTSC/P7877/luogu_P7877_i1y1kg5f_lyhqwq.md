# Solution

好题，被薄纱了。

由于一张牌只有一种，所以已经组成龙的若干张牌可以压缩为一张。经典套路建图，$i \to j$ 表示 $i$ 需要在 $j$ 之前移动，分为两种情况。

一种是 $i$ 上面的牌需要在 $i$ 前面移动，一种是 $i+1$ 上面的牌需要在 $i$ 前面移动，用类似拆点的套路进行建图可以做到 $O(n)$。

对于合法的情况，图一定是一个 DAG。我们跑拓扑，如果最后不存在环那么合法。移动步数的计算可以考虑 bfs，用 bitset 可以做到 $O(\frac{n^2}{\omega})$。

注意 $n$ 不能移动。

# Code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e4+5;
struct edge{
	int v,nxt;
}edge[N<<1];
int head[N],cnt;
int _;
int n,m,ans;
int fa[N],nxt[N],deg[N];
int posx[N],posy[N];
vector<int> vec[N];
queue<int> q;
bitset<N> f[N];
int find(int x){
	return x==fa[x]?x:fa[x]=find(fa[x]);
}
void addedge(int u,int v){
	edge[++cnt].v=v,edge[cnt].nxt=head[u],head[u]=cnt;
	deg[v]++;
}
int main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	scanf("%d",&_);
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++) fa[i]=i;
	for(int i=1,x,v;i<=m;i++){
		scanf("%d",&x);
		while(x--) scanf("%d",&v),vec[i].push_back(v);
		for(int j=0;j<vec[i].size();j++) posx[vec[i][j]]=i,posy[vec[i][j]]=j;
		for(int j=0;j<vec[i].size();j++){
			if(j&&vec[i][j]==vec[i][j-1]-1){
				fa[vec[i][j]]=vec[i][j-1];
				nxt[find(vec[i][j])]=j+1;
			}
			else nxt[vec[i][j]]=j+1;
		}
		if(!vec[i].size()) continue;
		int pre=vec[i][0];
		for(int j=nxt[vec[i][0]];j<vec[i].size();j=nxt[vec[i][j]]){
			addedge(vec[i][j],pre);
			pre=vec[i][j];
		}
	}
	for(int i=1;i<n;i++){
		if(fa[i]==i){
			if(posy[i+1]==vec[posx[i+1]].size()-1) continue;
			addedge(vec[posx[i+1]][posy[i+1]+1],i);
		}
	}
	for(int i=1;i<=n;i++) if(!deg[i]) q.push(i);
	while(!q.empty()){
		int u=q.front();
		q.pop(); 
		f[u][u]=1;
		if(u==n) continue;
		for(int i=head[u];i;i=edge[i].nxt){
			int v=edge[i].v;
			f[v]|=f[u];
			if(!(--deg[v])) q.push(v);
		}
	}
	int ok=1;
	for(int i=1;i<=n;i++) if(deg[i]) ok=0;
	if(!ok) puts("NO");
	else{
		for(int i=1;i<=n;i++) ans+=(fa[i]==i);
		puts("YES");
		printf("%d\n",ans-1);
	}
	for(int i=1;i<=n;i++){
		int u=find(i);
		if(u==n||deg[u]) puts("-1");
		else printf("%d\n",f[u].count());
	}
	return 0;
}

```
