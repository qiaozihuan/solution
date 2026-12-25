### 题意

将长度为 $n$ 的正数序列 $a$ 任意重排后对每一种方案的最大前缀和求和。

$1\le n\le 20$。

### 分析

感觉此题的难点在于想到状态定义。还是我太菜了？

我们钦定产生最大前缀和的位置为第一次出现的位置，令其为 $p$，并把序列分为 $1$ 到 $p$ 与 $p+1$ 到 $n$ 两段。那么第一段中所有其他前缀和必定小于序列和，称其为条件一；第二段中所有前缀和不大于 $0$，称其为条件二。所以我们的思路可以是枚举这两段，将其拼接起来。

具体地，令 $f_S$ 为用 $S$ 中元素组成的序列中满足第一个条件的数量，$g_S$ 为第二个条件。可以发现 $g$ 是易于 $O(n)$ 转移的，难点在于 $f$ 的转移。稍加观察发现 $f_S$ 也可表示用 $S$ 中元素组成的序列，使得除了序列和，其他的前缀和都必须大于 $0$，这种序列的个数（考虑满足条件一序列的后缀都大于 $0$，翻转即可）。这样就可以与 $g_S$  类似地定义出 $h_S$，代表所有前缀大于 $0$ 的个数。然后 $f$ 也可以由 $h$ 的值 $O(n)$ 转移了。最后再枚举产生贡献的集合即可。时间复杂度 $O(n2^n)$，空间复杂度 $O(2^n)$。

### 代码

```cpp
//代码写得很清楚，注意代码中 f 和 h 的意义颠倒过来了。
#include<bits/stdc++.h>
using namespace std;
using LL=long long;
const int N=21,mod=998244353;
int n,a[N],f[1<<N],g[1<<N],h[1<<N];
LL sum[1<<N];
int main() {
	scanf("%d",&n);
	for (int i=0;i<n;i++) scanf("%d",&a[i]);
	for (int S=0;S<(1<<n);S++) {
		for (int i=0;i<n;i++) if ((S>>i)&1) sum[S]+=a[i];
	}
	g[0]=1;
	for (int S=1;S<(1<<n);S++) {
		if (__builtin_popcount(S)==1) {
			f[S]=(sum[S]>0),g[S]=(sum[S]<=0),h[S]=1;
			continue;
		}
		for (int i=0;i<n;i++) {
			if ((S>>i)&1) {
				f[S]=(f[S]+1ll*(sum[S]>0)*f[S^(1<<i)])%mod;
				g[S]=(g[S]+1ll*(sum[S]<=0)*g[S^(1<<i)])%mod;
				h[S]=(h[S]+f[S^(1<<i)])%mod;
			}
		}
	}
	int ans=0;
	for (int S=1;S<(1<<n);S++) {
		ans=(ans+1ll*sum[S]%mod*h[S]%mod*g[((1<<n)-1)^S])%mod;
	}
	printf("%d",(ans+mod)%mod);
	return 0;
}
```
