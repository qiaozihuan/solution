### 题目大意

由于最后所有格子被刷满，两格最短路径必为其**曼哈顿距离**。题目即求每走一格，它与连通块内的格子间距离都为曼哈顿距离的方案数。

### 转化

考虑粉刷过程中的连通块会长什么样。

易想到这个块必然是一个**凸**的图形（若有凹陷则进凹处的两拐角不符合题意），进一步地，我们发现这个连通块的边缘必然是平整的，不会有“崎岖不平的”不规则突起（如下图红色部分）。

原因是考虑从连通块拓展出去一步时（如图箭头），橙色圈起来的部分必然会演化成一个个小的凹部。同时我们还注意到，拓展出去一步后我们只能贴着已有的边行走（即不能走成红色箭头，会导致出现新的突起）。

![](https://cdn.luogu.com.cn/upload/image_hosting/mignbr7s.webp)

更进一步，当出现一个 corner 时，你只能将其填充完整，直到形成一个完整的矩形，此时你可以任意选一个方向走一步并重复上述规则（由此可知上图从一边中间走出去也是不合法的）。于是题意转化为：**初始 $1 \times 1$，每次长 $+1$ 或宽 $+1$，直到拓展为 $n \times m$**。

### 统计

这是一个经典的计数，相当于要安排 $n-1$ 个长 $+1$ 和 $m-1$ 个宽 $+1$，答案即为：

$$
\dbinom{n+m-2}{n-1}
$$

这个式子的任意一种方案，长宽拓展顺序确定，必确定一个唯一的起点。

同时要注意最开始对于长、宽，都可以往任意方向走（$n > 1$ 或 $m > 1$ 时），在上述式子的基础上再乘二（长 $n > 1$）乘二（宽 $m > 1$）即可。

时间复杂度 $O(n+ \log P)$，瓶颈在于预处理阶乘及其逆元，其中 $P$ 是模数等于 $10^9+7$。

### Code

献上丑陋的代码。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5,P=1e9+7;
int fac[N],ifac[N];
inline int ksm(int a,int e)
{
	int res=1;
	for(;e;e>>=1,a=a*a%P)
		if(e&1) res=res*a%P;
	return res;
}
inline int C(int a,int b)
{
	return fac[b]*ifac[a]%P*ifac[b-a]%P;
}
inline void Solve()
{
	int n,m;cin>>n>>m;
	cout<<(n==1?1ll:2ll)*(m==1?1ll:2ll)*C(n-1,n+m-2)%P<<'\n';
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);

	fac[1]=1;
	for(int i=2;i<N;i++) fac[i]=fac[i-1]*i%P;
	ifac[N-1]=ksm(fac[N-1],P-2);
	for(int i=N-2;i>=1;i--) ifac[i]=ifac[i+1]*(i+1)%P;
	fac[0]=ifac[0]=1;
	int CSN;cin>>CSN;
	while(CSN--) Solve();
	return 0;
}
```
