考虑这样一个结论：

> 所有子集异或和的数量相同，都为 $2^{n-|B|}$，其中 $|B|$ 是线性基基底的数量。

- 证明考虑我们对于所有的非基底元素都可以选或不选，我们设选出来的异或和为 $y$，显然 $y$ 可由 $x$ 表示。
- 那么线性基可以表示 $y\oplus x$ 吗？显然可以，因为线性基可以表示出 $x$，对于两者都需要的基底我们可以抵消，只有一者需要的基底可以选择。
- 所以对于任意的 $x$ 凑出来的方案不少于 $2^{n-|B|}$ 种。
- 然而线性基表示 $x$ 的方案唯一，因此对于任意的 $x$ 凑出来的方案不多于 $2^{n-|B|}$ 种。
- 证毕。

所以我们就可以把问题放在线性基上了，我们直接求出值在线性基上的排名，就可以反推出在数组中的排名。

```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
const int N=40;
const int Mod=10086;
LL n,B[N+5],Cnt=1,k,Ans;
inline void Ins(LL x)
{
	for(LL i=N;i>=0&&x;i--)
	{
		if(!(x&(1ll<<i)))continue;
		if(!B[i])
		{
			B[i]=x;
			return;
		}
		x^=B[i];
	}
	(Cnt<<=1)%=Mod;
}

int main()
{
	scanf("%lld",&n);
	for(LL i=1,x;i<=n;i++)
	{
		scanf("%lld",&x);
		Ins(x);
	}
	scanf("%lld",&k);
	for(LL i=0,j=1;i<=N;i++)
	{
		if(!B[i])continue;
		if(k&(1ll<<i))(Ans+=j)%=Mod;
		j<<=1;
	}
	printf("%lld\n",(Ans*Cnt+1)%Mod);
}
```
