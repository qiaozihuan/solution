省选集训时的题，现在才来补一下。

**简要题意：** 求相邻边支配集 $\mathrm{LDS}$ 最小值，$n\le 5\times 10^6,V\le 21$。

**分析：**

- **$\texttt{Dilworth}$ 定理：** 最长链 $=$ 最小反链覆盖。

​	对应到此题，$\mathrm{LDS}$ 相当于 $\mathrm{LNDS}$（最长不下降子序列）最小覆盖。

最小覆盖就是要让个数尽可能少，那么对于一些 $\mathrm{LNDS}$，我们肯定贪心地尽可能选择能接上的接上去，于是我们要关注这些子序列的结尾，并且不难发现在这个贪心思路下，所有的结尾都是不同的，于是可以用一个 $2^V$ 的状态表示所有的 $\mathrm{LNDS}$ 结尾，那么可以构想一个 $\mathrm{dp}$。

定义 $f_{i,S}$ 表示考虑前 $i$ 个数，选择一些数后其构成的 $\mathrm{LNDS}$ 状态是 $S$ 是否可行，那么如果可行，此时的最小覆盖就是 $\mathrm{popcount}(S)$。转移是简单的，从 $f_{i,S}$ 转移时分选/不选 $a_{i+1}$，转移到 $f_{i+1,\mathrm{trans}(S,a_{i+1})}$ 和 $f_{i+2,\mathrm{trans}(S,a_{i+2})}$ 可以做到 $O(n2^V)$，不能通过。

考虑优化，其实我们可以不关注在某个阶段某个状态是否可行，转而关注每个状态最多能走到哪个阶段，于是可以定义 $f_{S}=i$ 表示状态 $S$ 可以在前 $i$ 个数中被得到，转移则是类似的，可以发现在原来的 $\mathrm{dp}$ 中每个状态只能由更小的的状态转移得到，因此处理到状态 $S$，则暴力向后拓展看看 $f_S$ 能取到多大，然后更新其他状态即可。

代码：

```c++
#include <iostream>
#include <cstring>
#include <algorithm>

using namespace std;

const int N=5000010;
template<class T>void Max(T &x,T y) { if (y>x) x=y; }
template<class T>void Min(T &x,T y) { if (y<x) x=y; }
int n,m;
int a[N];
int trans[1<<21][21];
int ppc[1<<21];
int f[1<<21];

string print(int x) { string s=""; for (int i=0;i<m;i++) s+='0'+((x>>i)&1);return s; }

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	
	cin >> n;
	for (int i=1;i<=n;i++)
	{
		cin >> a[i];
		m=max(m,a[i]);
		a[i]--;
	}
	
	for (int S=1;S<(1<<m);S++) ppc[S]=ppc[S>>1]+(S&1);
	
	for (int S=0;S<(1<<m);S++)
	{
		for (int i=0;i<m;i++)
		{
			int x=S;
			for (int k=i;k>=0;k--)
			{
				if ((S>>k)&1) 
				{
					x^=(1<<k);
					break;
				}
			}
			x|=(1<<i);
			trans[S][i]=x;
			//cout << print(S) << " " << i << " " << print(trans[S][i]) << "\n";
		} 
	}
	
	int ans=1e9;
	for (int S=0;S<(1<<m);S++)
	{
		for (int i=0;i<m;i++) 
		{
			if ((S>>i)&1)
			{
				Max(f[S],f[S^(1<<i)]); //取到子集
			}
		}
		while (f[S]<n-1)
		{
			if ((S>>a[f[S]+2])&1) f[S]+=2;
			else if ((S>>a[f[S]+1])&1) f[S]++;
			else break;
		}
		if (f[S]>=n-1) Min(ans,ppc[S]);
		else
		{
			int x=f[S];
			Max(f[trans[S][a[x+1]]],f[S]+1);
			Max(f[trans[S][a[x+2]]],f[S]+2);
		} 
	}
	cout << ans << "\n";
	
	return 0;
}
```
