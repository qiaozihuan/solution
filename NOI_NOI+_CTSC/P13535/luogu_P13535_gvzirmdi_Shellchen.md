500th AC 的题一直没写题解，补一篇。

首先每次至少要买一个纪念品，所以询问次数最多是 $\frac{100\times(100-1)}2=4950<5000$。因此限制是假的。

考虑从后往前还原出 $P$，再把所有的 $P$ 补回去。

第一次显然问 $P_0-1$。现在考虑你问出了 $P_{x_1}+P_{x_2}+\cdots+P_{x_k}=w$。强化一下，要求下一次不能买到 $P_{x_1}$，那么你下一次询问的参数 $w'$ 需要保证 $w'<P_{x_1}$，且 $w'\ge P_{n-1}$（题目要求）。

放缩一下，$k\ne 1$ 的时候同时需要 $w'\ge P_{x_k}$。可以发现 $\lfloor \frac {w-1}k\rfloor$ 满足这个条件。这样就一定不会再买到 $P_{x_1}$ 了，$x_1$ 会不断增大直到 $n-1$ 了。

你现在知道 $P_{n-1}$ 了。那么如何知道前面的呢？直接往回把 $P_{n-1}$ 代入进去，又会得到一些新的方程。找到 $x_0$ 最大的方程，继续进行这个过程，不断代入已经知道的值，就能从后往前推出所有的值。

实现可以使用递归，$x_0$ 最大的方程直接在递归栈里往前找，每次递归结束后满足知道 $x_0$ 之后的所有值即可。

容易发现每个 $x_0$ 最多出现一次，且每个 $x_0$ 只会影响后面的数的购买次数，因此 $i$ 的购买次数肯定不会超过 $i$。

感觉讲的有点抽象，最好看下代码。
:::success[code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
pair<vector<signed>,int>transaction(int M);
int p[110],cnt[110];
int dfs(int w,int nw)
{
	auto t=transaction(w);
	auto a=t.first;
	w-=t.second;
	for(auto v:a) cnt[v]++;
	while(a.back()>=nw)
	{
		w-=p[a.back()];
		a.pop_back();
	}
	while(a[0]!=nw-1)
	{
		nw=dfs((w-1)/a.size(),nw);
		while(a.back()>=nw)
		{
			w-=p[a.back()];
			a.pop_back();
		}
	}
	p[a[0]]=w;
	return a[0];
}
void buy_souvenirs(signed N,int P0)
{
	dfs(P0-1,N);
	for(int i=1;i<N;i++) while(cnt[i]<i) cnt[i]++,transaction(p[i]);
}
```
:::
