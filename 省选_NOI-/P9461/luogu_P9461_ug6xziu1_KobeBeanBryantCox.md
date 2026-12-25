# P9461 「EZEC-14」众数 II 题解

[题目传送门](https://www.luogu.com.cn/problem/P9461)。

好困难啊，个人感觉有紫了。

## 题意

给定 $a$，生成 $b=\{\{1,2,\cdots,a_1\},\{1,2,\cdots,a_2\},\cdots,\{1,2,\cdots,a_n\}\}$。

求 $b$ 的所有子区间的最小众数和。

## 思路

通过对 $a$ 画柱状图分析一波，发现众数要么为 $1$，要么为左端点。证明也是简单的。

**接下来的表述都能往柱状图方向思考。**

考虑直接算众数为 $k\in[2,\max a_i]$ 的子区间个数，众数为 $1$ 的子区间个数能通过总个数减去这些。

### 考虑怎么算众数为 $k$ 的子区间个数

一个子区间能表示为如下：$[k,a_i],[1,a_{i+1}],\cdots,[1,r]$。

显然当 $k$ 为众数，当且仅当这段区间的 $\min a\ge k$ 且 $r\ge k$。

发现如果有一个 $a<k$，那么怎么都不可能覆盖到，因此整个数组被这些 $a$ 分成若干连续段。

**考虑怎么算一个连续段的贡献。**

设枚举的众数为 $x$。

枚举 $l$ 在哪一柱，每一柱有且仅有一个 $x$，共 $len$ 个。

对于每个 $l$，$r$ 有两种情况：

1. 在左端点对应的 $a$ 这一柱。此时 $r$ 有 $(a_i-x+1)$ 种选择。
2. 在后面。此时对于每个柱 $r$ 能选大于等于 $x$ 的部分，即 $\left(\sum_{j=i+1}^{len}a_j\right)-(len-i)(x-1)$。

所以总子区间个数为：

$$\begin{aligned}
&\sum_{i=1}^{len}\left((a_i-x+1)+\left(\sum_{j=i+1}^{len}a_j\right)-(len-i)(x-1)\right)\\
=&\sum_{i=1}^{len}(a_i-x+1)+\sum_{i=1}^{len}\sum_{j=i+1}^{len}a_j-\sum_{i=1}^{len}(len-i)(x-1)\\
=&-(x-1)len+\sum_{i=1}^{len}a_i+\sum_{i=2}^{len}(i-1)a_
i-(x-1)\sum_{i=1}^{len}(len-i)\\
=&\sum_{i=1}^{len}ia_
i-\dfrac{(x-1)len(len+1)}2
\end{aligned}$$

**考虑合并连续段。**

发现当我们从大到小枚举众数的时候，连续段只需要合并，不需要分裂。

此时用并查集维护 $\sum ia_i$ 以及 $\dfrac{len(len+1)}2$ 即可。

具体实现细节：根据推出的变化量的式子，需要多维护一个 $\sum a_i$ 才能更新。

然后子区间个数乘上枚举的众数，直接算答案即可。做完了。

时间复杂度 $O(n\alpha(n))$。

## AC 代码

```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
#define int long long
int in()
{
	int k=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
	return k*f;
}
void out(int x)
{
	if(x<0)putchar('-'),x=-x;
	if(x<10)putchar(x+'0');
	else out(x/10),putchar(x%10+'0');
}
const int N=1e6+10,mod=998244353;
int res1=0,res2=0;
struct dsu
{
	int f[N],a[N],siz[N],sum[N];
	int find(int x){return f[x]==x?x:f[x]=find(f[x]);}
	void merge(int x,int y)
	{
		if(!f[x]||!f[y])return;
		x=find(x),y=find(y);
		if(x==y)return;
		res1=(res1-a[x]+mod)%mod,res2=(res2-siz[x]*(siz[x]+1)/2%mod+mod)%mod;
		res1=(res1-a[y]+mod)%mod,res2=(res2-siz[y]*(siz[y]+1)/2%mod+mod)%mod;
		a[x]=(a[x]+sum[y]*siz[x]%mod+a[y])%mod,siz[x]+=siz[y],sum[x]=(sum[x]+sum[y])%mod,f[y]=x;
		res1=(res1+a[x])%mod,res2=(res2+siz[x]*(siz[x]+1)/2%mod)%mod;
	}
}ff;
vector<int>f[N];
signed main()
{
	int n=in(),maxx=0,sum=0,ans=0;
	for(int i=1,a;i<=n;i++)a=in(),f[a].push_back(i),maxx=max(maxx,a),sum=(sum+a)%mod;
	sum=((sum-1)*sum/2%mod+sum)%mod;
	for(int i=maxx;i>=2;i--)
	{
		for(int j:f[i])
		{
			ff.f[j]=j,ff.sum[j]=ff.a[j]=i,ff.siz[j]=1;
			res1=(res1+i)%mod,res2=(res2+1)%mod;
			ff.merge(j-1,j),ff.merge(j,j+1);
		}
		int cnt=(res1-(i-1)*res2%mod+mod)%mod;
		ans=(ans+cnt*i%mod)%mod,sum=(sum-cnt+mod)%mod;
	}
	out((ans+sum)%mod);
	return 0;
}
```
