被诈骗了。

补充一下另外一篇题解没有涉及的一些细节。

### 题目大意

给定一个 $n\times m$ 的矩形 $a$，表示俯视图下每个位置有几个小方块，要求从中拿走 $k$ 个小方块，并重新排列剩余的小方块，使得改变后的左视图、正视图、俯视图不变，求最大的 $k$。

$1\leq n,m \leq 100,0\leq a_{i,j} \leq 10^9$。

### 题目分析

首先想视图的性质，我们至少要先钦定每个原本有小方块的位置至少有一个，所以先将全体有值的都减去 $1$，再考虑后面的操作。

此时若想满足视图，只需要对应行列的最大值和之前相同即可，所以我们先求出行列最大值，我们称第 $i$ 行的最大值为 $mx1_i$，第 $j$ 列最大值为 $mx2_j$。

首先此时对于每一行每一列分别填上一个对应最大值的小方块柱即可，但是此时有什么问题呢？如果只求 $mx1,mx2$ 的和作为所需要的方块，那么既有可能比原本的方块数多，也有可能存在更优做法。

这种情况出现是因为存在一个坐标 $(i,j)$ 使得他既是 $mx1_i$ 又是 $mx2_j$，所以算重了，显然可以将这种情况的两柱合并起来变得更优。

什么时候可以合并呢？首先第 $i$ 行第 $j$ 列的最大值要相同，其次 $(i,j)$ 这个位置要有值，才能够匹配，此时问题就变成了满足条件的行列能够匹配，问匹配的最大值，因为行只会连列，所以就是一个二分图，直接求二分图最大匹配即可，使用网络流解决。

虽然每个行只能匹配一列，但是由于流量相同，所以一定会满流，也就是坐不点唯一对应一个右部点。

跑出来的最大流就是多算的方块个数。

### Code

```cpp
#include <iostream>
#include <algorithm>
#include <cstdio>
#include <cstring>
#include <cmath>
#include <queue>
#define int long long
using namespace std;
int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
const int N = 1e4+5;
int mp[105][105],n,m;
int S,T,inf = 1e18;
int head[N],tote=1;
struct aa{
	int nxt,to,val;
}edge[N*20]; 
void link(int u,int v,int w){
	edge[++tote] = (aa){head[u],v,w};head[u] = tote;
	edge[++tote] = (aa){head[v],u,0};head[v] = tote;
}
int dep[N];
queue<int>q;
bool bfs(){
	q.push(S);
	memset(dep,0,sizeof(dep));
	dep[S] = 1;
	while(!q.empty()){
		int u = q.front();
		q.pop();
		for(int i=head[u];i;i=edge[i].nxt){
			int now = edge[i].to;
			if(!dep[now]&&edge[i].val){
				dep[now] = dep[u]+1;
				q.push(now);
			}
		}
	}
	return dep[T];
}
int dfs(int u,int f){
	if(u==T){
		return f;	
	} 
	int used = 0;
	for(int i=head[u];i&&f;i=edge[i].nxt){
		int now = edge[i].to;
		if(dep[now]==dep[u]+1&&edge[i].val){
			int w = dfs(now,min(f,edge[i].val));
			f-=w;used+=w;
			edge[i].val-=w;edge[i^1].val+=w;
		}
	}
	if(!used){
		dep[u] = 0;
	}
	return used;
}
int flow;
void dinic(){
	flow = 0;
	while(bfs()){
		flow+=dfs(S,inf);
	}
}
int mx1[N],mx2[N];
signed main(){
	n = read();m = read();
	int res = 0;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			mp[i][j] = read();
			res+=max(0ll,mp[i][j]-1);
			mx1[i] = max(mx1[i],mp[i][j]-1);
			mx2[j] = max(mx2[j],mp[i][j]-1);
		}
	}
	S = 0;T = n+m+1;
	for(int i=1;i<=n;i++){
		res-=mx1[i];
		link(S,i,mx1[i]);
	}
	for(int i=1;i<=m;i++){
		res-=mx2[i];
		link(i+n,T,mx2[i]);
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(mx1[i]==mx2[j]&&mp[i][j]){
				link(i,j+n,inf);
			}
		}
	}
	dinic();
	cout<<res+flow<<"\n";
	return 0;
}

```
