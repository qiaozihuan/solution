题意：问有多少个长度为 $N$ 的排列满足它由 $K$ 个极长上升序列构成。

将“由 $K$ 个极长上升序列构成”这个条件转化一下，可以得到“这个排列有 $K-1$ 个下标 $i(1 \le i<N)$，满足 $a_i>a_{i+1}$”。

再转化一下，可得“这个排列有 $N-1-(K-1) = N-K$ 个下标 $i(1 \le i<N)$ 满足 $a_i<a_{i+1}$”，问有多少个这样的长度为 $N$ 的排列。

这不就是欧拉数吗？

如果不知道欧拉数是什么可以左转至[欧拉数](https://www.luogu.com.cn/article/ipzc2dg3)。

答案就是 $\left\langle{N \atop N-K}\right\rangle$，根据欧拉数的通项公式即可在 $O(N)$ 的时间复杂度做完这个题。

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5+5,mod = 1e9+7;
int jie[N];
int inv[N];
int fast_pow(int x,int y)
{
	int ans = 1;
	while(y)
	{
		if(y&1)
		{
			ans = 1ll*ans*x%mod;
		}
		x = 1ll*x*x%mod;
		y>>=1;
	}
	return ans;
}
int C(int n,int m)
{
	return 1ll*jie[n]*inv[m]%mod*inv[n-m]%mod;
}
int main()
{
	ios_base::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int n,k;
	cin >> n >> k;
	int q = n+1;
	jie[0] = 1;
	for(int i = 1;i<=q;++i)
	{
		jie[i] = 1ll*jie[i-1]*i%mod;
	}
	inv[q] = fast_pow(jie[q],mod-2);
	for(int i = n;i>=0;--i)
	{
		inv[i] = 1ll*inv[i+1]*(i+1)%mod;
	}
	int s = n-k,ans = 0,ss = s+1;
	for(int i = 0;i<=s;++i)
	{
		int w = 1ll*C(q,i)*fast_pow(ss-i,n)%mod;
		if(i&1)
		{
			ans-=w;
			if(ans<0)
			{
				ans+=mod;
			}
		}
		else
		{
			ans+=w;
			if(ans>=mod)
			{
				ans-=mod;
			}
		}
	}
	cout << ans;
	return 0;
}
```
:::
