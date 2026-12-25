[题面](https://www.luogu.com.cn/problem/P8632)

~~好耶，又可以水题解了！~~

前置知识：[斜率优化](https://www.luogu.com.cn/blog/s19418/dp-di-you-hua-fang-shi#斜率优化)。

首先明显是 $\text{dp}$。

我们发现集会举办地一定是某人的家。

简单证明一下。

假设 $i\in [l,r]$ 的家庭都去到 $x$ 位置集会，那么开销为：

$$\sum\limits_{i=l}^r(x-d_i)t_i=\sum\limits_{i=l}^r(d_r-d_i)t_i+(x-d_r)\sum\limits_{i=l}^rt_i$$

因为前面一串是定值，因此 $x-d_r$ 越小，开销越小。

由题可知 $x\geq d_r$，所以 $x-d_r\geq 0$ 因此最优情况就是聚会地点为 $d_r$。

证毕。

那我们就可以设 $dp_{p,i}$ 表示前 $i$ 个家庭，选择 $p$ 个集会地点的最小开销。

写出转移方程：

$$
\begin{array}{l}
dp_{p,i}=\min\limits_{0\leq j<i}\{dp_{p-1,j}+\sum\limits_{k=j+1}^i(d_i-d_k)t_k\}\\
\qquad\,=\min\limits_{0\leq j<i}\{dp_{p-1,j}+d_i\sum\limits_{k=j+1}^it_k-\sum\limits_{k=j+1}^id_kt_k\}
\end{array}
$$

设 $s_i=\sum\limits_{j=1}^it_j,sp_i=\sum\limits_{j=1}^id_jt_j$，则：

$$
\begin{array}{l}
dp_{p,i}=\min\limits_{0\leq j<i}\{dp_{p-1,j}+d_i(s_i-s_j)-(sp_i-sp_j)\}\\
\qquad\,=\min\limits_{0\leq j<i}\{dp_{p-1,j}+d_is_i-d_is_j-sp_i+sp_j\}\\
\qquad\,=\min\limits_{0\leq j<i}\{dp_{p-1,j}-d_is_j+sp_j\}+d_is_i-sp_i
\end{array}
$$

发现式子中有既关于 $i$ 也关于 $j$ 的项，考虑斜优。

首先用滚动数组将二维压成一维。

设 $x_i=s_i,y_i=dp_i-sp_i,k_i=d_i,b_i=dp_i-(d_is_i-sp_i)$，有：

$$b_i=\min\limits_{0\leq j<i}\{y_j-k_ix_j\}$$

由于 $x_i$ 单调不降，$k_i$ 单调递增，可以用单调队列维护下凸壳。

代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
#define N 100005
#define exp 1e-10
using namespace std;
int n;LL L,d[N],s[N],sp[N],dp[N],tmp[N];
int q[N],l,r;
inline LL X(int i){return s[i];}
inline LL Y(int i){return dp[i]+sp[i];}
inline long double slope(int i,int j){
	return 1.0*(Y(j)-Y(i))/(X(j)-X(i));
}
inline LL k(int i){return d[i];}
LL ans(LONG_LONG_MAX);
int main(){
	scanf("%d%lld",&n,&L);
	for(int i(1);i<=n;++i){
		int t;scanf("%lld%d",&d[i],&t);
		s[i]=s[i-1]+t;sp[i]=sp[i-1]+d[i]*t;
	}
	l=r=1;
	for(int i(1);i<=n;++i) dp[i]=d[i]*s[i]-sp[i];
	for(int j(2);j<=3;++j){
		for(int i(1);i<=n;++i){
			while(l<r&&slope(q[l],q[l+1])-k(i)<exp) ++l;
			tmp[i]=Y(q[l])-k(i)*X(q[l])+d[i]*s[i]-sp[i];
			while(l<r&&slope(q[r-1],q[r])-slope(q[r-1],i)>=exp) --r;
			q[++r]=i;
		}
		for(int i(1);i<=n;++i) dp[i]=tmp[i];
	}
	for(int i(3);i<=n;++i)
		ans=min(ans,dp[i]+L*(s[n]-s[i])-(sp[n]-sp[i]));
	printf("%lld\n",ans);
	return 0;
}
```
