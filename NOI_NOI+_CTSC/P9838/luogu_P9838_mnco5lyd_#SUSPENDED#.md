### 题目传送门

[P9839](https://www.luogu.com.cn/problem/P9838)

洛谷 NOIP2023 模拟赛 T3。

祝大家 NOIP2023 rp++。

### 分析

题意比较冗长，但只要包含某个位置的区间数算作其贡献，就比较好算了。

位置 $x$ 会被 $i \times (n-i+1)$ 个区间包含，即贡献为 $i \times (n-i+1)$。贡献是一个关于 $i$ 的二次函数，对称轴在 $[1,n]$ 的中心。

先看部分分，有 $[10^5,10^6]$ 这一档。同时限制上界和下界是很少见的，这启发我们进行数据点分治。

同时，我们发现，对于 $n \ge 2$ 的数据，由于贡献的对称性，有不少于两个最小值。启发我们找最小值的个数。发现贡献对称轴两边可以调换，优美度相同的诗内部可以排列，次数很多。当 $n > 28$ 时，最小值的个数一定超过 $10^{18}$ 个，此时算最小值即可。

根据排序不等式，如果取得最小值，一定是优美度最大的诗搭配贡献最小的位置，优美度次大的诗搭配贡献次小的位置，以此类推。

为了以亚线性的时间复杂度算出来，我们需要推出 $\displaystyle\sum_{i=1}^{x} (i \times (n-i+1))$ 的通项公式。

$$\displaystyle\sum_{i=1}^{x} (i \times (n-i+1))$$

$$=\displaystyle\sum_{i=1}^{x} (i \times (n+1) - i^2)$$

$$=(n+1)\displaystyle\sum_{i=1}^{x}i - \displaystyle\sum_{i=1}^{x} i^2$$

$$=\frac{(n+1)(x+1)x}{2} - \frac{x(x+1)(2x+1)}{6}$$

注意这里为了防止爆 ```long long```，的除二和除六应当使用逆元，事实上，对与两个常用模数 $10^9+7$ 和 $998244353$，$x = 2,3,6$ 的逆元为模数加一除 $x$。

然后，算出每种优美度为 $i$ 的诗有 $\lfloor \frac{n+2^{i-1}}{2^i} \rfloor$ 个。

由于要枚举每种优美度的诗，这里的时间复杂度为 $O(\log{n})$。

对于 $n \le 28$ 的数据，可以进行 DP。发现优美度一定只有最多 $5$ 种取值，不妨把它们出现的次数都记下来，再记下权值，就是一个六维的 DP 数组，计算权值最大为 $5982$，在 $n = 28$ 且 $k = 10^{18}$ 时取得。

发现很多权值都是取不到的，也就是定义了很多无用状态，所以此时记忆化搜索会更快。

这里的时间复杂度相当于实际访问的状态数。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace IO
{
	#ifdef ONLINE_JUDGE
	constexpr int fsize = 1<<24;
	#define getchar() ((IO::si!=IO::ti||(IO::ti=(IO::si=IO::input)+fread(IO::input,1,IO::fsize,stdin))),IO::si!=IO::ti?*(IO::si++):EOF)
	#define putchar(c) ((IO::out.so!=IO::out.to||(fwrite(IO::out.output,1,IO::fsize,stdout),IO::out.so=IO::out.output)),*(IO::out.so++)=c)
	char input[fsize],*si = input,*ti = input;
	struct output_stream
	{
		char output[fsize],*so = output,*to = output + fsize;
		inline ~output_stream()
		{
			if(so == output) return;
			fwrite(output,1,so-output,stdout);
			so = output;
		}
	}out;
	#endif
	template<typename T = int>inline T read()
	{
		int c = getchar(),p = 1;
		T x = 0;
		while(c < 48||c > 57)
		{
			if(c == 45) p = -1;
			c = getchar();
		}
		while(48 <= c&&c <= 57)
		{
			x = (x<<3)+(x<<1)+(c^48);
			c = getchar();
		}
		return x*p;
	}
	template<typename T>inline void write(T x)
	{
		static int c[40],cnt = 0;
		if(x < 0) putchar(45),x = -x;
		if(!x) putchar(48);
		while(x) c[++cnt] = x%10^48,x /= 10;
		while(cnt) putchar(c[cnt--]);
	}
}
using IO::read;
using IO::write;
#define F(i,a,b) for(register int i=a;i<=b;++i)
#define D(i,a,b) for(register int i=a;i>=b;--i)
#define ull unsigned long long
#define ll long long
#define pii pair<int,int>
#define fi first
#define se second
#define debug(x) cerr<<#x<<'='<<x<<'\n'
constexpr int mod = 998244353;
constexpr int p2 = (mod + 1) >> 1,p6 = (mod + 1) / 6;
constexpr void add(ll &x,ll y) {(x += y) >= mod&&(x -= mod);}
int dp[15][8][5][3][2][6000],t,w;
ll fac[20],cnt[70],n,k;
int dfs(int a,int b,int c,int d,int e,int v)
{
	if(a < 0||b < 0||c < 0||d < 0||e < 0||v < 0) return 0;
	int &u = dp[a][b][c][d][e][v]; 
	if(~u) return u;
	int l = a+b+c+d+e;
	l = l * (n-l+1);
	return u = dfs(a-1,b,c,d,e,v-l)+dfs(a,b-1,c,d,e,v-2*l)+dfs(a,b,c-1,d,e,v-3*l)+dfs(a,b,c,d-1,e,v-4*l)+dfs(a,b,c,d,e-1,v-5*l);
}
inline ll calc(ll x)
{
	x %= mod;
	return x * (x+1) % mod * ((n+1) % mod * p2 % mod - (x<<1|1) * p6 % mod + mod) % mod;
}
int main()
{
	t = read();
	fac[0] = fac[1] = 1;
	F(i,2,16) fac[i] = fac[i-1] * i;
	while(t--)
	{
		n = read<ll>(),k = read<ll>();
		w = 0;
		while((1ll<<w) <= n) ++w;
		F(i,1,w) cnt[i] = (n+(1ll<<(i-1)))>>i;
		F(i,w+1,64) cnt[i] = 0;
		if(n <= 28)
		{
			F(i,1,w) k = (k - 1) / fac[cnt[i]] + 1;
			memset(dp,0xff,sizeof(dp));
			dp[0][0][0][0][0][0] = 1;
			F(i,1,5982) 
			{
				k -= dfs(cnt[1],cnt[2],cnt[3],cnt[4],cnt[5],i);	
				if(k <= 0) 
				{
					write(i);
					break;
				}
			}
		}
		else
		{
			ll l = 1,r = n,ret = 0;
			D(i,w,2)
			{
				ll s1 = cnt[i] >> 1,s2 = (cnt[i] + 1) >> 1;
				if(l-1 < n-r) swap(s1,s2);
				add(ret,i*(calc(l+s1-1)-calc(l-1)+calc(r)-calc(r-s2)+mod+mod)%mod);
				l += s1,r -= s2;
			}
			add(ret,calc(r)),add(ret,mod - calc(l-1));
			write(ret);
		}
		putchar(10);
	}
	return 0;
}
```
