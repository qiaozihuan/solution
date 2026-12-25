考虑如下事实：

$x\gets x\times 2 + 1 + 1$ 操作次数不如 $x\gets (x + 1) \times 2$ 优秀，因此考虑求出最大的 $k$ 满足 $x\times2^k\le y$。

我们要增加 $y-x\times2^k$，可以分成两部分，一部分是每次增加 $2^k$，这个直接单独算，剩下的记作 $rest$，显然操作次数为 $\operatorname{popcount}(rest)$。

但是 $y$ 可以增加，所以我们令 $f(x)=\min\limits_i\{i+\operatorname{popcount}(x+i)\}$。

显然，$i\le\operatorname{popcount}(x)$，于是我们有 $O(T\log V)$ 的做法。

注意到每次 $i$ 都是会消掉 $x$ 最后一个 $1$，所以 $i$ 每次可以直接增加 $\operatorname{lowbit}(x)$，这样就是 $O(T\log\log V)$ 的。

考虑正解。

在后六位由 `111111` 变为 `000000` 后，下一次增加 $\operatorname(x)$ 至少为 $64$，这是不优的，因此，如果我们不考虑后六位的进位，那么后六位是独立的，预处理出来即可，然后考虑进位的话只有一种方案，直接算就行了。

这样做是 $O(T+\log^2 V)$ 的。

另外，不要忘记还有一种方案为 $k+1+2x-y$。

:::info[code]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
ll w[64];
void init(int c,int t){
	for(ll i=0;i<64;++i){
		w[i]=__builtin_popcountll(i);
		for(ll j=0;i+j<64;++j) w[i]=min(w[i],j+__builtin_popcountll(i+j));
	}
	return;
}
ll f(ll x){ return min(__builtin_popcountll(x>>6)+w[x&63],64-(x&63)+__builtin_popcountll(x+64-(x&63))); }
ll binary(ll x,ll y){
	ll k=__lg(y)-__lg(x);
	if((x<<k)>y) --k;
	return min((k?f((y-(x<<k))&((1ll<<k)-1)):0)+((y-(x<<k))>>k)+k,k+1+(x<<k+1)-y);
}
```
:::
