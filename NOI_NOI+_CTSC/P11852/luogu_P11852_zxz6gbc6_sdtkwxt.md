这题有个很自然的二分做法。

由 Menger 定理（边版本），点对间存在两条边不重复路径，当且仅当点对间边双连通。

以下“双连通”均指边双连通。

由于是和“路径边权最大值最小化”有关，考虑从小到大加边和二分。

每一个有解点对都会在某一个加边时刻，从非双连通到双连通，那么这条边的边权就是这个点对的答案。否则其无解。

简单证明：上界显然，因为此时点对双连通，且图上边权都不大于这个答案。下界亦显然，若答案更小，那么点对为什么之前不双连通呢？

在这个时刻之前点对都不双连通，之后点对都双连通，符合二分要求之单调性。故考虑在每个加边时刻，用 Tarjan 求桥+DFS 染色法处理出每个点所在的边双编号。询问时在时刻上二分，记录点对最小的双连通时刻，然后输出该时刻图的最大边权。

直接把每条加边当作一个时刻，复杂度 $O(m(n+m)+q\log m)$，考虑优化。

注意到加的边的两端如果在同一个双连通分量里面，其内部的点已经有边权更小的边，加边后不会影响答案，故这条边可以不加。

那么有效加边有两种作用，第一是合并两个连通块，那么连通块数减少一；第二是在同一个连通块中，合并两个及以上的双连通分量，那么双连通分量减少量不少于一。连通块数和双连通分量数最初都是 $n$，最终至少为 $1$，于是乎不难得到，有效加边的数目的上界为 $2n-2$，亦是有效时刻的上界。

时间复杂度：$O(n^2+m\log m+q\log n)$。无需并查集、启发式合并、LCA、复杂数据结构。

空间复杂度：$O(n^2+m)$。

代码：

```cpp
#include<bits/stdc++.h>
#define NOIP2026 using
#define RP namespace
#define PLUSPLUS std
NOIP2026 RP PLUSPLUS;
#define debug(x) cout<<"clock="<<clock()<<' '<<#x<<'='<<(x)<<'\n'
//#define getchar getchar_unlocked
using ll=long long;
inline int rd(){int x=0,f=1;char ch=getchar();for(;!isdigit(ch);ch=getchar())if(ch=='-')f=-1;for(;isdigit(ch);ch=getchar())x=(x<<3)+(x<<1)+(ch^48);return x*f;}
inline ll rdll(){ll x=0;int f=1;char ch=getchar();for(;!isdigit(ch);ch=getchar())if(ch=='-')f=-1;for(;isdigit(ch);ch=getchar())x=(x<<3)+(x<<1)+(ch^48);return x*f;}
constexpr int N=1005;
struct edge{int to,nxt;}e[N<<2];
struct node{int u,v,w;}E[N*N];
int h[N],ecnt=1,acnt,bs[N<<1][N],mx[N<<1],dfn[N],low[N],ccnt,dcnt;
bitset<(N<<2)>isb;
void addedge(int u,int v){
	e[++ecnt]={v,h[u]};
	h[u]=ecnt;
}void tarjan(int u,int lsti){
	dfn[u]=low[u]=++dcnt;
	for(int i=h[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(i==(lsti^1))continue;
		if(!dfn[v]){
			tarjan(v,i);
			low[u]=min(low[u],low[v]);
			if(low[v]>dfn[u])isb[i]=isb[i^1]=1;
		}else low[u]=min(low[u],dfn[v]);
	}
}void dfs(int u,int c){
	bs[acnt][u]=c;
	for(int i=h[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(isb[i]||bs[acnt][v])continue;
		dfs(v,c);
	}
}signed main(){
	int n=rd(),m=rd();
	for(int i=1;i<=m;++i)E[i].u=rd(),E[i].v=rd(),E[i].w=rd();
	sort(E+1,E+m+1,[](const node &p1,const node &p2){return p1.w<p2.w;});
	acnt=1;mx[0]=-1;
	iota(bs[1]+1,bs[1]+n+1,1);
	for(int nw=1;nw<=m;++nw){
		if(bs[acnt][E[nw].u]==bs[acnt][E[nw].v])continue;
		addedge(E[nw].u,E[nw].v),addedge(E[nw].v,E[nw].u);
		mx[++acnt]=E[nw].w;
		ccnt=dcnt=0;
		fill(dfn+1,dfn+n+1,0);
		fill(low+1,low+n+1,0);
		isb.reset();
		for(int i=1;i<=n;++i)if(!dfn[i])tarjan(i,0);
		for(int i=1;i<=n;++i)if(!bs[acnt][i])dfs(i,++ccnt);
		if(ccnt==1)break;
	}int q=rd();
	while(q--){
		int u=rd(),v=rd(),l=1,r=acnt,ans=0;
		while(l<=r){
			int mid=(l+r)>>1;
			if(bs[mid][u]==bs[mid][v])ans=mid,r=mid-1;
			else l=mid+1;
		}cout<<mx[ans]<<'\n';
	}
}
```
