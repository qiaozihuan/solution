刚学会虚树，来写一篇题解。

## 题意

有一棵树，在矩阵上可以看作一个直角三角形，除了最后一行，每个点都有一条向下连接的边。

还有 $n-1$ 条附加边，第 $i$ 条连接 $(i,a_i)$ 和 $(i+1,i+1)$。

## 题解

首先[这道题](https://www.luogu.com.cn/problem/P1352)都做过吧，我们回顾一下。

$dp_{i,0/1}$ 代表 $i$ 的子树中，$i$ 选或不选的最大价值。

对于一条 $u \to v$ 的边，$dp_{u,0} = \max(dp_{v,0},dp_{v,1})$，$dp_{u,1} = dp_{v,0}$。

初始 $dp_{i,1}=a_i$。

---

于是乎我们可以按照上面的做法暴力建图，得到一个 $O(n^2)$ 的算法。

然而 $n \le 10^6$，直接死飞。

考虑怎么优化。

由于点权只有 $0$ 或 $1$，也就是说，如果树的形态是一条链，那么选择方式可以**贪心地唯一确定**，同时这条链其中一个异或值是不变的。

怎么贪心呢，首先如果有两端连续 $1$ 的区间被 $0$ 隔开，那么这两段区间不会相互影响，分别计算。于是对于一个长度 $len$，肯定是隔一个选一个，答案为 $\lceil \frac{len}{2} \rceil$。

我们考虑时间浪费在了哪里，因为由于这棵树很多部分都是链，然而我们又对它进行了扫描，这就浪费了时间。

于是虚树就出现了。

我们可以把每一个附加边的起点和最后一层的所有点看作关键点，那么有关键点的个数是等于 $2n-1$ 的。

接着我们发现，我们用关键点把这棵树分成了 $2n-2$ 条链，我们把这些链看成连接两个关键点的**虚树边**，对于这道题没必要建出来。

接着，我们设 $dp_{i,0/1}$ 表示关键点的编号为 $i$，$i$ 的子树中，$i$ 是否选了的最大价值。

那么对于每一条虚树边 $u \to v$，转移需要考虑 $v$ 选不选，对应着这条链的顶端、底端是否可以选到，接着对这条链求出它的贡献即可。

初始 $dp_{i,1}=r_x\ \text{xor}\ c_y$，其中 关键点 $i$ 的坐标是 $(x,y)$。

最后讲一讲怎么求链的贡献，首先预处理前缀和，对于左右端点找到它左或右第一个异或当前 $c_{line}$ 是 $1$ 的第一个点，然后分别计算左边所在的异或后是 $1$ 的块，右边所在的异或后是 $1$ 的块，和中间的块即可。

总时间复杂度 $O(n)$。

---

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 

inline int read()
{
	int x(0),f(1);
	char ch(getchar());
	while(!isdigit(ch))f=(ch=='-')?-1:1,ch=getchar();
	while(isdigit(ch))x=(x<<3)+(x<<1)+(ch-'0'),ch=getchar();
	return x*f;
}

const int N=1e6+5;
int n,r[N],c[N],a[N],pos[N],L[2][N],R[2][N],sum[2][N],cnt[2],dp[N<<1][2],lst[N],lwz[N];

int getdis(int lt,int rt)
{
	return (rt-lt+2)>>1;
}

int solve(int lt,int rt,int k)
{
	if(rt-lt+1<=-2)
		return -1e18;
	if(rt-lt+1<=0) // 重要！因为这里调了 30min 
		return 0;
	k^=1;
	if(r[lt]!=k)
		lt=R[k^1][pos[lt]]+1;
	if(r[rt]!=k)
		rt=L[k^1][pos[rt]]-1;
	if(rt-lt+1<=0)
		return 0;
	int x=pos[lt],y=pos[rt];
	if(x==y)
		return getdis(lt,rt);
	return getdis(lt,R[k][x])+(sum[k][y-1]-sum[k][x])+getdis(L[k][y],rt);
}

signed main()
{
	n=read();
	for(int i=1;i<=n;i++)
		r[i]=read();
	for(int i=1;i<=n;i++)
		c[i]=read();
	for(int i=1;i<=n-1;i++)
		a[i]=read();
	L[r[1]][++cnt[r[1]]]=1;
	pos[1]=1;
	for(int i=2;i<=n;i++)
	{
		int now=r[i],lst=r[i-1];
		if(now!=lst)
		{
			R[lst][cnt[lst]]=i-1;
			sum[lst][cnt[lst]]=sum[lst][cnt[lst]-1]+getdis(L[lst][cnt[lst]],i-1);
			L[now][++cnt[now]]=i;
		}
		pos[i]=cnt[now];
	}
	R[r[n]][cnt[r[n]]]=n;
	sum[r[n]][cnt[r[n]]]=sum[r[n]][cnt[r[n]]-1]+getdis(L[r[n]][cnt[r[n]]],n);
	for(int i=1;i<=n;i++)
	{
		int ip=i+n-1;
		dp[ip][0]=0;
		dp[ip][1]=r[n]^c[i];
		lst[i]=ip;
		lwz[i]=n;
	}
	for(int i=n-1;i>=1;i--)
	{
		int j=lst[a[i]],pos=lwz[a[i]];
		dp[i][0]=0;
		dp[i][1]=(r[i]^c[a[i]]);
		dp[i][0]+=max(solve(i+1,pos-1,c[a[i]])+dp[j][0],solve(i+1,pos-2,c[a[i]])+dp[j][1]);
		dp[i][1]+=max(solve(i+2,pos-1,c[a[i]])+dp[j][0],solve(i+2,pos-2,c[a[i]])+dp[j][1]);
		j=lst[i+1],pos=lwz[i+1]; 
		dp[i][0]+=max(solve(i+1,pos-1,c[i+1])+dp[j][0],solve(i+1,pos-2,c[i+1])+dp[j][1]);
		dp[i][1]+=max(solve(i+2,pos-1,c[i+1])+dp[j][0],solve(i+2,pos-2,c[i+1])+dp[j][1]);
		lst[a[i]]=i;
		lwz[a[i]]=i;
	}
	cout<<max(dp[1][0],dp[1][1]);
	return 0;
}
```
