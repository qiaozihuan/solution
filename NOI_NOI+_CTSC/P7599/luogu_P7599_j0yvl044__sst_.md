首先，考虑 $A=B,C=D$ 的简单情形。

每个点可以跳到左右两边第一个更高的点，这意味着每个点通过跳跃到达的点都是比这个点更高的点。

设我们要从 $u$ 跳到 $v$，一个直观的想法是以 $u$ 起点做类似最短路的 $\rm DP$，但是这个 $\rm DP$ 是比较暴力的，并不容易优化。

关于跳跃，还有很多优美的性质，我们可以尝试贪心地去考虑。

我们的目标是从 $u\to v$，也就是高度要从 $h_u\to h_v$，那每次跳跃的高度增量更大，就可以更快地升高高度，达到 $h_v$。

于是我们就得到了一个结论：在保证高度不超过 $h_v$ 的情况下，我们尽量每次都选择跳跃到高度更大的点。

这个结论比较适合感性理解，因为在不超过 $h_v$ 的基础上，高度越高，我们还需要跳的步数就越少。

一个可能的反例想法是，有时向右跳可能更优。但是我们发现，向右跳虽然能更接近 $v$，但是向右跳之后也需要进行若干次高度的爬升才能到 $v$，而向左跳的能跳到高度更高的地方，此时再向右跳所需要的爬升次数必然减少，一定不劣。

为了快速维护这一过程，我们可以使用倍增，记录点 $u$ 跳跃到更高节点 $2^i$ 次后到达点 $jp_{u,i}$。

当我们发现往更高节点再跳跃时，高度已经超过了 $h_v$，此时只需要一直往右跳到 $h_v$ 即可，这也可以用倍增维护。如果 $[u,v]$ 有高度超过 $h_v$ 的点，则 $u$ 一定不能跳到 $v$。

现在我们来解决 $C=D$ 的问题。

此时起点可以在 $[A,B]$ 中任选，由我们上面的贪心，容易分析出，肯定选择尽量高的点更好。

但是注意，当 $[A,C]$ 中有超过 $h_v$ 的点，就会出现不合法的情况。所以我们要在保证 $[u,C]$ 中点都不超过 $h_v$ 的同时，找到最大 $h_u$。

这样合法的 $u$ 是一段区间，我们可以用线段树上二分来求出区间的左端点。

现在我们来解决 $A=B$ 的问题。

此时，我们需要跳到 $[C,D]$ 中的任意一点，并且尝试后可以发现，对于任何直接选择 $v$ 的做法都是错误的。

如果我们跳到 $[C,D]$ 中 $h$ 小的点 $v_0$，有可能出现一个 $u$ 左边的节点 $x$，$h_x>h_{v_0}>h_u$，而存在一个 $[C,D]$ 中的点 $h_{v_1}>h_x$，此时跳到 $h_{v_1}$ 只需要 $2$ 步，且可以构造出方案使跳到 $h_{v_0}$ 需要至少 $3$ 步。

如果跳到 $[C,D]$ 中 $h$ 大的点，反例显然，让 $u$ 能直接跳到 $[C,D]$ 中某个 $h$ 较小的节点即可。

所以我们发现，我们不能直接选择 $h_v$ 更大的或更小的，而是要选择一个大小刚好的点。

此时有一个关键想法，我们如果要跳到 $[C,D]$ 中的点，所在的点的高度不能小于 $[u,C-1]$ 中最高的高度。这样我们再往右边跳一步就能跳到 $[C,D]$ 之间，否则一定会被 $[u,C-1]$ 中最高的点拦住。

由这个想法，记 $[u,C-1]$ 中最高高度为 $mx$，我们每次跳更高的点，跳到一个最高的不超过 $mx$ 的点。

此时再往更高的点跳一步，一定就超过了 $mx$，但是我们还需要看这个点是否超过 $[C,D]$ 中的最大值 $mx2$，如果超过，就只能倍增往右跳，否则先跳一步到这个点，再往右跳一步即可。

现在，考虑回原问题。

只需要在 $A=B$ 的基础上，起点找到高度最大，但满足 $[u,C-1]<mx2$ 的点 $u$。

记得判无解，找不到合法的起点 $u$ 就是无解的。

总时间复杂度为 $O(n\log_2 n)$，$n,q$ 同阶。

不过常数很大，因为在瓶颈处有很多算法，如线段树二分、$\rm ST$ 表求最大高度、倍增等。

代码如下，写得不太好。

```cpp
#include<bits/stdc++.h>
#define ls (u<<1)
#define rs (ls|1)
using namespace std;
const int N=2e5+5,LN=22;
int n;
int h[N];
int t[N];
int lowbit(int x){return x&-x;}
void Change(int x,int y)
{
	while(x<N)
	{
		t[x]=max(t[x],y);
		x+=lowbit(x);
	}
}
int Query(int x)
{
	int ans=0;
	while(x)
	{
		ans=max(ans,t[x]);
		x-=lowbit(x); 
	}
	return ans;
}
struct Sgt{int maxi;}t2[N*4];
void pushup(int u){t2[u].maxi=max(t2[ls].maxi,t2[rs].maxi);}
void Build(int u,int l,int r)
{
	if(l==r)
	{
		t2[u].maxi=h[l];
		return ;
	}
	int mid=(l+r)>>1;
	Build(ls,l,mid);
	Build(rs,mid+1,r);
	pushup(u);
}
int ans;
bool Query(int u,int l,int r,int ql,int qr,int x)
{
	int mid=(l+r)>>1;
	if(ql<=l&&r<=qr)
	{
		if(t2[u].maxi>=x)
		{
			if(l==r)return true;
			if(t2[rs].maxi>=x)Query(rs,mid+1,r,ql,qr,x);
			else ans=max(ans,t2[rs].maxi),Query(ls,l,mid,ql,qr,x);
			return true;
		}
		else
		{
			ans=max(ans,t2[u].maxi);
			return false;
		}
	}
	if(ql>mid)return Query(rs,mid+1,r,ql,qr,x);
	else if(qr<=mid)return Query(ls,l,mid,ql,qr,x);
	else
	{
		bool f=Query(rs,mid+1,r,ql,qr,x);
		if(!f)f=Query(ls,l,mid,ql,qr,x);
		return f;
	}
}

int l[N],r[N];
int fp[N];
int jp[N][LN];
int ST[N][LN];
int jpr[N][LN];
void init(int N, std::vector<int> H)
{
	n=N;
	for(int i=0;i<n;i++)h[i+1]=H[i];
	for(int i=n;i>=1;i--)
	{
		ST[i][0]=h[i];
		for(int j=1;j<=20;j++)ST[i][j]=max(ST[i][j-1],ST[min(n,i+(1<<(j-1)))][j-1]); 
	}
	for(int i=1;i<=n;i++)
	{
		l[i]=Query(n-h[i]+1);
		Change(n-h[i]+1,i);
	}
	for(int i=1;i<=n;i++)t[i]=0;
	for(int i=n;i>=1;i--)
	{
		r[i]=n+1-Query(n-h[i]+1);
		Change(n-h[i]+1,n-i+1);
	}
	for(int i=1;i<=n;i++)fp[h[i]]=i;
	for(int i=0;i<=20;i++)jp[n+1][i]=jpr[n+1][i]=n+1;
	h[n+1]=n+1;
	h[0]=n+1;
	for(int i=n;i>=1;i--)
	{
		int u=fp[i];
		jp[u][0]=((h[l[u]]>h[r[u]])?l[u]:r[u]);
		for(int j=1;j<=20;j++)jp[u][j]=jp[jp[u][j-1]][j-1];
		jpr[u][0]=r[u];
		for(int j=1;j<=20;j++)jpr[u][j]=jpr[jpr[u][j-1]][j-1];
	}
	Build(1,1,n);
}
int minimum_jumps(int A, int B, int C, int D)
{
	int a=A+1,b=B+1,c=C+1,d=D+1;
	int len=(int)log2(d-c+1);
	int mx=max(ST[c][len],ST[d-(1<<len)+1][len]);
	int mx2=0;
	ans=0;
	Query(1,1,n,a,b,mx);
	mx2=ans;
	if(!mx2)return -1;
	int u=fp[mx2];
	int len2=(int)log2(c-u);
	int mx3=max(ST[u][len2],ST[c-(1<<len2)][len2]);
	for(int i=u;i<c;i++)mx3=max(mx3,h[i]);
	if(mx3>mx)return -1;
	int ans=0;
	for(int i=20;i>=0;i--)
		if(h[jp[u][i]]<=mx3)u=jp[u][i],ans+=(1<<i);
	if(h[u]>=mx3)ans++;
	else if(h[jp[u][0]]>mx)
	{
		for(int i=20;i>=0;i--)
			if(jpr[u][i]<c)u=jpr[u][i],ans+=(1<<i);
		if(u<c)ans++;
	}
	else ans+=2;
	return ans;
}
```
