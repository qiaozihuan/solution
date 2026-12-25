## 前言

模拟赛里遇见了这个题，被出题人爆标了，记录一下。

## 思路

把二分对应的树建立出来，对于某个点 $p$，从根出发往右边走了 $a_p$ 步，往左边走了 $b_p$ 步，此时相当于钦定了 $a_p$ 个位置的值比 $p$ 的小，有 $b_p$ 个位置的值比 $p$ 的大，那么最后第 $p$ 个房间有宝藏且被二分出来的方案数即为：$\frac{(k-1)!}{(k-1-a_p)!}\times\frac{(n-k)!}{(n-k-b_p)!}\times(n-a_p-b_p-1)!=(k-1)!\times(n-k)!\times\binom{n-a_p-b_p-1}{k-1-a_p}$。问题相当于计算 $\binom{n-a_p-b_p-1}{k-1-a_p}$ 的和。

考虑给每个点重新编一个号，在二进制下，每往左走一次就在最高位之前加入一个 $1$，否则加入 $0$，此时我们发现，对于深度为 $i$ 的点（根深度为 $0$）来说，$a_p$ 就是新编号二进制下后 $i$ 位 $0$ 的个数，且编号的并集为 $[0,\min(2^i-1,n-2^i+1)]$，证明归纳即可。

设整颗树最大深度为 $h=\lfloor\log n\rfloor$，考虑对每个深度 $x$ 进行计算贡献。

若 $x<h$，则编号在 $[0,2^x-1]$ 中，直接枚举编号内有多少个 $0$，则贡献为 $\sum\limits_{i=0}^{x}\binom{x}{i}\binom{n-x-1}{k-1-i}$，用范德蒙德卷积即可化简为 $\binom{n-1}{k-1}$。

若 $x=h$，则编号在 $[0,n-2^x+1]$ 中，把这段区间拆分为 $O(h)$ 个 $[p,p+2^q-1]$，此时前 $h-q$ 位是固定的，后 $q$ 位可以随便乱填，类似枚举后 $q$ 位有多少个 $0$，设前 $x-q$ 位有 $cnt$ 个 $0$，则贡献为 $\sum\limits_{i=0}^{q}\binom{q}{i}\binom{n-h-1}{k-1-i-cnt}$，用范德蒙德卷积即可化简为 $\binom{n-h+q-1}{k-1-cnt}$。

复杂度 $O(n+q\log n)$，非常好写。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e6+60,mod = 998244353;
inline int qpow(int x,int y)
{
	int res = 1;
	while(y)
	{
		if(y&1) res = 1ll*res*x%mod;
		y>>=1;
		x = 1ll*x*x%mod;
	}
	return res;
}
int fac[N],inv[N];
inline void init()
{
	fac[0] = inv[0] = 1;
	for(int i = 1;i<N;i++)
		fac[i] = 1ll*fac[i-1]*i%mod;
	inv[N-1] = qpow(fac[N-1],mod-2);
	for(int i = N-2;i;i--)
		inv[i] = 1ll*inv[i+1]*(i+1)%mod;
}
inline int c(int x,int y){if(x<0||y<0||x<y)return 0;return 1ll*fac[x]*inv[y]%mod*inv[x-y]%mod;}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	init();
	int q;cin>>q;
	while(q--)
	{
		int n,k;cin>>n>>k;
		int h = __lg(n);
		int ans = 1ll*h*c(n-1,k-1)%mod,cnt = 0;
		for(int i = h-1;~i;i--)
			if((n>>i)&1)
			{
				cnt++;
				(ans+=c(n-h+i-1,k-1-cnt))%=mod;
				cnt--;
			}
			else cnt++;
		(ans+=c(n-h-1,k-1-cnt))%=mod;
		cout<<1ll*ans*fac[k-1]%mod*fac[n-k]%mod<<'\n';
	}
	return 0;
}
```
