- [原题链接。](https://www.luogu.com.cn/problem/P11444)

---

套路地，我们考虑求出 $f_{l,r}$ 表示把区间 $[l,r]$ **删完**能得到的最大贡献。之后我们再做一个简单的线性 dp 就能求出操作区间 $[1,n]$（可以不删完）能得到的最大贡献。

在删除区间 $[l,r]$ 的若干次操作中，我们可以认为最后一次删除操作一定包含 $a_l$ 这个元素，因为如果不包含且最后一次删除操作包含的下标最小的元素是 $a_x$，那么区间 $[l,x-1]$ 和 区间 $[x,r]$ 的删除一定是独立的，于是我们可以将区间 $[l,r]$ 的最后一次删除操作调整成区间 $[l,x-1]$ 的最后一次删除操作。一直调整总能使最后一次删除操作一定包含 $a_l$。

假设最后一次删除操作包含的元素为 $a_{p_1=l},a_{p_2},\dots,a_{p_k}$，其中 $k \in [X_{\min},X_{\max}]$。那么我们可以用 $k^2+ \sum\limits_{i=1}^{k-1}f_{p_i+1,p_{i+1}-1}+f_{p_k+1,r}$ 来更新 $f_{l,r}$。一个暴力的想法是对每个 $[l,r]$ 做一遍线性 dp 来实现这个转移，但那样复杂度高达 $O(n^5)$ ，无法接受。

注意到当 $k \ge 2$ 时，我们在转移 $f_{l,r}$ 时选取的任意一个长为 $k$ 的子序列，都可以看作转移 $f_{p_2,r}$ 时选取的一个长度为 $k-1$ 的子序列加上 $a_l$。于是我们更改状态的定义为 $f_{l,r,x}$ 表示将区间 $[l,r]$ 删至只剩 $x$ 个 $a_l$ 的最大贡献，有转移：

- $f_{l,r,x} \gets f_{k,r,x-1}+f_{l+1,k-1,0} (k \in [l+1,r],a_k=a_l,x \ge 1)$。

- $f_{l,r,1} \gets f_{l+1,r,0}$（特殊处理 $k=1$）。

- $f_{l,r,0} \gets f_{l,r,x} + x^2 (x \in [X_{\min},X_{\max}])$。

于是这道题解决完毕，时间复杂度 $O(n^4)$。


```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=110,inf=1e9;
int n,L,R,a[N],g[N],f[N][N][N];
inline void chkmax(int &x,int y){x=max(x,y);}
int main()
{
	memset(f,0xcf,sizeof f);
	scanf("%d",&n);
	for(int i=1;i<=n;i++) scanf("%d",&a[i]);
	scanf("%d%d",&L,&R);
	for(int i=1;i<=n+1;i++) f[i][i][0]=(L==1?1:-inf),f[i][i][1]=f[i][i-1][0]=0;
	for(int len=2;len<=n;len++)
		for(int l=1;l+len-1<=n;l++)
		{
			int r=l+len-1;
			f[l][r][1]=f[l+1][r][0];
			for(int k=l+1;k<=r;k++) if(a[k]==a[l])
				for(int x=1;x<=r-l+1;x++) chkmax(f[l][r][x],f[k][r][x-1]+f[l+1][k-1][0]);
			for(int x=L;x<=R;x++) chkmax(f[l][r][0],f[l][r][x]+x*x);
		}
	for(int i=1;i<=n;i++)
	{
		g[i]=g[i-1];
		for(int j=i;j>=1;j--) chkmax(g[i],g[j-1]+f[j][i][0]);
	}
	printf("%d",g[n]);
	return 0;
}
```
