## 前言

考察了选手对于背包的理解。

## 题解

::::info[提示 1]

看上去就很像背包，并且 $A=B$ 时就是板子。

但是普通的背包是不关心顺序的，但这题顺序很重要。

所以思考：是否可以通过一种方式遍历每种元素做背包？

::::

::::info[提示 2]

首先你会想到一个 $dp_{i,j,k}$ 表示前 $i$ 个数，Alice 花了 $j$ 元，Bob 花了 $k$ 元，不过你稍微看一下就会发现它的正确性是滚木。

我在开题不久想到了一个东西，先抛开顺序限制不谈，将 Alice 和 Bob 每个人做一个背包，它们选的元素的交集应该是一定会被选的，无关放哪个位置。

尽管这个东西可能是错的，但是它启示我们，有一些元素是两人都会选择的，有一些则是独立的（只被一个人选）。

::::

::::success[共同选择阶段]

继续往下想，思考**最终最优的序列会变成什么样子**，根据上面的结论，我们可以把两人都选的放在序列的前面使其成为一个前缀，然后把只有一个人选的放在后面，并且这个**前缀的每个数位置可以随便排**。

那么我们可以定义一个新的状态，设 $dp_{i,j,k}$ 表示两个人共同选的当前的剩余预算是 $i$ 元，在只有一个人选的阶段，Alice 当前的剩余预算是 $j$ 元，而 Bob 当前的剩余预算是 $k$ 元。

紧接着思考独立的部分是怎么排的，如果说它有一种规律，因为**前缀每个数可以随便排**，所以就可以直接按照这个规律来背包了。

::::

::::success[独立选择阶段]

我们还是继续观察序列最后会变成什么样子，手模一下，会发现它是如下的情形（其中 $\texttt{A}$ 表示 Alice 选择的，$\texttt{B}$ 表示 Bob 选择的）：

$$ \texttt{AAAA\dots BBBB\dots AAAA\dots} $$

乍一看好像没有任何规律啊！但是仔细想一下你会发现，一个 $\texttt{A}$ 或 $\texttt{B}$ 连续段，它们中间还是像共同选择的前缀一样，**可以随便填**。因为 Bob 如果在一个位置选不了了，那么中间你排成啥样 Bob 的预算都小于这些数，直到 Alice 的预算变得无法选择。

那么只差最后一种情况了，也就是交界处，设 Alice 当前预算为 $c$，Bob 当前预算为 $d$，排列为 $P$，即：

$$ c \geq P_i,d<P_i $$
$$ c = c-P_i $$
$$ d \geq P_{i+1},c<P_{i+1} $$
$$ d = d-P_{i+1} $$

由此可以得出 $P_i > P_{i+1}$。

所以我们直接设这个序列为单调递减然后做背包即可，转移方程大家应该都会。

需要注意赋初值它共同选择预算最多就是 $\min(A,B)$，把合法的赋值为 $0$，其它的不合法状态无法转移。

最终答案即为 $\max\limits_{j\leq A,k\leq B} dp_{0,j,k}$。

::::

::::success[时间复杂度]

$\mathcal{O}(nAB\min(A,B))$。

::::

::::success[Code]

```cpp
/*
Coder:Magus
-static -std=c++14 -O2 -Wall -Wl,--stack=2147483647 -Wshadow
多测要清空！清空！清空！
风が私を呼んでいる
*/
#include<bits/stdc++.h>
#define FastIO ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
#define int long long
#define I using
#define AK namespace
#define CSPS2026 std
I AK CSPS2026;
const int maxn=2e2+10,maxm=1e3+10,mod=998244353,inf=1e18;
int t,n,m,x,y,z,u,v,w,ans,dp[maxn][maxn][maxn];
struct node
{
	int c,u,v;
}arr[maxn];
bool cmp(node x,node y)
{
	return x.c>y.c;
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	FastIO;
	cin>>n>>x>>y;
	for(int i=1;i<=n;i++)cin>>arr[i].c>>arr[i].u>>arr[i].v;
	for(int i=0;i<=n;i++)for(int j=0;j<=n;j++)for(int k=0;k<=n;k++)dp[i][j][k]=-inf; 
	sort(arr+1,arr+n+1,cmp);
	for(int i=0;i<=min(x,y);i++)dp[i][x-i][y-i]=0;
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<=min(x,y);j++)
		{
			for(int k=0;k+j<=x;k++)
			{
				for(int l=0;l+j<=y;l++)
				{
					if(dp[j][k][l]==-inf)continue;
					if(j>=arr[i].c)dp[j-arr[i].c][k][l]=max(dp[j-arr[i].c][k][l],dp[j][k][l]+arr[i].u+arr[i].v);
					if(l<arr[i].c and arr[i].c<=k)dp[j][k-arr[i].c][l]=max(dp[j][k-arr[i].c][l],dp[j][k][l]+arr[i].u);
					if(k<arr[i].c and arr[i].c<=l)dp[j][k][l-arr[i].c]=max(dp[j][k][l-arr[i].c],dp[j][k][l]+arr[i].v);
				}
			}
		}
	}
	for(int i=0;i<=x;i++)for(int j=0;j<=y;j++)ans=max(ans,dp[0][i][j]);
	cout<<ans;
	return 0;
}
/*
出好的题！
覆知盖点广识，题着切有目实合的际景背，解较比然自法。
出给题赞点人！
更的要据重是数正本基确，符一合好道的本题标准基！

Calm down and trust yourself, control the match in your pace.

有没有一种可能这是个贪？
考虑已经确定了前 i 个元素，第 i+1 个元素应该是什么
此时两个人所花的钱数也已经被记录... 
应该没可能
显然 A=B 为 01 背包 
设 dp[i][j][k] 表示已经确定好前 i 个元素，Alice 花了 j，Bob 花了 k 
对未选中的元素做背包，将 Alice 买的最大值和 Bob 买的最大值以及他们相应的元素统计出来 
显然地，两个的交集中的元素可以先选出来，因为早选晚选都不会影响它们的选择性
因为 n<=200 3s 它甚至能让你 O(n^4) 甚至 O(n^5)？ 
是不是可以一直重复地做这个过程直到不能再选了呢？ 
不确定啊，有可能存在一种反例，它们的交集为空集
还有没有一种可能，在你第一次选完所有的交集之后所有要选的交集都已经确定了
好像确实是这样的，是不是饭堂了
那么我们就要在独立的那些元素里面做决策
啧
有点愤怒了，并没有得到有用结论
一个问题，当 A > B 时，是否可以将 Bob 中的元素全部选中，并保证它们一定是最优的呢？
错误的。
重新看一下刚才的结论
显然地，两个的交集中的元素可以先选出来，因为早选晚选都不会影响它们的选择性
最后序列长成啥样子？ 
两人都买的可以放在前面，后面是独立的
独立的可以怎么放呢？设商品价格为 x，那么需要满足的是 a<x<=b 或 b<x<=a，其中 a，b 表示当前钱数
那么是否存在一种放法在不影响的前提下有规律呢，找到这个就可以背包了 
独立的阶段形式如下：
AA... BB...
我们不关心连续段内的排列方式，可以随便排 
在 AB 交界处一定是如下的操作：
a>=c,b<c
a-=c
b>=d,a<d
所以是 c>d
所以 ，它可以是单减的 
那么可以列出一个状态
设 dp[i][j][k] 表示共同购买 i 元，独立阶段 Alice 花 j 元，Bob 花 k 元的答案
改一下，预算还剩 i/j/k 元，直接转移即可 
最终答案即为 max dp[0][j][k]
*/
```

::::
