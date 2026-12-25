# P7532 [USACO21OPEN] Balanced Subsets P

## 题意

求在给定的字符矩阵中符合题意的凸多边形个数。



## 做法

考虑 DP。

设状态：$f_{i,l,r,0/1,0/1}$ 表示枚举到第 $i$ 行，选择区间 $l$ 到 $r$ 的方案数。而两个 $0$，$1$ 位表示左右当前区间的左右端点是由上一行的左右端点扩展或缩小来的（相等也属于缩小）。
我们易得一个 $n^5$ 的转移。

### 优化

考虑要怎么优化。我们举个例子，我们在转移状态：$f_{i,l,r,0,0}$ 时，必然要从状态 $f_{i-1,x,y,0,0}$ 转移而来，$x$，$y$ 是枚举的上一行的左右端点。
那么我们将 $x$，$y$ 的值列举成矩阵的形式，可以发现我们所加的是属于矩阵中的一个子区间的值。
那么可以用二维前缀和进行优化。通过得知上一行的左右端点的区间和上一行左右端点的扩展或缩减情况进行转移。

复杂度：

$O(n^3)$

不过要注意统计答案涉及到减操作时，因为取了模，要先加上 mod 再模 mod 防止出现负数。

```cpp
#include<bits/stdc++.h>
#define N 151
#define mod 1000000007
#define int long long
using namespace std;
int n,f[N][N][N][2][2],g[N][N][N][2][2],sum[N],ans;
char s[N][N];
int getx(int i,int l,int r,int x,int y,int p,int q){return 	(g[i][r][y][p][q]-g[i][r][x-1][p][q]-g[i][l-1][y][p][q]+g[i][l-1][x-1][p][q])%mod;}
signed main(){
	scanf("%lld",&n);
	for(int i=1;i<=n;i++)scanf("%s",s[i]+1);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++)
			sum[j]=sum[j-1]+(s[i][j]=='G');
		for(int l=n;l>=1;l--)
			for(int r=l;r<=n;r++)
				if(sum[r]-sum[l-1]==r-l+1){
					f[i][l][r][0][0]=(getx(i-1,l,r,l,r,0,0)+1)%mod,f[i][l][r][0][1]=(getx(i-1,l,r,r+1,n,0,0)+getx(i-1,l,r,r,n,0,1))%mod;
					f[i][l][r][1][0]=(getx(i-1,1,l-1,l,r,0,0)+getx(i-1,1,l,l,r,1,0))%mod;
					f[i][l][r][1][1]=(getx(i-1,1,l-1,r+1,n,0,0)+getx(i-1,1,l-1,r,n,0,1))%mod,f[i][l][r][1][1]=(f[i][l][r][1][1]+getx(i-1,1,l,r,n,1,1)+getx(i-1,1,l,r+1,n,1,0))%mod;
					ans=(ans+f[i][l][r][0][0]+f[i][l][r][0][1])%mod,ans=(ans+f[i][l][r][1][0]+f[i][l][r][1][1])%mod;
				}
		for(int l=1;l<=n;l++)for(int r=1;r<=n;r++)for(int p=0;p<2;p++)for(int q=0;q<2;q++)g[i][l][r][p][q]=(g[i][l][r-1][p][q]+g[i][l-1][r][p][q]-g[i][l-1][r-1][p][q]+f[i][l][r][p][q])%mod;
	}
	printf("%lld",(ans+mod)%mod);
}
```
