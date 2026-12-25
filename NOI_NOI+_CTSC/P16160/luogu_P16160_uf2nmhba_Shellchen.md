~~upd on 2026/7/20：写的时候没发现 $f_i$ 函数要动态计算，严肃修改。~~

upd on 2026/8/2：不是动态计算，无法理解当时怎么看的。严肃修改。

首先注意到重量很小，最大只有 $300$。于是开始对脑电波：按重量分类 dp。设 $dp_{i,j}$ 表示：只考虑最小的 $i$ 种重量，占据的容量为 $j$ 的最大价值。

设 $w_i$ 为第 $i$ 小的重量，$s_{i,k}$ 为重量为第 $i$ 小的重量的物品中价值前 $k$ 大的和，$c_i$ 为重量第 $i$ 小的物品个数。则：
$$
dp_{i,j}=\max_{kw_i\le j,k\le c_i}(dp_{i-1,j-kw_i}+s_{i,k})
$$
设 $j'=j-kw_i$，$f_i(j',j)=dp_{i-1,j'}+s_{i,k}=dp_{i-1,j'}+s_{i,\frac{j-j'}{w_i}}$。则：函数 $f_i$ 满足四边形不等式。
:::info[证明]{open}
$$
\begin{aligned}
f_i(a,c)+f_i(b,d)&=dp_{i-1,a}+s_{i,\frac{c-a}{w_i}}+dp_{i-1,b}+s_{i,\frac{d-b}{w_i}}\\
&\ge dp_{i-1,a}+s_{i,\frac{d-a}{w_i}}+dp_{i-1}{b}+s_{i,\frac{c-b}{w_i}}\\
&=f_i(a,d)+f_i(b,c)
\end{aligned}
$$
至于为什么那个大于等于成立，看张图就明白了。首先消去两项 $dp$，然后：（图中省去下标的分母）

![](https://cdn.luogu.com.cn/upload/image_hosting/ksxlu8ex.png)
:::
之后，发现 $j$ 对 $w_i$ 不同余的情况是独立的，所以对于所有模 $w_i$ 的情况分别处理即可。

$f_i$ 函数支持随机访问，使用任意一种决策单调性算法即可。代码中使用简化 LARSCH 算法。

dp 复杂度 $O(sk\log k)$，加上排序是 $O(sk\log k+n\log n)$。
:::success[code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define fi first
#define se second
#define pii pair<int,int>
#define lowbit(x) ((x)&(-(x)))
#define popc(x) __builtin_popcountll(x)
#define ctz(x) __builtin_ctzll(x)
#define clz(x) __builtin_clzll(x)
#define double long double
#define sqrt(x) sqrtl(x)
#define cbrt(x) cbrtl(x)
#define pow(x,y) powl(x,y)
#define vct basic_string
const int N=1e5+10,mod=1e9+7;
int n,m;
vct<int>a[310];
int dp[310][N];
int opt[N];
int b,w,md;
int f(int i,int j)
{
	return dp[b-1][md+j*w]+(i==j?0:a[w][min(i-j,(int)a[w].size())-1]);
}
void upd(int i,int j)
{
	if(j>i) return;
	if(f(i,j)>dp[b][md+i*w]) dp[b][md+i*w]=f(i,j),opt[i]=j;
}
void solve(int l,int r)
{
	if(r-l<=1)
	{
		dp[b][md+r*w]=max(dp[b][md+r*w],dp[b-1][md+r*w]);
		return;
	}
	int mid=l+r+1>>1;
	for(int i=opt[l];i<=opt[r];i++) upd(mid,i);
	solve(l,mid);
	for(int i=l+1;i<=mid;i++) upd(r,i);
	solve(mid,r);
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	{
		int w,v;
		cin>>w>>v;
		a[w]+=v;
	}
	for(w=1;w<=300;w++) if(a[w].size())
	{
		sort(a[w].begin(),a[w].end(),greater<int>());
		for(int i=1;i<a[w].size();i++) a[w][i]+=a[w][i-1];
		b++;
		fill(dp[b],dp[b]+m+1,-1e18);
		int len=(m+w-1)/w;
		for(md=0;md<w;md++)
		{
			opt[0]=opt[len]=0;
			upd(0,0),upd(len,0);
			solve(0,len);
		}
	}
	for(int i=1;i<=m;i++) cout<<dp[b][i]<<' ';
	return 0;
}
```
:::
:::info[声明]{open}
做题的时候参考了[题解](https://www.luogu.com.cn/article/2grhx1v5)。
:::
