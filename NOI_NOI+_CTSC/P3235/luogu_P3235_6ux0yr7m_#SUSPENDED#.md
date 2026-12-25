看到博弈论，想到用 SG 值求解。

多堆石头把所有的 SG 值按位异或即可，考虑预处理一堆石头的 SG 值。

对于 $SG_{i}$，考虑分成 $x$ 堆，有 $i \bmod x$ 堆 $\lfloor \frac{i}{x} \rfloor +1$ 个的和 $(x-i \bmod x)$ 堆 $\lfloor \frac{i}{x} \rfloor$ 个的。但我们只关心奇偶性，奇数个异或个数，偶数个异或零即可。

但这样时间复杂度是 $O(N^2)$，无法通过。

考虑整除分块，整除的余数不变，余数只关心奇偶性，所以当整除段 $l < r$ 时，在处理 $x=l$ 之外额外处理一下 $x=l+1$ 即可。

代码异常简短。

```cpp
#include<bits/stdc++.h>
using namespace std;
int sg[100010],t,m,n,ret,l,x;
bitset<64> a;
int main(){
	scanf("%d%d",&t,&m);
	for(int i=m;i<=100000;++i){
		l=2,a.set();
		while(l<=i){
			a[(i%l&1)*sg[i/l+1]^(l-i%l&1)*sg[i/l]]=0;
			if(l<i/(i/l))a[(i%(l+1)&1)*sg[i/(l+1)+1]^((l+1)-i%(l+1)&1)*sg[i/(l+1)]]=0;
			l=i/(i/l)+1;
		}
		sg[i]=a._Find_first();
	}
	while(t--){
		scanf("%d",&n),ret=0;
		while(n--)scanf("%d",&x),ret^=sg[x];
		putchar((!!ret)^48),putchar(32);
	}
}
```
