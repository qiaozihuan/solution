# 前话：

模拟赛打到了该题的弱化版（只用求最大），但是难度已经差不多了，原题机搜到过来捧场。

# 思路：

## 第一步，求最小值：

先考虑最小值，最小值其实很简单，我们发现，如果存在一个三元点组 $(A,B,C)$，其中 $A$ 可以到 $B$，$B$ 又可以到 $C$，这样就不仅会产生 $(A,B)$ 和 $(B,C)$ 两个连通点对，还会产生连通点对 $(A,C)$，但如果 $A$ 到 $B$ 或者 $B$ 到 $C$ 中的其中一条边走反方向，$(A,C)$ 就不再连通。

所以我们考虑，树的每一层边，相较于它相邻层边的方向都不同，就能让每一层边都怼到一起，无法连通。

此时的连通点对的数量就只有边数，也就是只有 $n-1$ 啦。

## 第二步，求最大值：

这里给出模拟赛那道弱化题的部分分特性吧，感觉很有帮助。

| 数据点 | 特性 |
|:---:|:---:|
| $1,2$ | $n \le 16$ | 
| $3 \sim 5$ | 一条链 |
| $6 \sim 8$ | 菊花图 |
| …… | …… |

思考菊花图的做法，发现我们可以把菊花图的菊花点作为一个中转，其他点分成两半，一半的点是连向菊花点，另一半点是被菊花点连向。

为什么呢？我们计算贡献的时候，发现每一个连向菊花点的点和每个被菊花点连的点都能连通，用小奥知识“和定积最大”可以知道，把他们平等的分成两边就是最优的。

对此我们引发思考，这个结论是否可以部分通到正解上呢？

可以的，我们得出假设：当连通点对数达到最大值时，肯定存在某点，当它作为根的时候，某些子树以及这些子树连向根边方向都是向下，其他子树则全部向上。

证明？可以反证，我们发现这种情况下如果任意边被取反，那么根据我们在求最小值时的结论，这条边下面的子树将无可能与子树外的点连通，答案变小。（可能表述不严谨，但大概这个意思）

此时我们的大致想法就是遍历每个点，判断它作为根的最优情况，但我们发现如果这样的话要求我们求某点为根时的时间复杂度应该是 $O(\log n)$，但这很难，所以我们接着从菊花图里打捞结论，我们发现作为根的点应该只有重心才对！

接下来就是处理细节了。

算法主要就是个背包，主要就是让两边数量尽量均衡并处理子树内贡献，用二进制分组优化 bitset 可以让复杂度来到 $O(\frac{n \sqrt n}{w})$。

看了眼数据范围，应该是没问题了。

# AC code：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3e5+10;
int n,sz[N],fa[N],p[N],cen[3];
int cnt[N],ord[N],stk[N];
vector<int>g[N];
int sr(int r){
	int top=0,co=0;
	fa[r]=0;
	stk[top++]=r;
	while(top>0){
		int u=stk[--top];
		ord[co++]=u;
		int d=(int)g[u].size();
		for(int i=0;i<d;++i){
			int v=g[u][i];
			if(v==fa[u])continue;
			fa[v]=u;
			stk[top++]=v;
		}
	}
	for(int i=1;i<=n;++i){
		sz[i]=1,p[i]=0;
	}
	for(int i=co-1;i>=0;--i){
		int u=ord[i];
		if(fa[u]){
			sz[fa[u]]+=sz[u];
			p[fa[u]]+=p[u]+sz[u];
		}
	}
	int c=0,d=g[r].size();
	for(int i=0;i<d;++i)c+=p[g[r][i]];
	int m=n-1,mid=m/2;
	memset(cnt,0,sizeof(cnt));
	for(int i=0;i<d;++i){
		int s=sz[g[r][i]];
		if(s<=mid)cnt[s]++;
	}
	bitset<N>bs;
	bs.reset();
	bs[0]=1;
	for(int val=1;val<=mid;++val){
		int k=cnt[val];
		if(k==0)continue;
		int t=1;
		while(k>=t){
			bs|=(bs<<(val*t));
			k-=t;
			t<<=1;
		}
		if(k)bs|=(bs<<(val*k));
	}
	int s=mid;
	while(s>=0&&!bs[s])--s;
	if(s<0)s=0;
	return c+m+1LL*s*(m-s);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<n;++i){
		int u,v;cin>>u>>v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	int top=0,co=0;
	fa[1]=0;
	stk[top++]=1;
	while(top>0){
		int u=stk[--top];
		ord[co++]=u;
		int d=g[u].size();
		for(int i=0;i<d;++i){
			int v=g[u][i];
			if(v==fa[u])continue;
			fa[v]=u;
			stk[top++]=v;
		}
	}
	for(int i=1;i<=n;++i)sz[i]=1;
	for(int i=co-1;i>=0;--i){
		int u=ord[i];
		if(fa[u])sz[fa[u]]+=sz[u];
	}
	int bst=n+1,cc=0;
	for(int u=1;u<=n;++u){
		int mx=n-sz[u],d=g[u].size();
		for(int i=0;i<d;++i){
			int v=g[u][i];
			if(v==fa[u])continue;
			if(sz[v]>mx)mx=sz[v];
		}
		if(mx<bst){
			bst=mx,cc=0,cen[cc++]=u;
		}else if(mx==bst&&cc<3){
			cen[cc++]=u;
		}
	}
	int ans=0;
	for(int i=0;i<cc;++i){
		int v=sr(cen[i]);
		if(v>ans)ans=v;
	}
	cout<<n-1<<' '<<ans<<'\n';
	return 0;
}
```
