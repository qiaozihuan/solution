一道很好的区间 dp 题！

这题 $n=50$ 的数据范围，以及删除后区间会发生合并的操作过程，可以让我们想到使用区间 dp 解决问题。

考虑记录答案。令 $f_{l,r}$ 表示将区间 $[l,r]$ 删干净的方案数，那么答案即为 $f_{1,n}$。

考虑删除整个区间的过程。我们可以枚举最后一步删除了下标为 $p_1,p_2,\cdots,p_k$ 的数，那么整个区间被这些下标分成了若干子区间。那么我们的步骤必然是：删除区间 $[p_1+1,p_2-1],[p_2+1,p_3-1],\cdots,[p_{n-1}+1,p_n-1]$，最后删除 $p_1,p_2,\cdots,p_n$。

所以很自然的需要记录第二个 dp 数组。令 $g_{l,r}$ 表示将 $[l,r]$ 删到只剩下与 $a_l$ 值相同的元素，并且 $a_l$ 和 $a_r$ **必须保留**的方案数。所以 $g$ 数组在 $a_l\neq a_r$ 时没有意义，我们也不会用到此时的值。

现在让我来推导一下转移：

对于 $f$，因为 $a_l$ 不会被右边的数所影响，所以我们考虑 $a_l$ 是和那些东西一起删去的。考虑枚举上文中的 $p_k$ 的最大值。那么我们将操作分成两部分：删除 $[l,p_k]$ 直到只剩下 $p_1,p_2,\cdots,p_k$，以及删除 $[p_k,r]$ 中的所有元素。

令 $mid\leftarrow p_k$，于是有：

$$f_{l,r}\leftarrow g_{l,mid}\oplus f_{mid+1,r}$$

对于 $g$，我们考虑枚举 $p_1$ 的位置，那么下标在 $[l+1,p_1-1]$ 的所有数都应当先删除，然后将 $[p_1,r]$ 中所有数删到只剩下 $p_1,p_2,\cdots,p_k$。

令 $mid\leftarrow p_1$，于是有：

$$g_{l,r}\leftarrow f_{l+1,mid-1}\oplus g_{mid+1,r}$$

当然 $g_{l,r}$ 也可以通过一步删除 $p_1,p_2,\cdots,p_k$ 转移到 $f_{l,r}$。

这里的 $\oplus$ 表示合并答案，因为这里记录的 dp 内容不够完整，我将在后文补充。

我们发现，我们此时将操作分成了互不干扰的两个部分。现在我们要讲两个部分的操作合并到一起去。所以我们还需要记录当前状态下进行了多少次操作。

令 $f_{l,r,k}$ 表示用 $k$ 步将 $[l,r]$ 中的数全部删掉的方案数，$g_{l,r,k}$ 表示用 $k$ 步将 $[l,r]$ 中的数删到只剩下 $a_l,a_r$ 和其他数值等于 $a_l$ 的数的方案数。

整理转移，那么有：

$$f_{l,r,k}\leftarrow g_{l,mid,k-x-1}\times f_{mid+1,r,x}\times \binom{k}{x}$$
$$g_{l,r,k}\leftarrow f_{l+1,mid-1,x}\times g_{mid,r,k-x}\times \binom{k}{x}$$

以上能转移的前提是 $a_{mid}=a_l$。

还有 $g$ 单独转移到 $f$ 的方案：

$$f_{l,r,k}\leftarrow g_{l,r,k-1}$$

预处理组合数，然后根据式子进行 dp 即可。时间复杂度为 $O(n^5)$，但是常数非常小，可以通过。

```cpp
#include<iostream>
#include<cstdio>
using namespace std;
#define int long long
const int N=53,mod=1000000007;
int n,a[N];
int f[N][N][N],g[N][N][N];
inline void gx(int &x,int y){x+=y;while(x>=mod) x-=mod;}
int c[N][N],nxt[N];
signed main()
{
	scanf("%lld",&n);
	for(int i=1;i<=n;i++)
	{
		scanf("%lld",&a[i]);
		f[i][i][1]=g[i][i][0]=1;
		f[i][i-1][0]=1;
	}
	for(int i=0;i<=n;i++)
	{
		c[i][0]=1;
		for(int j=1;j<=i;j++) c[i][j]=(c[i-1][j-1]+c[i-1][j])%mod;
	}
	for(int r=1;r<=n;r++)
	for(int l=r-1;l>=1;l--)
	{
		if(a[l]==a[r])
		{
			for(int k=0;k<=n;k++)
			for(int mid=l+1;mid<=r;mid++)
			if(a[l]==a[mid])
			{
				for(int x=0;x<=k;x++)
				gx(g[l][r][k],f[l+1][mid-1][x]*g[mid][r][k-x]%mod*c[k][x]%mod);
			}
		}
		for(int k=0;k<=n;k++)
		for(int mid=l;mid<r;mid++)
		if(a[l]==a[mid])
		{
			for(int x=0;x<k;x++)
			gx(f[l][r][k],g[l][mid][k-x-1]*f[mid+1][r][x]%mod*c[k][x]%mod);
		}
		for(int k=1;k<=n;k++) gx(f[l][r][k],g[l][r][k-1]);
	}
	int ans=0;
	for(int i=0;i<=n;i++) gx(ans,f[1][n][i]);
	printf("%lld\n",ans);
}
```
