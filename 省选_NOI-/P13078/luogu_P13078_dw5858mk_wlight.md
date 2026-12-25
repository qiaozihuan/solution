思路基本参考楼上 [@Shimarin1001](https://www.luogu.com.cn/user/1417178) 的 [题解](https://www.luogu.com.cn/article/klj5xhdt)：首先观察题意发现我们只需要按照顺序枚举边，并给边赋值即可。本文主要分享仅基于并查集的树链染色方式。  

我们发现，对树边的赋值基于它所在的与非树边构成的环的编号，换句话说就是，我们要确定一条标记过的树边的权值，必须要先知道它被哪条非树边所标记。  

由于每条树边只能被一条非树边所标记，因此，本题就转化为了对树链染色，下面分享仅基于并查集的树链染色方式。  

首先我们研究一维数轴上的染色问题，对于
[P1840](https://www.luogu.com.cn/problem/P1840) 此题而言，我们定义 $f_i$ 表示为点 $i$ 左/右边最近的黑点，在染色时，我们只要从左/右开始遍历需要染色的区间，并在每次染色前用并查集往右/左跳一步，就能做到接近 $O(N)$ 的时间复杂度。  

归纳一维数轴上染色问题并查集做法的条件：  
1. 染色区间需要具有连续性
2. 需要判断并查集跳跃后是否超出区间

  于是再看回来树链染色问题，对于点 $u$ 和点 $v$ 而言，点 $u$ 和点 $v$ 之间的路径满足连续性，由于树上每个点（除根以外）入度都为 $1$，我们可以用点的编号代指这个点与它父亲直接的边；再考虑第二个条件：假使我们**定义 $f_i$ 表示点 $i$ 上边最近的没染过色的点**，那么我们可以通过每次使深度较大的点向上跳跃，就会有两个点跳到同一个染过色的区间，所以只需要判断点 $u$ 能跳到的地方是不是与 $v$ 能跳到的地方相同就可以判断并查集跳跃后是否超出 $\text{LCA}$ 的高度，这样一来，我们在染色的时候就可以不需要使用求 $\text{LCA}$ 的算法。  

代码内命名解释：
- $st_i$：边 $i$ 的起点（包含树边与非树边）
- $ed_i$：边 $i$ 的终点（同上）
- $fl_i$：边 $i$ 是不是树边（标记）
- $R$：树边集合
- $G$：树边集合
- $dep_i$：点 $i$ 的深度
- $fa_i$：点 $i$ 的父亲
- $belong_i$：树边 $i$ 所属的被非树边包含的环
- $head_i$：编号为 $i$ 的环上树边赋值到的权值大小
- $tot$：已经处理了多少组环
- $f_i$：从点 $i$ 向上仅经没染色的边跳跃能到的点
- $cnt$：并查集访问到的没染过色的树边的计数
- $mx$：目前赋值到的边权大小

以下为代码实现：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 300000
int n,m,st[N+1],ed[N+1],fl[N+1],R[N];
vector<int> G[N+1];
int dep[N+1],fa[N+1];
int belong[N+1],head[N+1],tot,f[N+1],cnt;
void dfs(int u,int fath){
	fa[u]=fath;
	for(int v:G[u]){
		if(v==fath)continue;
		dep[v]=dep[u]+1;
		dfs(v,u);
	}
}
int find(int x){if(!f[x])return x;return f[x]=find(f[x]);}
void mark(int u,int v){
	int fu=find(u),fv=find(v);
	while(fu!=fv){
        if(dep[fu]>dep[fv])swap(u,v),swap(fu,fv);
        v=fv; fv=find(v);
        if(fu!=fv&&dep[fu]<=dep[fv])belong[v]=tot,++cnt,f[v]=fa[v],fv=find(f[v]);
	}
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1,u,v;i<=m;++i){
		scanf("%d%d",&u,&v);
		st[i]=v,ed[i]=u;
	}
	for(int i=1;i<n;++i){
		scanf("%d",&R[i]);
		fl[R[i]]=1;
		G[st[R[i]]].push_back(ed[R[i]]);
		G[ed[R[i]]].push_back(st[R[i]]);
	}
	dfs(1,0);
	for(int i=1,mx=0;i<=m;++i){
		int ans=0,u=st[i],v=ed[i];
		if(fl[i]){
			if(dep[u]>dep[v])swap(u,v);
			if(belong[v]){
				ans=(++head[belong[v]]);
			}else{
				ans=(++mx);
				f[v]=fa[v];
			}
		}else{
			++tot;
			cnt=1;
			mark(u,v);
			head[tot]=mx;
			ans=(mx+=cnt);
		}
		printf("%d ",ans);
	}
	puts("");
	return 0;
}
```
