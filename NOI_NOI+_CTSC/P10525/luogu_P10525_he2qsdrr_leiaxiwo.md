# 题解：P10525 [XJTUPC2024] 图上操作
[传送门](https://www.luogu.com.cn/problem/P10525)
### 题意分析
较难题，调试时间长。

瓶颈路的定义很有意思：
>所有从点 $1$ 到点 $i$ 的有向路径中，最小边权的**最大值**。
>
>特殊的，若 $i$ 不能从 $1$ 出发到达，则其瓶颈路权值为 $0$。

翻译一下，给两个点，这两个点之间有多条路可以抵达，在不走多余的路的前提下，选择两个点之间最长的那条路。

![](https://cdn.luogu.com.cn/upload/image_hosting/qwf12p96.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

如图（正常来说是有向图，这里画假了但是不影响），点 $1 \to 2$ 有两条路，$1 \to 2$ 或者 $1 \to 4 \to 2$，显然它的瓶颈路长度为 $2 + 2 =4$，因为 $1 \to 4 \to 2$ 是在不走多余的路的前提下两个点之间最长的那条路。

这个图留给大家把玩一下，我们继续。

先考虑没有修改的情况，我们通过控制加边数量来对这题分而治之。

[苏联小渣](https://www.luogu.com.cn/article/zmy50hi8)的做法很优，这里参考了她的做法。

按照权值从大到小排序，倒序加边，每次加一个权值为 $v$ 的边就从这条边的起始点开始遍历未被遍历过的点，后此时遍历到的点的答案就是 $v$。

考虑有修改的情况，发现权值都很小，这启示我们针对每一个值做。

对于每个值 $v$，维护当前只保留 $\ge v$ 的边形成的子图 $G_v$，同时维护每个图中点到 $1$ 的可达情况。

那么一个点 $x$ 目前的答案，就是一个最大的 $v$，使得在 $G_v$ 中 $x$ 是从 $1$ 可达的。

把操作离线然后倒过来，就变成了加边。和不修改的情况很类似。对这些图暴力做即可。

估算时间复杂度 $O(nd_i)$。感兴趣的可以去看看她的证明，这里存疑，但是可过。

### 参考代码
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,Q,ans;
int pw[500005],maxx[500005];
int dx[500005],dy[500005];
int answer[500005];
bool vis[505][500005];
const int mod=998244353;
inline int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=(x<<3)+(x<<1)+ch-'0';ch=getchar();}
    return x*f;
}
struct G{
	int tot,head[200005];
	struct node{
		int u,v,next;
	}ed[200005];
	void add(int u,int v){
		ed[++tot].v=v;
		ed[tot].next=head[u];
		head[u]=tot;
		return ;
	}
}liver_Graph[105];
struct edge{
	int u,v,val;
}e[500005];
inline void dfs(int id,int x){
	vis[id][x]=1;
	if(id>maxx[x]&&x!=1){
		ans=(ans-1ll*pw[x]*maxx[x]%mod+mod)%mod;
		ans=(ans+1ll*pw[x]*id%mod+mod)%mod;
		maxx[x]=id;
	}
	for(int i=liver_Graph[id].head[x];i;i=liver_Graph[id].ed[i].next){
		int v=liver_Graph[id].ed[i].v;
		if(vis[id][v]){
			continue;
		}
		dfs(id,v);
	}
	return ;
}
signed main(){
	pw[0]=1;
	n=read(),m=read(),Q=read();
	for(int i=1;i<=n;i++){
		pw[i]=2ll*pw[i-1]%mod;
	}
	for(int i=1;i<=m;i++){
		e[i].u=read();
        e[i].v=read();
        e[i].val=read();
	}
	for(int i=1;i<=Q;i++){
		dx[i]=read();
		dy[i]=read();
		e[dx[i]].val-=dy[i];
	}
	for(int i=1;i<=m;i++){
		for(int j=1;j<=e[i].val;j++){
			liver_Graph[j].add(e[i].u,e[i].v);
		}
	}
	for(int i=1;i<=100;i++){
		dfs(i,1);
	}
	for(int i=Q;i>=1;i--){
		answer[i]=ans;
		for(int j=e[dx[i]].val+1;j<=e[dx[i]].val+dy[i];j++){
			liver_Graph[j].add(e[dx[i]].u,e[dx[i]].v);
			if(vis[j][e[dx[i]].u]){
				dfs(j,e[dx[i]].u);
			}
		}
		e[dx[i]].val+=dy[i];
	}
	for(int i=1;i<=Q;i++){
		printf("%d\n",answer[i]);
	}
	return 0;
}
```
