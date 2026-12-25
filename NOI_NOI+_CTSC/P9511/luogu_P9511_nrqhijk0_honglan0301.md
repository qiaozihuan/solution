这里是直接数论分块的非正解做法。它常数好像比较优秀，跑得还挺快。

## 题目分析

基于数论分块容易发现只有 $O(\sqrt m)$ 个位置有用，于是尝试直接对这些位置暴力处理。由于这些位置分别为 $1,2,\dots,\sqrt m,\displaystyle\frac{m}{\sqrt m},\displaystyle\frac{m}{\sqrt m-1},\dots,m$，故总时间复杂度在 $O(\sum\limits_{i=1}^{\sqrt m}(i^\frac{1}{4}+m^\frac{1}{2}i^{-\frac{1}{2}}))=O(km^\frac{3}{4})$ 这个级别，极限数据算下来大概 $5\times 10^8$，一般的写法不好通过。

于是有以下三点常数优化：

1. 离散化找编号比较慢。但我们注意到有用的位置比较特殊，记位置总数为 $cnt$，则可以用以下方式建立对应关系（$i$ 与 $i'$ 分别为原下标与新下标）：

$$i'=\left \{
\begin{aligned}
& i\ \ \ (i^2\leq m)\\
& cnt+1-\frac{m}{i}\ \ \ (i^2\geq m)\\
\end{aligned}
\right.
$$

2. 除法和取模非常慢。所以尽可能不用除法或者预处理除法，尽可能用减法代替取模。具体的，我们对于每个下标 $i$，都采用从 $1$ 到 $\sqrt i$ 枚举 $j$ 的方式来找转移的位置（换个方式写整除分块），并先预处理出 $\lfloor \frac{i}{j}\rfloor\ (j\leq \sqrt i)$ 以减少除法操作。

3. 当 $k$ 较大的时候要重复进行三轮操作，每轮都需要重新预处理 $\lfloor \frac{i}{j}\rfloor$（否则空间会炸），很慢。但我们其实可以只枚举一遍下标，对于每个下标分别计算并存储其在 $1,2,3$ 轮操作后的值，进一步减少多余操作。

具体实现可以看代码。

之后最大点就跑得飞快，只需要 $1.2$ 秒，暴力出奇迹了属于是。大概唯一的优势就是空间复杂度极低。

------------

## 代码

```cpp
/*
  author: honglan0301
 */
#include <iostream>
#include <cstdio>
#include <cctype>
#include <cmath>
using namespace std;

// 快读快写

#define int long long
const int mod=23068673;

int n,m,sq,a[10005],b[200005][4],num[200005],cs[200005],cntn,k,ans;

void dfs(int x)//找有用的下标，跟dfs没关系，只是我一开始写丑了。
{
	for(int l=1,r;l<=x;l=r+1)
	{
		r=x/(x/l); num[++cntn]=r;
	}
}
int gt(int x)//原下标 对应到 新下标
{
	if(x<=sq) return x; else return cntn+1-(m/x);
}
void solve()
{
	b[1][2]+=b[1][1],(b[1][2]>=mod)&&(b[1][2]-=mod);
	b[1][3]+=b[1][2],(b[1][3]>=mod)&&(b[1][3]-=mod);
	for(int i=2;i<=cntn;i++)
	{
		int j=num[i];
		for(int p=1;(p-1)*(p-1)<=j;p++) cs[p]=j/p;//预处理除法
		for(int p=1;p*p<=j;p++)
		{
			if(p!=1&&cs[p]!=p)
			{
				int kk=gt(cs[p]);
				b[i][1]-=b[kk][1],(b[i][1]<0)&&(b[i][1]+=mod);//把取模换成减法
				b[i][2]-=b[kk][2],(b[i][2]<0)&&(b[i][2]+=mod);
				b[i][3]-=b[kk][3],(b[i][3]<0)&&(b[i][3]+=mod);
			}
			int kk=(cs[p]-cs[p+1]);
			b[i][1]-=kk*b[p][1]%mod,(b[i][1]<0)&&(b[i][1]+=mod);
			b[i][2]-=kk*b[p][2]%mod,(b[i][2]<0)&&(b[i][2]+=mod);
			b[i][3]-=kk*b[p][3]%mod,(b[i][3]<0)&&(b[i][3]+=mod);
		}
		b[i][2]+=b[i][1],(b[i][2]>=mod)&&(b[i][2]-=mod);
		b[i][3]+=b[i][2],(b[i][3]>=mod)&&(b[i][3]-=mod);//这里写法问题，把 b[i] 存成了前缀和，正常存也可以。
	}
}

signed main()//
{
	cin>>n>>m>>k; sq=sqrt(m); dfs(m); for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=cntn;i++) b[i][1]=b[i][2]=b[i][3]=a[(num[i]-1)%n+1]%mod;
	solve(); 
	if(k==1) cout<<b[cntn][k]<<endl;
	else cout<<(b[cntn][k]-b[cntn][k-1]+mod)%mod<<endl;
}
```
