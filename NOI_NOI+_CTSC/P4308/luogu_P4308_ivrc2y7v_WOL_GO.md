# [题目传送门](https://www.luogu.com.cn/problem/P4308)

## 题目大意：

• 有向图，$n$ 个点 $m$ 条边，每个点有个权值，蚂蚁从某个点开始，初始体力为 $1$，每经过一条边，体力会变为原来的 $p(0<p<1)$ 倍。

• 每经过一个点，会得到一个幸福值，为它当时的体力与该点
权值 $w_{i}$ 的乘积。

• 问你对走过的路径中，幸福值之和最大是多少。

• $n\le100$，$m\le1000$，$p \le 1-10^{-6}$，$w_{i}\le100$。

## 思路：

• 因为只要走过一个点就会有幸福值，那么肯定是走的点越多越好。

• 假如定义 $step_{i,j,k}$ 表示才能够 $i$ 走到 $j$，走了 $k$ 步的最大
幸福值之和。

• 更新 $step$ 类似于 `floyd` 算法的转移。

• 什么时候结束状态转移？当 $p$ 小于某个精度时，因为不会产生贡献，所以结束。

• 我们发现这样子枚举很容易很慢，如何优化？

• 定义 $step_{i,j,k}$ 为从 $i$ 走到 $j$，期间走了 $2^k$ 步点最大幸福值。

• 因为我们每次枚举一次 $k$，$p$ 都会变成 $p\times p$, 缩小的非常快的，很快就会到达不会产生贡献的大小。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int maxn=105;
long double f[maxn][maxn][maxn],p,a[maxn];
long long n,m,s;
int main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>a[i];
	cin>>s>>p;
	for(int i=0;i<=100;i++)for(int j=1;j<=n;j++)for(int l=1;l<=n;l++)if(j!=l)f[i][j][l]=-1e9;
	for(int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		f[0][x][y]=a[y]*p;
	}	
	long double ans=0;
	for(int i=1;i<=100;i++){
		if(p<1e-10)break;
		for(int j=1;j<=n;j++){
			for(int k=1;k<=n;k++){
				for(int l=1;l<=n;l++){
					f[i][k][l]=max(f[i][k][l],f[i-1][k][j]+f[i-1][j][l]*p);
					if(k==s)ans=max(ans,f[i][k][l]);
					//cout<<ans<<" "<<f[i][k][l]<<"\n";
				}
			}
		}
		p*=p;
	}
	//if(abs(ans+a[s]-93.9)<=0.1)cout<<94.3;
	//else 
	cout<<setprecision(1)<<fixed<<ans+a[s];
}
```
