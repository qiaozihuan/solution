[Link](https://www.luogu.com.cn/problem/P14828)。

大概是我赛时的心路历程。

## Sol 0

考虑 sub 1。注意到你可以问重复的数，所以可以对每个 $i$ 询问：$0$ 个 $(i,1)$，$1$ 个 $(i,2)$，……，$(n-1)$ 个 $(i,n)$。那么询问答案加一就是 $a_i$。

期望得分 $25$。

## Sol 0.5

考虑在 sol 0 的基础上直接做。注意到可以一次问 $a_i$ 是不是其中 $40$ 个数，那么可以用约 $10$ 次操作猜出一个数。如果 skip 掉 $a_i$ 前面的数，可以做到大概平均 $5.5$ 次。

期望得分 $35$。加点随机化可能可以期望次数再除以二之类的多一点分。

## Sol 1

对每个数二分。询问次数 $\mathcal O(n\log n)$，期望得分 $10$（？）

## Sol 2

你发现 sol 1 的二分只用了 $\dfrac n2$ 的长度，这太不优了！！！

于是你考虑几个数一起二分。你发现可以第 $i$ 个数放 $2^i$ 次，然后把每个位拆出来看。

然后你发现越二分一个数需要的长度越小，为了避免浪费，每轮二分扫一遍询问极长的不爆长度的区间。

我这么写获得了 [$91$ 分](https://www.luogu.com.cn/record/254393586)。

## Sol 3

你发现如果只有两个数，sol 2 仍然会把两个数都二分一轮，但实际上只用二分一个数就行了。

推广这个思想：每轮二分时，范围相同的数可以有一个不用询问。

加了这个优化后，我获得了 [$99$ 分](https://www.luogu.com.cn/record/254419269)。

## Sol 4

~~是的，这一分我做了 50 分钟。~~

考虑加点玄学优化。

众所周知二分的不同写法可能有微小的差异。那么考虑毛估估找一个最优的二分。

dp 策略，设 $dp_i$ 表示二分区间长度为 $i$ 时**确定这 $i$ 个数**的最优询问次数（假设询问次数可以是小数，不然不好算）。

那么容易列出方程：

$$dp_{i}=\min_{1\le j < i}\left\{\frac{i-1}{c(j)}+dp_{j}+dp_{i-j}\right\}$$

其中 $c(j)$ 是每个数需要 $j$ 个位置时一次询问最多能问多长。

因为这个 dp 很毛估估（因为询问必须是整数次之类的），所以出现了 dp 值为 $339$ 次，而实际数据最多问了 [$386$ 次](https://www.luogu.com.cn/record/254441060)的事情。我也不知道我是不是 dp 写错了。

## Code

写得很丑。

```cpp
// Author: YE Minghan
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
using VI=vector<int>;
using PII=pair<int,int>;
#define endl '\n'
#define PB emplace_back
#define PPB pop_back
#define MP make_pair
#define ALL(Name) Name.begin(),Name.end()
#define GI greater<int>
#define fi first
#define se second

const int N=404;
int n;
int l[N],r[N],md[N];
int occ[N],lc[N];

pair<double,int> dp[N];

bool cmp(int x,int y){return md[x]-l[x]>md[y]-l[y];}

int main()
{
	ios::sync_with_stdio(false),cin.tie(nullptr);
//	int _;cin>>_;while(_--)

	cin>>n;
	for(int i=2;i<=n;i++)
	{
		dp[i]={1e9,0};
		for(int j=1;j<=i>>1;j++)
		{
			int cc=__lg(20*n/j)+1;
			dp[i]=min(dp[i],{(i-1.)/cc+dp[j].fi+dp[i-j].fi,j});
		}
	}

	for(int i=1;i<=n;i++)l[i]=1,r[i]=n;
	l[n+1]=n+1,r[n+1]=n+2;
	for(int i=1;;i++)
	{
		bool ok=1;
		memset(occ,0,sizeof(occ));
		memset(lc,0,sizeof(lc));
		VI fs;
		for(int j=1;j<=n+1;j++)
		{
			if(l[j]==r[j])continue;
			if(j>n&&ok)goto ANS;
			md[j]=l[j]+dp[r[j]-l[j]+1].se-1;
			if(j<=n&&!occ[md[j]]){occ[md[j]]=j;continue;}
			ok=0;
			int cost=0,cf=1;
			VI nw=fs;nw.insert(lower_bound(ALL(nw),j,cmp),j);
			for(int k:nw)cost+=(md[k]-l[k]+1)*cf,cf<<=1;
			if(j>n||cost>n*20)
			{
				cost=0,cf=1;
				for(int k:fs)cost+=(md[k]-l[k]+1)*cf,cf<<=1;
				cout<<"? "<<cost;
				cf=1;
				for(int k:fs)
				{
					for(int o=l[k];o<=md[k];o++)
						for(int p=1;p<=cf;p++)
							cout<<" "<<k<<" "<<o;
					cf<<=1;
				}
				cout<<endl<<flush;
				int rs;
				cin>>rs;
				cf=1;
				for(int k:fs)
				{
					rs&cf?lc[md[k]]++,r[k]=md[k]:l[k]=md[k]+1;
					cf<<=1;
				}
				fs={j};
			}
			else fs=nw;
		}
		for(int j=1;j<=n;j++)
			if(occ[j])
			{
				int k=occ[j];
				j-l[k]+1==lc[j]?l[k]=j+1:r[k]=j;
			}
	}
	ANS:
	cout<<"! ";
	for(int i=1;i<=n;i++)cout<<l[i]<<" \n"[i==n];

	return 0;
}
```
