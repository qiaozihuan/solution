在[模拟赛](https://wgyhm.top/2023/07/07/7-5-%E6%A8%A1%E6%8B%9F%E8%B5%9B/)中做到的。

## Description

P8746 [蓝桥杯 2021 省 A] 分果果。

## Solution

外面枚举最小值 $minn$，考虑求最大值。

一个显然的性质是任意两个人取糖果的区间不包含。考虑两个区间 $l1<l2<r2<r1$，如果换为 $[l1,r2],[l2,r1]$ 这样的极差显然更小。

令 $f_{i,j,k}$ 表示，第 $i$ 个区间，上一个取一颗糖果的位置为 $j$，上一个取两颗糖果的位置为 $k,j\ge k$，最小为 $f_{i,j,k}$。

* 两颗糖果的位置不取，$f_{i,j,k}\leftarrow f_{i,j,k-1}$，这也说明 $f_{i,j,k}$ 关于 $k$ 单调递减。
* 在 $t\le k$ 取，$f_{i,j,k}\leftarrow \max(f_{i-1,k,t},s_j-s_t)$，把 $\max$ 中的两项当作两个关于 $t$ 的函数，可以发现两者都关于 $t$ 递减。所以取 $t$ 最大的即可。**但是注意要满足 $s_j-s_t\ge minn$**。
* 在 $k+1\le t\le j$ 之间取。这在**之后**会在第二种情况算到，所以可以**不需要转移**。因为转移两次的一定小于等于转移一次。如果转移两次的继续取，等到大于转移一次的位置，转移一次的位置就成了转移两次的。

这样只需要一个指针维护即可。$dp$ 的复杂度为 $O(n^2\times m)$。

外面枚举的**最小值**复杂度是 $O(\dfrac{sum}{m})$，具体的，枚举的上界是 $\dfrac{2nw}{m}$。

总的复杂度就是 $O(n^3w)$。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
int m,n,w[105],base;
int f[55][105][105];
int stac[106],tot,ans=1e9; 
inline void solve(int minn) {
	int i,j,k,pp,p;
	memset(f,0x3f,sizeof(f));
	f[0][0][0]=minn;
	for (i=1;i<=m;i++) {
		for (k=0;k<=n;k++) {
			p=tot=0;
			for (j=k;j<=n;j++) {
				if (k>0) f[i][j][k]=min(f[i][j][k],f[i][j][k-1]);
				while (w[j]-w[p]>=minn) p++;
				if ((pp=min(p-1,k))>=0) f[i][j][k]=min(f[i][j][k],max(f[i-1][k][pp],w[j]-w[pp]));
			}
		}
	}
	ans=min(ans,f[m][n][n]-minn);
}
signed main(void){
  	freopen("candy.in","r",stdin);
  	freopen("candy.out","w",stdout);
	int i;
	cin>>n>>m;
	for (i=1;i<=n;i++) cin>>w[i],w[i]+=w[i-1];
	base=w[n]*2/m;
	for (i=1;i<=base;i++) solve(i);
	printf("%d",ans);
	return 0;
}
```
