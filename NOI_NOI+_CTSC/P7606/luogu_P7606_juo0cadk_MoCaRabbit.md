首先把六边形的变为一个平面直角坐标系。

那些东西变为 6 个方向，上，下，左，右，右上，左下。

然后跑滚动数组的背包，不用多讲。

接着用 bitset 优化。

将转移优化成 bitset 的一些操作。

```cpp
dp[0][0][0][n][n]=1;
for(int i=1;i<=n;i++)
	for(int j=0;j<p;j++)
		for(int k=0;k<p;k++)
			for(int stx=0;stx<=2*n;stx++){
				dp[i&1][j][k][stx]=0;//初始化
				dp[i&1][j][k][stx]|=dp[(i&1)^1][Mod(j-a[i][1])][Mod(k-a[i][2])][stx]<<1;//上走
				dp[i&1][j][k][stx]|=dp[(i&1)^1][Mod(j-a[i][3])][Mod(k-a[i][4])][stx+1];//左走
				dp[i&1][j][k][stx]|=dp[(i&1)^1][Mod(j-a[i][5])][Mod(k-a[i][6])][stx+1]>>1;//左下
				dp[i&1][j][k][stx]|=dp[(i&1)^1][Mod(j-a[i][7])][Mod(k-a[i][8])][stx]>>1;//下
				dp[i&1][j][k][stx]|=dp[(i&1)^1][Mod(j-a[i][9])][Mod(k-a[i][10])][stx-1];//右
				dp[i&1][j][k][stx]|=dp[(i&1)^1][Mod(j-a[i][11])][Mod(k-a[i][12])][stx-1]<<1;//右上
			}
```
答案为 $dp_{n,L^*,G^*,n,n}$。

这一步是 $O(\dfrac{n^3p^2}{8})$ 的。

除以 $8$ 是因为用了 `bitset`。

接着，用一个很玄学的优化。

在期望下，这种随机游走的最远坐标为 $\sqrt{n}$。

于是，随机打乱序列，然后将游走坐标最大值设为 $\sqrt{n}+2$，就 A 了。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,p,v,w;
int a[110][13];
bitset<60>dp[2][110][110][60];
inline int Mod(int x){
	if(x<0) x+=p;
	return x;
}
int main() {
	srand(time(0));
	cin>>n>>p;
	int M=sqrt(n)+2; 
	for(int i=1;i<=n;i++) for(int j=1;j<=12;j++) cin>>a[i][j];
	cin>>v>>w;
	for(int i=1;i<=n;i++){//knuth 算法（洗牌算法）  
		int t=rand()%n+1;
		for(int j=1;j<=12;j++) swap(a[i][j],a[t][j]);
	}
	random_shuffle(a+1,a+n+1);
	dp[0][0][0][M][M]=1;
	for(int i=1;i<=n;i++)
		for(int j=0;j<p;j++)
			for(int k=0;k<p;k++)
				for(int stx=0;stx<=2*M;stx++){
					dp[i&1][j][k][stx]=0;
					dp[i&1][j][k][stx]|=dp[(i&1)^1][Mod(j-a[i][1])][Mod(k-a[i][2])][stx]<<1;
					dp[i&1][j][k][stx]|=dp[(i&1)^1][Mod(j-a[i][3])][Mod(k-a[i][4])][stx+1];
					dp[i&1][j][k][stx]|=dp[(i&1)^1][Mod(j-a[i][5])][Mod(k-a[i][6])][stx+1]>>1;
					dp[i&1][j][k][stx]|=dp[(i&1)^1][Mod(j-a[i][7])][Mod(k-a[i][8])][stx]>>1;
					dp[i&1][j][k][stx]|=dp[(i&1)^1][Mod(j-a[i][9])][Mod(k-a[i][10])][stx-1];
					dp[i&1][j][k][stx]|=dp[(i&1)^1][Mod(j-a[i][11])][Mod(k-a[i][12])][stx-1]<<1;
				}
	if(dp[n&1][v][w][M][M]) cout<<"Chaotic Evil";
	else cout<<"Not a true problem setter";		
	return 0;
}
```
时间复杂度 $O(\dfrac{n^2p^2}{8})$，能过。
