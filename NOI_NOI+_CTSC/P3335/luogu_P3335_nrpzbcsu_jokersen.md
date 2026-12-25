不难发现蚂蚁围成的形状一定形如下图

![](https://cdn.luogu.com.cn/upload/image_hosting/7ktbxdhv.webp)

即 $2k+1$ 个矩形横向相连，底部位置相同且顶部位置交替。

考虑枚举底部的位置 $h$，对于每个位置跑一遍 DP。

具体地，设 $f_{i,j,k}$ 为最后一个矩形到了第 $i$ 列，共用了 $j$ 个矩形，最后一个矩形的高度（顶部与底部位置之差）为 $k$ 的最大权值和。

枚举上一个矩形的位置（$p$）和新矩形的高度（$w$）可得转移式（记棋盘的权值矩阵为 $a$）：

$$
f_{i,j,k}=\max_{p<i}
\left(a_{h-k+1\sim h,p+1\sim i}+
\left\{\begin{matrix}
\displaystyle\max_{w>k} f_{p,j-1,w}& k\equiv 0\pmod 2\\
\displaystyle\max_{w<k} f_{p,j-1,w}& k\equiv 1\pmod 2\\
\end{matrix}\right. 
\right)
$$

用前面的矩阵求和可以用二维前缀和维护，后面的分讨预处理前后缀 $\max$ 优化，可以做到 $\mathcal O(1)$ 转移。

时间复杂度 $\mathcal O(n^2m^2k)$，有大概 $\dfrac14$ 的常数，可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;enum{N=105};
int n,m,K,ans=INT_MIN,a[N][N],f[N][N],A[N][N],B[N][N];
int main(){
	scanf("%d%d%d",&n,&m,&K),K=K<<1|1;
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++)
		scanf("%d",a[i]+j),a[i][j]+=a[i-1][j]+a[i][j-1]-a[i-1][j-1];
	for(int h=1;h<=n;h++){
		for(int j=0;j<=K;j++) for(int i=m;~i;i--){
			#define set(a) memset(a[i],0xcf,sizeof a[i])
			set(f),set(A),set(B);if(j)
			for(int k=0;k<i;k++) for(int w=1;w<=h;w++)
				f[i][w]=max(f[i][w],(j&1?A[k][w-1]:B[k][w+1])+
					a[h][i]-a[h-w][i]-a[h][k]+a[h-w][k]);
			else A[i][0]=f[i][0]=0;
			for(int k=h;~k;k--) B[i][k]=max(f[i][k],B[i][k+1]);
			for(int k=1;k<=h;k++) A[i][k]=max(f[i][k],A[i][k-1]);
		}for(int i=1;i<=m;i++) ans=max(ans,A[i][h]);
	}printf("%d",ans);
	return 0;
}
```
