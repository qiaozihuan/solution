**题意**

这道题题意确实比较晦涩。

有 $s$ 个盒子，每个盒子有 $n$ 个元件，在这些元件中有 $m$ 个元件是输出元。这些盒子按照一定的规则（具体见题面）产生 01 串。若盒子 $i$ 产生的所有串盒子 $j$ 都能产生，则称 $j$ 为 $i$ 的升级。求最长的升级序列。

**思路**

图论题。先判断两个宝盒间是否有升级关系，若有，连一条单向边。以此建立一个有向图，这道题就变成了求图的最长链。求最长链用 Tarjan 缩点再 dfs 或者 Floyd 最长路皆可，这里采用 Tarjan 缩点的方法。

首先判断两点之间是否有升级关系。

设两宝盒分别为 $a$ 与 $b$，显然保证两个盒子产生的字符串相同，每次必须加上相同的字符，即 $0$ 或 $1$。若 $a$ 在某个元件输出了字符串，而 $b$ 没有，显然 $b$ 并非 $a$ 的升级。用深搜实现。

```cpp
void check(int x,int y,int posx,int posy){
	if(!a[x].out[posx]&&a[y].out[posy]){flg=false;return;}
	if(vis[posx][posy])return;
	vis[posx][posy]=true;
	check(x,y,a[x].mac[posx][0],a[y].mac[posy][0]);
	check(x,y,a[x].mac[posx][1],a[y].mac[posy][1]);
}
```

接着根据求出的升级关系建图。

```cpp
for(int i=1;i<=s;i++)
	for(int j=1;j<=s;j++){
		if(i==j)continue;
		memset(vis,false,sizeof(vis));
		flg=true;
		check(i,j,1,1);
		if(flg)add(i,j);
	}
```

建图后，跑一遍 Tarjan 缩点。如果还不了解缩点的相关知识，可以去做一做有关的模板题，如 [P3387](https://www.luogu.com.cn/problem/P3387)。

```cpp
void tarjan(int id){
	low[id]=dfn[id]=++num;
	ins[id]=true;st.push(id);
	for(int i=head[id];i;i=graph[i].next){
		int to=graph[i].to;
		if(!dfn[to]){
			tarjan(to);
			low[id]=min(low[id],low[to]);
		}else if(ins[to])low[id]=min(low[id],dfn[to]);
	}
	if(dfn[id]==low[id]){
		int t=0;idxtot++;
		while(t!=id){
			t=st.top();st.pop();
			ins[t]=false;
			bui[t]=idxtot;
			gtot[idxtot]++;
		}
	}
}
```

接着是搜索最长链。这里采用深搜解决。从每一个节点开始遍历，将该节点作为最长链的链顶，一步一步搜下去就可以了。

```cpp
int dfs(int id){
	if(ans[id])return ans[id];
	ans[id]=gtot[id];
	for(int i=head2[id];i;i=graph2[i].next){
		int to=graph2[i].to;
		ans[id]=max(ans[id],gtot[id]+dfs(to));
	}
	return ans[id];
}
```

个人感觉本题的难点在于判断两个盒子的升级关系这一步，这一步解决了，下面的步骤基本上套模板就可以实现了。

**code**

```cpp
#include<bits/stdc++.h>
#define MAXN 55
#define MAXS 105
#define MAXM 1000005
using namespace std;
struct magic_machine{
	bool out[MAXN];
	int mac[MAXN][2];
}; 
struct node{
	int to,next,from;
};
magic_machine a[MAXS];
int s,n,m;
node graph[MAXM],graph2[MAXM];
int head[MAXS],idx,head2[MAXS],idx2;
bool vis[MAXN][MAXN],flg=true;
int low[MAXS],dfn[MAXS],ins[MAXS],num,gtot[MAXS],bui[MAXS],idxtot;
stack<int>st;
int ans[MAXS];
void add(int u,int v){
	graph[++idx].to=v;
	graph[idx].from=u;
	graph[idx].next=head[u];
	head[u]=idx;
}
void add2(int u,int v){
	if(u==v)return;
	graph2[++idx2].to=v;
	graph2[idx2].from=u;
	graph2[idx2].next=head2[u];
	head2[u]=idx2;
}
void check(int x,int y,int posx,int posy){
	if(!a[x].out[posx]&&a[y].out[posy]){flg=false;return;}
	if(vis[posx][posy])return;
	vis[posx][posy]=true;
	check(x,y,a[x].mac[posx][0],a[y].mac[posy][0]);
	check(x,y,a[x].mac[posx][1],a[y].mac[posy][1]);
}
void tarjan(int id){
	low[id]=dfn[id]=++num;
	ins[id]=true;st.push(id);
	for(int i=head[id];i;i=graph[i].next){
		int to=graph[i].to;
		if(!dfn[to]){
			tarjan(to);
			low[id]=min(low[id],low[to]);
		}else if(ins[to])low[id]=min(low[id],dfn[to]);
	}
	if(dfn[id]==low[id]){
		int t=0;idxtot++;
		while(t!=id){
			t=st.top();st.pop();
			ins[t]=false;
			bui[t]=idxtot;
			gtot[idxtot]++;
		}
	}
}
int dfs(int id){
	if(ans[id])return ans[id];
	ans[id]=gtot[id];
	for(int i=head2[id];i;i=graph2[i].next){
		int to=graph2[i].to;
		ans[id]=max(ans[id],gtot[id]+dfs(to));
	}
	return ans[id];
}

int main(){
	ios::sync_with_stdio(NULL);
	cin.tie(NULL);cout.tie(NULL);
	cin>>s;
	for(int i=1;i<=s;i++){
		cin>>n>>m;
		for(int j=1,tmp;j<=m;j++)cin>>tmp,a[i].out[++tmp]=true;
		for(int j=1,p1,p2;j<=n;j++){
			cin>>p1>>p2;
			a[i].mac[j][0]=++p1;a[i].mac[j][1]=++p2;
		}
	}
	for(int i=1;i<=s;i++)
		for(int j=1;j<=s;j++){
			if(i==j)continue;
			memset(vis,false,sizeof(vis));
			flg=true;
			check(i,j,1,1);
			if(flg)add(i,j);
		}
	for(int i=1;i<=s;i++)
		if(!dfn[i])tarjan(i);
	for(int i=1;i<=idx;i++)
		add2(bui[graph[i].from],bui[graph[i].to]);
	int maxn=-1;
	for(int i=1;i<=idxtot;i++)maxn=max(maxn,dfs(i));
	cout<<maxn;
	return 0; 
}
```
