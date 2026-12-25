最开始读成只有在 $n$ 个点当中的点才可以遮挡的题意，想了好久不会，写了一个随机化发现读错题了，改了改还是过不去（拼尽全力只能得 80 分），然后冷静下来思考正解，发现很简单，看题解发现题解复杂度怎么这么劣？反正整个过程就很逆天。

## 思路

下文称 $n$ 的点的下标为 $(a_i,b_i)$。

能被看到当且仅当 $\gcd(a_i-x,b_i-y)=1$，证明可以考虑这两个数在某个质数 $p$ 下的次方数进行讨论。

接下来可以将 $[\gcd(a_i-x,b_i-y)=1]$ 的条件转化为 $\sum_{d|\gcd(a_i-x,b_i-y)} \mu(d)$，接下来枚举 $d$ 和 $i$，问题就转化为了将 $x \equiv a_i \pmod d,y \equiv b_i \pmod d$ 的 $(x,y)$ 加上 $\mu(d)$。

发现当 $d$ 较小的时候可以将 $a_i,b_i$ 相同的压缩下来一起更新，而 $d$ 较大的时候直接更新复杂度就比较小。于是这样做就是对的了。下面是复杂度分析。

当 $d^2 \le n$ 即 $d \le \sqrt{n}$ 的时候压缩下来更新，复杂度是 $\mathcal O(n^2\sqrt{n})$。当 $d > \sqrt{n}$ 的时候直接更新，复杂度是 $\mathcal O(n \sum_{d=\sqrt{n}}^n (\frac{n}{d})^2)$。

考虑枚举 $\lfloor \log_2 d\rfloor$，设 $m=\lfloor \log_2 n \rfloor$，$\mathcal O\left(\sum_{d=\sqrt{n}}^n \dfrac{1}{d^2}\right)=\mathcal O(\sum_{i=m/2}^m 2^i \cdot \dfrac{1}{(2^i)^2})=\mathcal O(\sum_{i=m/2}^m 2^{-i})$。根据等比数列求和，后面的值为 $\mathcal O(2^{-\frac{m}{2}})=\mathcal O(\dfrac{1}{\sqrt{n}})$。所以 $d > \sqrt{n}$ 的复杂度也是 $\mathcal O(n^2 \sqrt{n})$ 的。应该比题解的复杂度要好一些。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int tot=0,pr[2010];
bool vis[2010];
int miu[2010];
void init()
{
	miu[1]=1;
	for(int i=2; i<=2000; ++i)
	{
		if(!vis[i]) pr[++tot]=i,miu[i]=-1;
		for(int j=1; j<=tot && i*pr[j]<=2000; ++j)
		{
			vis[i*pr[j]]=1;
			if(i%pr[j]==0) { miu[i*pr[j]]=0; break; }
			miu[i*pr[j]]=-miu[i];
		}
	}
}
int X,Y,n;
int x[2010],y[2010];
int ans[2010][2010];
int cnt[55][55];
int main()
{
	init();
	cin>>X>>Y>>n;
	for(int i=1; i<=n; ++i) cin>>x[i]>>y[i];
	for(int d=1; d<=50; ++d)
	{
		if(miu[d]==0) continue;
		memset(cnt,0,sizeof(cnt));
		for(int i=1; i<=n; ++i) ++cnt[x[i]%d][y[i]%d];
		for(int i=1,ii=1%d; i<=X; ++i)
		{
			for(int j=1,jj=1%d; j<=Y; ++j)
			{
				ans[i][j]+=cnt[ii][jj]*miu[d];
				jj=(jj==d-1?0:jj+1);
			}
			ii=(ii==d-1?0:ii+1);
		}
	}
	for(int d=51; d<=2000; ++d)
	{
		if(miu[d]==0) continue;
		for(int i=1; i<=n; ++i)
		{
			for(int j=x[i]%d; j<=X; j+=d)
			{
				for(int k=y[i]%d; k<=Y; k+=d) ans[j][k]+=miu[d];
			}
		}
	}
	int sum=0;
	for(int i=1; i<=2000; ++i) sum+=miu[i];
	for(int i=1; i<=n; ++i) ans[x[i]][y[i]]-=sum-1;
	int aans=0;
	for(int i=1; i<=X; ++i)
	{
		for(int j=1; j<=Y; ++j) aans=max(aans,ans[i][j]);
	}
	cout<<aans;
	return 0;
}
```
