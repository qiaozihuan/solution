[题面](https://www.luogu.com.cn/problem/P4983)

前置知识：wqs 二分，斜率优化。[不会的看过来](https://www.luogu.com.cn/blog/s19418/dp-di-you-hua-fang-shi)

简单化简一下式子可以得到 $[l,r]$ 的值为 $(1+\sum\limits_{i=l}^rx_i)^2$。

设 $s_i=\sum\limits_{i=1}^ix_i$。

则原式化简为 $(s_r-s_{l-1}+1)^2$。

显然可以用动态规划。

设状态 $dp_{k,i}$ 表示前 $i$ 个数划分 $k$ 段的最优解。

则有转移方程：

$$
\begin{array}{l}
dp_{k,i}=\min\limits_{0\leq j<i}\{dp_{k-1,j}+(s_i-s_j+1)^2\}\\
\qquad\,=\min\limits_{0\leq j<i}\{dp_{k-1,j}+(s_i+1)^2-2(s_i+1)s_j+s_j^2\}
\end{array}
$$

发现这个式子可以用斜率优化，可以先将其看做一维（暂时理解为用滚动数组压缩至一维），整理后得：

$$dp_i=\min\limits_{0\leq j<i}\{dp_j+s_j^2-2(s_i+1)s_j\}+(s_i+1)^2$$

令 $x_i=2s_i,y_i=dp_i+s_i^2$，有：

$$dp_i=\min\limits_{0\leq j<i}\{y_j-(s_i+1)x_j\}+(s_i+1)^2$$

之后就是斜率优化的套路题了。

现在我们的时间优化到了 $O(nk)$，但还是不够。

设分成 $t$ 段的最优解为 $g(t)$。

根据数学知识，$\forall a,b\in\mathbb{R}^+,(a+b)^2\geq a^2+b^2$，因此分的段越多，答案会越小，即 $g(t)$ 随 $t$ 增大而减小。

不妨打个表，发现 $g(t)$ 形状不仅是单调下降的，还是一个下凸包形状的函数。

可以用 wqs 二分优化到 $O(n\log_2ans)$。

代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
#define N 100005
using namespace std;
int n,m;LL s[N],dp[N];int f[N],q[N],l,r;
inline LL X(int i){return 2*s[i];}
inline LL Y(int i){return dp[i]+s[i]*s[i];}
inline long double Slope(int i,int j){
	return 1.0*(Y(j)-Y(i))/(X(j)-X(i));
}
inline LL K(int i){return s[i]+1;}
inline void DP(LL v){
	q[l=r=1]=0;
	for(int i(1);i<=n;++i){
		while(l<r&&Slope(q[l],q[l+1])<K(i)) ++l;
		dp[i]=dp[q[l]]+pow(s[i]-s[q[l]]+1,2)+v;f[i]=f[q[l]]+1;
		while(l<r&&Slope(q[r-1],q[r])>=Slope(q[r-1],i)) --r;
		q[++r]=i;
	}
}
LL ans;
int main(){
	scanf("%d%d",&n,&m);
	for(int i(1);i<=n;++i) scanf("%lld",&s[i]),s[i]+=s[i-1];
	LL l(0),r((s[n]+1)*(s[n]+1)),mid;
	while(l<=r){
		DP(mid=(l+r>>1));
		if(f[n]<=m){
			r=mid-1;
			ans=dp[n]-1ll*mid*m;
		}
		else l=mid+1;
	}
	printf("%lld\n",ans);
	return 0;
}
```
