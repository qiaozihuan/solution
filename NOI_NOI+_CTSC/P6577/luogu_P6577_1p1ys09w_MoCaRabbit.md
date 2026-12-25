摘自本作者的[网络流与二分图详解](https://www.luogu.com.cn/article/kw6klidj)。

# KM 算法

[正片开始](https://www.luogu.com.cn/problem/P6577)。

想用正常的费用流跑的人可以洗洗睡了，过不去。

KM 算法可以解决在有**完备匹配**下的二分图带权匹配。

完备匹配是二分图左右都是 $n$ 个点且最大匹配为 $n$ 个点的匹配。

我这里以编号 $1$ 到 $n$ 的为左部点，$n+1$ 到 $2n$ 为右部点。

## 顶点标记值

简称顶标 $l$，一个点的顶标满足对于所有边 $l_x+l_y\ge w(x,y)$。

## 相等子图

所有 $l_x+l_y=w(x,y)$ 的边所构成的子图。

定理：如果相等子图存在原图的完备匹配，那么这个完备匹配就是二分图带权最大匹配。

此完备匹配的权值和为 $\sum_{i=1}^{2n} l_i$。

因为 $l_x+l_y\ge w(x,y)$，所以这一定最优。

## 交错树

在匈牙利算法中，从一个节点寻找然后匹配失败所遍历的树被称为交错树。

交错树一定是匹配边和非匹配边交错的，故得名。

~~大杂居，小聚居，交错居住。（bushi~~

## KM 算法流程

假设最开始左部点的 $l$ 为与它相连的边的权值最大值，右部点 $l$ 为 $0$。

就是尝试不断扩大相等子图。

先看一下普通的匈牙利算法流程，是每个点挨个遍历，然后用 `dfs` 判断是否能配。

我们的配对的过程中尝试去修改顶标。

尝试将交错树上所有左部点的顶标减去一个值 $\Delta$，右部点加上 $\Delta$。

对于一条匹配边，按照上面的方法修改，它绝对还是一个在相等子图里的边。

对于一条非匹配边，它的左部点如果减少 $\Delta$，那么右部点可能不增加 $\Delta$，而右部点 增加 $\Delta$，左部点必须减少 $\Delta$（因为交错树是由左部点访问的匈牙利算法弄出来的）。

于是所有非匹配边 $l_x+l_y$ 一定减少，所以说相等子图大小增加。

$\Delta$ 可以在所有 $i$ 在交错树里，$j$ 不在交错树里的边 $(i,j)$ 的 $l_i+l_j-w(i,j)$ 最小值作为 $\Delta$。

这样就可以完美达成条件。

于是时间复杂度就是 $O(n^2m)$ 的了。

接着，一个优化，就是之前遍历过的交错树可以不遍历（遍历相等子图里的没用），于是加上这个时间复杂度 $O(n^3)$ 的，可以过题。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,e;
int head[1010],to[250010],val[250010],nxt[250010],tot;
inline void add(int u,int v,int w){
	to[++tot]=v,val[tot]=w;
	nxt[tot]=head[u];
	head[u]=tot;
}
int mat[1010];
bool vis[1010];
int l[1010],upd[1010],fa[1010];
inline bool dfs(int x,int f){
	vis[x]=1;
	for(int i=head[x];i;i=nxt[i])
		if(!vis[to[i]]){
			if(l[x]+l[to[i]]==val[i]){
				vis[to[i]]=1,fa[to[i]]=f;
				if(!mat[to[i]] || dfs(mat[to[i]],to[i])){
					mat[to[i]]=x;
					return 1;
				}
			}
			else if(upd[to[i]]>l[x]+l[to[i]]-val[i]) upd[to[i]]=l[x]+l[to[i]]-val[i],fa[to[i]]=f;
		}
	return 0;
}
inline int KM(){
	for(int i=1;i<=n;i++){
		l[i]=-1e15,l[i+n]=0;
		for(int j=head[i];j;j=nxt[j]) l[i]=max(l[i],val[j]);
	}
	for(int i=1;i<=n;i++){
		memset(vis,0,sizeof vis);
		memset(fa,0,sizeof fa);
		memset(upd,0x3f,sizeof upd);
		int p=0;mat[0]=i;
		while(mat[p]){
			int del=1e18;
			if(dfs(mat[p],p)) break;
			for(int j=n+1;j<=2*n;j++) if(!vis[j] && upd[j]<del) del=upd[j],p=j;
			for(int j=1;j<=n;j++) if(vis[j]) l[j]-=del;
			for(int j=n+1;j<=2*n;j++) if(vis[j]) l[j]+=del;else upd[j]-=del;
			vis[p]=1;
		}
		while(p){
			mat[p]=mat[fa[p]];
			p=fa[p];
		}
	}
	int ans=0;
	for(int i=n+1;i<=2*n;i++) for(int j=head[mat[i]];j;j=nxt[j]) if(to[j]==i) ans+=val[j];
	return ans;
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
	cin>>n>>e;
	for(int i=1;i<=e;i++){
		int u,v,w;
		cin>>u>>v>>w;
		add(u,v+n,w);
	}
	cout<<KM()<<"\n";
	for(int i=1;i<=n;i++) cout<<mat[n+i]<<" ";
	return 0;
}
```
