假定在整个打字过程中，出现在剪贴板中的字符串依次为 $S_1,...,S_k$。打字的过程可以描述为：先用 $A|S_1|$ 的代价打出 $S_1$，然后对每个 $i\in [1,k)$，找到 $S_{i+1}$ 中尽可能多且不重叠的 $S_{i}$ 子串，这些子串通过粘贴打出，其他字符仍直接打出。可以观察到其中的 DP 结构。另外，显见 $S_i$ 必须是 $S$ 的子串，这样我们需要考虑的串数量仅在 $O(n^2)$ 级别。考虑设计 DP。

设 $f(i,j)$ 表示打出 $S_{i...j}$ 且复制到剪贴板中的的最小代价。初始时设定 $f(i,j)\gets A\times (j-i+1)+B$。对每个 $(i,j)$，考虑它如何向更长的串转移。不妨设 $S_{i_1...j_1}$ 是完全出现在 $S_{i...j}$ 之后且和 $S_{i...j}$ 相等的子串中最靠前的，那么对于所有完全包含了 $[i,j_1]$ 的区间 $[l,r]$，我们可以通过复制两次 $S_{i...j}$ 来减小打出 $S_{l...r}$ 的代价。同理，不妨设 $S_{i_k...j_k}$ 是完全出现在 $S_{i_{k-1}...j_{k-1}}$ 之后且和 $S_{i...j}$ 相等的子串中最靠前的（$k\geq 2$），那么可以通过复制 $k+1$ 次 $S_{i...j}$ 来更新打出所有包含 $[i,j_k]$ 区间的最小代价。我们可以额外开一个 DP 数组 $g(i,j)$ 来优化转移，其中 $g(i,j)$ 表示利用复制功能，打出区间 $[i,j]$ 能省下的最大代价。我们按长度从小到大枚举所有区间进行 $f$ 的转移，同时进行转移 $g(i,j)\gets g(i,j-1),g(i,j)\gets g(i+1,j)$。

注意到有效的 $k\leq \dfrac{n}{j-i+1}$，所有子串转移时有效的 $k$ 的总和 $\leq n\times(\dfrac{n}{1}+\cdots+\dfrac{n}{n})=O(n^2\log n)$，在可以接受的范围内。总时间复杂度也为 $O(n^2\log n)$。

```cpp
#include<cstdio>
#include<algorithm>

using namespace std;

char s[3000];

int LCP[2600][2600];
int nxt[2600][2600];

long long dp[2600][2600],f[2600][2600];

int main()
{
	int n=0;long long A=0,B=0,C=0;scanf("%d%s%lld%lld%lld",&n,s+1,&A,&B,&C);
	for(int i=n;i>=1;i--)for(int j=n;j>=1;j--)if(s[i]==s[j])LCP[i][j]=LCP[i+1][j+1]+1;else LCP[i][j]=0;
	for(int j=0;j<=n;j++)nxt[n+1][j]=n+1;
	for(int i=n;i>=1;i--)
	{
		nxt[i][0]=i;
		for(int j=1;j<=n;j++)
		{
			nxt[i][j]=nxt[i][j-1];
			while(nxt[i][j]<=n&&!(nxt[i][j]>=i+j&&LCP[i][nxt[i][j]]>=j))nxt[i][j]++;
		}
	}
	
	for(int len=1;len<=n;len++)
	{
		for(int i=1;i+len-1<=n;i++)
		{
			int j=i+len-1;
			f[i][j]=max(max(f[i][j],f[i][j-1]),f[i+1][j]);
			dp[i][j]=A*len+B-f[i][j];
			for(int k=1,p=i;p<=n;p=nxt[p][len],k++)
			{
				f[i][p+len-1]=max(f[i][p+len-1],k*A*len-k*C-dp[i][j]);
			}
		}
	}
	printf("%lld",dp[1][n]-B);
}
```
