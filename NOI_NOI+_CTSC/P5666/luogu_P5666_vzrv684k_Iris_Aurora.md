题意其实很简洁明了，求依次单独删去每条边后，分裂出的两个子树的重心编号和之和。

我们考虑求每个点成为重心的次数。

首先重心有这样一个结论：

> 以树的重心为根时，所有子树的大小都不超过整棵树大小的一半。

那我们先把这颗树的重心拎出来作为根，记为 $rt$，我们想让它成为新树的重心的点记为 $u$。

我们先讨论 $u\ne rt$ 的情况。

我们发现一个点 $u$ 如果想作为割掉某条边后新树的重心，那这条割掉的边一定不能在 $u$ 的子树内，因为 $(n-siz_u)\ge \left\lfloor\frac{n}{2}\right\rfloor$，如果割掉 $u$ 子树内的边一定会导致 $n-siz_u$ 大于新树大小的一半。

那我们考虑被分裂出去的树需要满足什么条件。

设它的大小为 $S$，因为 $u$ 是重心所以 $(n-siz_u-S)\le\frac{n-S}{2}$，解得 $S\ge n-2siz_u$。

我们还要考虑 $u$ 本身的儿子的大小满不满足，设 $mx_u$ 表示 $u$ 最重的儿子的大小，那么有 $mx_u\le \frac{n-S}{2}$，解得 $S\le n-2mx_u$。

那么这个问题就转化为：

> 求每个节点 $u$ 的子树外，有多少棵分裂出来的树的大小满足：$n-2*siz_u\le S \le n-2mx_u$。

首先树的大小很好维护，用树状数组即可，但是子树外要怎么维护呢？我们在 dfs 遍历 $u$ 的子树之前记录一次答案，遍历后再记录一次答案，减去两次答案的差即可。

我们再讨论 $u = rt$ 的情况。

我们设 $mx1$ 表示 $u$ 最重的儿子，那分裂出的树大小  $S$ 就要满足 $siz_{mx1}\le\frac{n-S}{2}$，解得 $S\le n-2siz_{mx1}$。

那如果割掉的边在 $mx1$ 的子树中呢？我们再维护一个次大值 $mx2$，这时 $S$ 就要满足 $siz_{mx2}\le\frac{n-S}{2}$，解得 $S\le n-2siz_{mx2}$。

我们维护 $val_u$ 表示 $u$ 是否在 $mx1$ 的子树里，遍历时看 $siz_u$ 是否满足条件即可。

附上代码：


```cpp
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 3e5 + 10;
/*
(n-siz[u]-siz[y])<=(n-siz[y])/2
(n-siz[y])/2<=siz[u]
siz[y]>=n-2*siz[u]
mxson[u]<=(n-siz[y])/2
siz[y]<=n-2*mxson[u]
求每个节点u的子树外，有多少个子树y满足： 
n-2*siz[u]<=siz[y]<=n-2*mxson[u]
dfs作差 
*/
int n,rt=0,mx1=0,mx2=0;
ll ans=0;
int siz[MAXN],mx[MAXN];
bool val[MAXN];//记录这个点是不是在rt最大的子树里 
vector<int>G[MAXN];
struct BIT{
	#define lowbit(x) x&(-x)
	ll c[MAXN];
	void init(){
		memset(c,0,sizeof(c));
	}
	void update(int x,ll k){
		if(x<=0) return ;
		while(x<=n){
			c[x]+=k;
			x+=lowbit(x);
		}
	}
	ll query(int x){
		if(x<=0) return 0;
		ll res=0;
		while(x){
			res+=c[x];
			x-=lowbit(x);
		}
		return res;
	}
}T1,T2;
//T1 全局计算答案，T2 dfs作差减掉子树内的答案 
void dfs(int u,int fa){
	siz[u]=1,mx[u]=0;
	for(int v:G[u]){
		if(v==fa) continue;
		dfs(v,u);
		siz[u]+=siz[v];
		mx[u]=max(mx[u],siz[v]);
	}
	if(max(mx[u],n-siz[u])<=n/2) rt=u;
}
void dfs2(int u,int fa){
	T1.update(siz[fa],-1);
	T1.update(n-siz[u],1);
	val[u]|=val[fa];
	if(u!=rt){
		ans+=1ll*u*T1.query(n-2*mx[u]);
		ans-=1ll*u*T1.query(n-2*siz[u]-1);
		//遍历子树之前的答案，提前加上 
		ans+=1ll*u*T2.query(n-2*mx[u]);
		ans-=1ll*u*T2.query(n-2*siz[u]-1);
		ans+=1ll*rt*(siz[u]<=n-2*siz[(val[u]?mx2:mx1)]);
	}
	T2.update(siz[u],1);
	for(int v:G[u]){
		if(v==fa) continue;
		dfs2(v,u);
	}
	T1.update(siz[fa],1);
	T1.update(n-siz[u],-1);
	if(u!=rt){
		//遍历子树之后的答案，作差就减去了在u子树内满足大小要求的答案 
		ans-=1ll*u*T2.query(n-2*mx[u]);
		ans+=1ll*u*T2.query(n-2*siz[u]-1);
	}
} 
int main(){
	int Q;
	scanf("%d",&Q);
	while(Q--){
		scanf("%d",&n);
		FL(i,1,n) G[i].clear();
		T1.init(),T2.init();
		memset(val,0,sizeof(val));
		FL(i,1,n-1){
			int u,v;
			scanf("%d%d",&u,&v);
			G[u].push_back(v);
			G[v].push_back(u);
		}
		dfs(1,0);
		dfs(rt,0);
		mx1=mx2=ans=0;
		for(int v:G[rt]){
			if(siz[v]>siz[mx1]) mx2=mx1,mx1=v;
			else if(siz[v]>siz[mx2]) mx2=v;
		}
		FL(i,1,n) T1.update(siz[i],1);
		val[mx1]=1;
		dfs2(rt,0);
		printf("%lld\n",ans);
	}
}
```
