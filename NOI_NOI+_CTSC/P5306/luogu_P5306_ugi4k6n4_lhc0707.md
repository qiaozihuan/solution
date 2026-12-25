## P5306 [COCI2018-2019#5] Tansport sol

路径 $(u,v)$ 可以拆解成 $(u,\operatorname{lca}(u,v))$，$(\operatorname{lca}(u,v),v)$ 两段路径，两段路径的答案合并可以得到 $(u,v)$ 的答案。对于这种路径合并问题，可以考虑点分治。

### 对于单条路径

这道题中我们分类别来讨论路径。设当前的根是 $rt$，点 $u$ 到 $rt$ 的点权和为 $w_u$，边权和是 $d_u$，父节点为 $fa_u$。

第一种情况是 $u \rightarrow rt$，考虑该路径合法的条件是对于任意路径上的点 $v$ 都有 $d_u-d_v \leq w_u-w_v$，换句话说就是 $u$ 到路径上任意一点时油量都大于等于 0。将上面的式子变形，得到 $w_v-d_v \leq w_u-d_u$，那我们只需要让路径上最大的 $w_v-d_v$ 小于 $w_u-d_u$ 即可满足条件。于是我们只需记 $w_u-d_u$ 的最大值就可以判断点 $u$ 能不能走到 $rt$。

第二种情况 $rt \rightarrow u$ 就有点儿复杂，因为这时货车的起点不一定是 $rt$，如果总路径是 $v \rightarrow rt \rightarrow u$，设 $v \rightarrow rt$ 路径结束后剩余油量为 $x$，则路径 $rt \rightarrow v$ 合法的条件是对于路径上任意一点 $k$，都有 $x+w_{fa_k}-d_k \geq 0$。这里我们可以记 $y=\min \{w_{fa_u}-d_u\}$，则该路径合法的充分必要条件就是 $x+y \geq 0$。

### 合并路径

开两个队列 $q1$ 和 $q2$，其中 $q1$ 记所有合法路径到 $rt$ 时的剩余油量，$q2$ 记所有下行路径的 $\min\{w_{fa_u}-d_u\}$，将两个队列中的元素升序排列，倒序枚举 $q2$,看 $q1$ 中多少值满足下行路径的合法条件。这个可以用双指针做到 $O(N)$ 复杂度。当然，如果我们用这种方法合并路径，会将同一子树内的条件也算上，这需要我们把他们排掉。具体可以看代码。

有一个细节就是我们在合并两条路径的时候，因为这两条路径都算上了 $a_{rt}$，所以我们要利用容斥原理减掉一个 $a_{rt}$。还有就是点分治本来复杂度就不算低，合并路径过程中复杂度当然是越低越保险，所以这里并不推荐用二分的方法平添一个 $\log$。

### 代码

```cpp
#include<iostream>
#include<cstdio>
#include<algorithm> 
#define int long long
using namespace std;
const int N=200005;
int n,a[N],ans;
int head[N],tot;
struct edge{
	int v,w,nxt;
}e[N<<1];
void add(int u,int v,int w)
{
	e[++tot].v=v,e[tot].w=w;
	e[tot].nxt=head[u],head[u]=tot;
}
bool vis[N];
int siz[N],rt,tem,sum;
void find_rt(int u,int fath)
{
	int mx=0;
	siz[u]=1;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(vis[v]||v==fath)continue;
		find_rt(v,u);
		siz[u]+=siz[v];
		mx=max(mx,siz[v]);
	}
	mx=max(mx,sum-siz[u]);
	if(mx<tem)tem=mx,rt=u;
}
int w[N],d[N];
int up[N],down[N],cnt1,cnt2;
void calc_dis(int u,int fath,int mx,int mn)
{
	if(w[u]-d[u]>=mx)up[++cnt1]=w[u]-d[u];
	down[++cnt2]=mn;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(vis[v]||v==fath)continue;
		d[v]=d[u]+e[i].w,w[v]=w[u]+a[v];
		calc_dis(v,u,max(mx,w[u]-d[u]),min(mn,w[u]-d[v]));
	}
} 
int q1[N],q2[N],p1,p2;
inline void calc(int u)
{
	p1=p2=0;
	d[u]=0,w[u]=a[u];
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(vis[v])continue;	
		cnt1=cnt2=0;
		w[v]=w[u]+a[v],d[v]=e[i].w;
		calc_dis(v,u,w[u]-d[u],w[u]-d[v]);
		sort(up+1,up+1+cnt1);
		sort(down+1,down+1+cnt2);
		int l=1;
		for(int i=cnt2;i>=1;i--)
		{
			while(l<=cnt1&&up[l]+down[i]-a[u]<0)l++;
			ans-=cnt1-l+1;
		} 
		for(int i=1;i<=cnt1;i++)q1[++p1]=up[i];
		for(int i=1;i<=cnt2;i++)q2[++p2]=down[i];
	} 
	sort(q1+1,q1+1+p1);
	sort(q2+1,q2+1+p2);
	int l=1;
	for(int i=p2;i>=1;i--)
	{
		if(q2[i]>=0)ans++;
		while(l<=p1&&q1[l]+q2[i]-a[u]<0)l++;
		ans+=p1-l+1;
	}
	ans+=p1;
}
void solve(int u)
{
	vis[u]=true;
	calc(u);
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(vis[v])continue;
		sum=siz[v],tem=1000000000;
		find_rt(v,u);
		solve(rt);
	}
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<n;i++)
	{
		int u,v,w;cin>>u>>v>>w;
		add(u,v,w);add(v,u,w);
	}
	sum=n,tem=1000000000;
	find_rt(1,0);
	solve(rt);
	cout<<ans<<"\n";
	return 0;
}
```

题解制作不易，望过审 QWQ。
