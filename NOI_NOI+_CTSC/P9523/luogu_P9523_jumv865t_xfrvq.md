区间 dp。设 $f_{l,r}$：屏幕上输入 $S_{l\cdots r}$ 的最小代价。

最重要的剪贴转移：假设 $[l,r]\subsetneq[x,y]$，在 $[x,y]$ 中无交出现了 $k$ 次，转移：

$$f_{x,y}\gets f_{l,r}+(y-x+1-k(r-l+1))A+B+kC$$

这样转移总量太大，但我们可以钦定 $y=r$，$[x,r]$ 是满足 $[l,r]$ 出现 $k$ 次最大 $x$。然后加上转移 $f_[l,r]\gets\min\{f(l,r-1),f(l+1,r)\}+A$。

由于 $[l,r]$ 最多出现 $\dfrac n{r-l+1}$ 次，现在转移只会有 $O(n^2\ln n)$ 次。

现在还需要对 $[l,r]$ 找到所有 $x,k$。只需要求 $P_{l,r}$ 代表 $[l,r]$ 上次无交出现的位置右端点，然后暴力跳即可。

设 $lcs(l,r)$ 为 $S_{1\cdots l},S_{1\cdots r}$ 最长公共后缀长度。枚举 $j\lt i$，转移 $P_{i-lcs(i,j)+1\cdots i,i}\gets j$，双指针复杂度 $O(n^2)$。

由于出现位置无交，需要钦定 $lcs(l,r)\le|r-l|$。

```cpp
#include<bits/stdc++.h>
using namespace std;

using ll = long long;

const int N = 2505;

int n,f[N][N],P[N][N];
ll dp[N][N],A,B,C;
char a[N];

int main(){
	scanf("%d%s%lld%lld%lld",&n,a + 1,&A,&B,&C);
	for(int i = 1;i <= n;++i)
		for(int j = 1;j <= n;++j)
			f[i][j] = a[i] == a[j] ? min(f[i - 1][j - 1] + 1,abs(i - j)) : 0;
	memset(dp,0x3f,sizeof dp);
	for(int i = 1;i <= n;++i)
		for(int j = i - 1,k = 1;j >= 1;--j)
			for(;k <= f[i][j];++k) P[i - k + 1][i] = j;
	for(int i = 1;i <= n;++i)
		for(int l = 1,r = i;r <= n;++l,++r){
			if(l == r) dp[l][r] = A;
			else dp[l][r] = min({dp[l][r],dp[l + 1][r] + A,dp[l][r - 1] + A});
			for(int j = P[l][r],k = 2;j;j = P[j - i + 1][j],++k){
				dp[j - i + 1][r] = min(dp[j - i + 1][r],dp[l][r] + B + (r - (j - i + 1) + 1 - k * i) * A + k * C);
			}
		}
	printf("%lld\n",dp[1][n]);
	return 0;
}
```
