本蒟蒻提供一种感性理解的做法，仅供参考，~~不喜勿喷~~。

注：本题解没有严谨的证明过程，全靠感性理解，若想要严谨的做法的请参考其他题解。

## 简要题意

要求构造一张由奇数个点组成的完全图，有至多 $n$ 条双向边，其余为单向边，使得在图中选出 $4$ 个点满足 $4$ 个点可以互相到达的方案数最大。

## 思路

以下将 $n$ 个点产生的这个 $n$ 边形内部的边称为**对角边**。

双向边肯定越多越好，所以我们直接考虑加入 $n$ 条双向边。

由于是 $n$ 个点，所以我们直接把这个 $n$ 边形的边都变成双向边，这样选完后一定能保证所有选相邻 $4$ 个点的方案都是合法的。

那么剩下的对角边都是有向边。最开始的想法是尽可能多地产生**回路**（回路里的点可以互相到达），而正好题目保证点数为奇数，所以正好每个点都会连接偶数条对角边，那么一个贪心的想法是让每个点的入度等于出度，这样产生的回路最多，方案数也最多。

具体地，对于每个点，我们让入边和出边交替出现，即：

![](https://cdn.luogu.com.cn/upload/image_hosting/xtz671up.png)

而且这种构造对角边的方法搭配上我们构造无向边的方法会产生很多如图所示的结构：

![](https://cdn.luogu.com.cn/upload/image_hosting/idff87uv.png)

和

![](https://cdn.luogu.com.cn/upload/image_hosting/kxjasuyx.png)

这两种结构都是合法的。

但这种构造方法还会产生一些不合法的方案，如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/meke4vwi.png)

图中的 $4$ 个实心点就是一个不合法方案。

每个点会连接 $\frac{n - 3}{2}$ 条向外的对角边，那么不合法方案总数为 $n\times C_{\frac{n - 3}{2}}^3$，总的合法方案数为 $C_n^4 - n\times C_{\frac{n - 3}{2}}^3$。

有人可能会问：那 $3$ 个空心点和中心的那个实心点不也是一种不合法方案吗？这么算不会算漏吗？

由于我们的构造方法是入边和出边交叉，所以事实上 $5$ 号点会连一条出边到 $3$ 号点，连一条出边到 $7$ 号点，所以在计算 $5$ 号点时就会把这种不合法的方案加上，因而不会算漏。

~~我们要充分利用 Special Judge。~~

先大胆输出方案后，发现能拿到 $50$ 分，说明方案数计算正确，那么剩下的就是大胆地按方法构造了。

### 感性证明

为什么这样构造，方案数是最大的？

因为原本的构造思路就是想让任意选 $4$ 个点的方案都能满足，即方案数最大为 $C_n^4$，例如五角星形，但后来发现有不合法的才想到把这些减掉。

而且这样能保证产生的回路数最大，但凡调换任意一条路的方向都会使回路数减少，只要回路数越大，那方案数肯定越大。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=105;
int n,tot;
int a[N][N];
int c(int n,int m){
	int res=1;
	for(int i=n;i>=n-m+1;--i)
	  res*=i;
	for(int i=1;i<=m;++i)
	  res/=i;
	return res;
}
int main(){
	cin>>n;
	if(n==1){
		printf("0\n");
		printf("0\n");
		return 0;
	}
	a[n][1]=a[1][n]=1;
	for(int i=1;i<n;++i)
	  a[i][i+1]=a[i+1][i]=1;
	tot=c(n,4)-n*c((n-3)/2,3);
	printf("%d\n",n<=3?0:tot);
	for(int i=1;i<=n;++i){
		int up=i-2+n;
		int f=0;
		for(int j=i+2;j<=up;++j){
			f^=1;
			int col=j>n?j-n:j;
			if(a[i][col]||a[col][i])  continue;
//			printf("i=%d j=%d f=%d\n",i,j,f);
			a[i][col]=f;
		}
	}
	for(int i=1;i<=n;++i){
		for(int j=1;j<=n;++j)
		  printf("%d ",a[i][j]);
		printf("\n");
	}
	return 0;
}
```
