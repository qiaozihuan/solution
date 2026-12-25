高精度好恶心。

首先树形 DP 看出式子简直可以说是一眼，我们设 $f_{i,j}$ 表示 $i$ 子树内，根节点连通块大小为 $j$ 的最大乘积。

然后转移考虑树上背包：

对于一条边 $x\to y$，考虑断或者不断：

如果不断，那么新的 $f_{x,j}$ 计为 $f'_{x,j}$，得：

$$
f'_{x,j+k}\gets f_{x,j}\times f_{i,k}
$$

如果断，那么新的 $f_{x,j}$ 计为 $f'_{x,j}$，得：

$$
f'_{x,j}\gets f_{x,j}\times f_{i,k}\times k
$$

含义应该不用过多解释。

但是我们构造一条长度为 $700$ 的链，两两一组，那么答案是 $2^{350}$，这个显然存不下，位数大概在 $120$ 左右，所以要写高精度。

时间复杂度为 $\mathcal O(n^2)$，但是高精度带来的常数很大。

感觉可以从位数分析，分析每个状态位数的势能，用类似树形背包的分析方法，我直觉上感觉也是 $\mathcal O(M^2)$ 的，$M\leq 130$。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define pb push_back
using namespace std;
const LL M=140;
const LL N=705;
struct Num
{
	short num[M],len;
	Num(const LL x=0):len(x)
	{
		memset(num,0,sizeof(num));
	}
	void operator=(const Num&x)
	{
		len=x.len;
		for(int i=0;i<len;i++)num[i]=x.num[i];
	}
	void operator=(LL x)
	{
		len=0;
		while(x)
		{
			num[len++]=x%10;
			x/=10;
		}
	}
	void operator*=(const LL&x)
	{
		for(int i=0;i<len;i++)
		{
			num[i]*=x;
		}
		len+=10;
		for(int i=0;i<len;i++)
		{
			num[i+1]+=num[i]/10;
			num[i]%=10;
		}
		while(num[len-1]==0&&len)len--;
	}
	void operator*=(const Num&x)
	{
		Num ans(x.len+len);
		for(int i=0;i<len;i++)
		{
			for(int j=0;j<x.len;j++)
				ans.num[i+j]+=num[i]*x.num[j];
		}
		for(int i=0;i<ans.len;i++)
		{
			ans.num[i+1]+=ans.num[i]/10;
			ans.num[i]%=10;
		}
		len=ans.len;
		memset(num,0,sizeof(num));
		for(int i=0;i<len;i++)num[i]=ans.num[i];
		while(num[len-1]==0&&len>1)len--;		
	}
	void print()
	{
		for(int i=len-1;i>=0;i--)
		{
			putchar(num[i]+'0');
		}
	}
};
int comp(const Num&x,const Num&y)
{
	if(x.len>y.len)return 1;
	if(x.len<y.len)return -1;
	for(int i=x.len-1;i>=0;i--)
	{
		if(x.num[i]>y.num[i])return 1;
		if(x.num[i]<y.num[i])return -1;
	}
	return 0;
}
vector<Num>f[N];
Num tmp[N];
LL n,sz[N];
vector<LL>v[N];
void dfs(LL x,LL fa)
{
	sz[x]=1;
	for(LL i:v[x])
	{
		if(i==fa)continue;
		dfs(i,x);
		sz[x]+=sz[i];
	}
	f[x].resize(sz[x]+5);
	for(int i=1;i<=sz[x];i++)f[x][i]=1;
	sz[x]=1;
	for(LL i:v[x])
	{
		if(i==fa)continue;
		for(int j=1;j<=sz[x]+sz[i];j++)tmp[j]=f[x][j];
		for(int j=1;j<=sz[x];j++)
		{
			for(int k=1;k<=sz[i];k++)
			{
				Num t=f[x][j];
				t*=f[i][k];
				if(comp(t,tmp[j+k])==1)tmp[j+k]=t;
				t*=k;
				if(comp(t,tmp[j])==1)tmp[j]=t;
			}
		}
		sz[x]+=sz[i];
		for(int j=1;j<=sz[x];j++)
		{
			f[x][j]=tmp[j];
		}
	}
}
int main()
{
	scanf("%lld",&n);
	for(int i=1;i<=n-1;i++)
	{
		LL x,y;
		scanf("%lld%lld",&x,&y);
		v[x].pb(y),v[y].pb(x);
	}
	dfs(1,0);
	Num ans=0;
	for(int i=1;i<=n;i++)
	{
		f[1][i]*=i;
		if(comp(f[1][i],ans)==1)ans=f[1][i];
	}
	ans.print();
}
```
