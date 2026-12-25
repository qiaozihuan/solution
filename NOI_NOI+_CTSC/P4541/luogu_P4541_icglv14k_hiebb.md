## 题意

给定一个长为 $n$ 的数字串 $S$，你要把它分成若干块。设分完后的第 $i$ 块数字为 $p_i$，定义 $f(x)$ 表示把 $x$ 分成不小于 $2$ 的数字和的方案数，求 $\sum_p\sum f(p_i)$。\
$n\le10^3$。

## 思路

先考虑怎么求 $f(x)$。\
由于是不小于 $2$ 的数字和，于是
$$
\begin{aligned}
f(x)&=\sum_{i=0}^{x-2}f(i)\\
 &=\sum_{i=0}^{x-1}f(i)-f(x-1)\\
 &=\sum_{i=0}^{x-1}f(i)-\sum_{i=0}^{x-3}f(i)\\
 &=f(x-1)+f(x-2)\\
 (f(0)=1)
\end{aligned}
$$
**那不就能直接矩快了吗？**\
我们知道 $\begin{bmatrix}f(x) & f(x+1)\end{bmatrix}=A\times W^{x+1}$，其中 $A=\begin{bmatrix}1 & 0\end{bmatrix},W=\begin{bmatrix}0 & 1\\1 & 1\end{bmatrix}$\
设一种划分方案的各块值为 $V_i$，则

$$
f(\sum V_i)=A\times W^{\sum V_i}=A\times \prod W^{V_i}
$$

$\prod W^{V_i}$，可以用 **DP**！\
设 $v_{l,r}$ 表示数字串 $S$ 从 $l$ 到 $r$ 顺次拼成的数字，$dp_l$ 表示考虑到第 $l$ 位时的 $\sum_{V}\prod W^{V_i}$，那么转移时有

$$
dp_r\leftarrow dp_r+dp_{l-1}\times W^{v_{l,r}}
$$

(注意 $dp$ 是**矩阵**)\
答案就是 $(A\times dp_n)_{1,1}$。

**怎么快速求 $W^{v_{l,r}}$ 呢？**

如果我们求出了 $W^{v_{l,r-1}}$，那么

$$
W^{v_{l,r}}=(W^{v_{l,r-1}})^{10}\times W^{v_{r,r}}
$$

于是我们**固定 $l,r$ 从前往后扫**即可。\
时间复杂度：$O(n^2)$，常数巨大。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e3+5,mod=1e9+7;
struct Matrix{//矩阵
	int n,m,a[3][3];
	Matrix operator * (const Matrix x) const{
		Matrix ans=Matrix{n,x.m,{}};
		for(int i=0;i<n;i++)
			for(int j=0;j<x.m;j++)
				for(int t=0;t<m;t++)
					ans.a[i][j]=(ans.a[i][j]+a[i][t]*x.a[t][j])%mod;
		return ans;
	}//矩阵乘法
	Matrix operator + (const Matrix x) const{
		Matrix ans=Matrix{n,m,{}};
		for(int i=0;i<n;i++)
			for(int j=0;j<m;j++)
				ans.a[i][j]=(a[i][j]+x.a[i][j])%mod;
		return ans;
	}//矩阵加法
}W[10],A,I,dp[N];
char c[N];
int n;
void init(){
	A=Matrix{1,2,{{1,0}}};//A
    I=Matrix{2,2,{{1,0},{0,1}}};//单位矩阵
	for(int i=1;i<=n;i++) dp[i].n=dp[i].m=2;
	dp[0]=I;//dp 初始化
    W[0]=I;
    W[1]=Matrix{2,2,{{0,1},{1,1}}};
	for(int i=2;i<10;i++) W[i]=W[i-1]*W[1];//W^i
}
Matrix pow10(Matrix x){
  Matrix t=x*x*x;
  return t*t*t*x;//优化一点常数
}
signed main(){
	scanf("%lld %s",&n,c+1);
	init();
	for(int l=1;l<=n;l++){
		Matrix s=I;
		for(int r=l;r<=n;r++){
			s=pow10(s)*W[c[r]-'0'];
			dp[r]=dp[r]+s*dp[l-1];//转移
		}
	}
	cout<<(A*dp[n]).a[0][0]<<'\n';
	return 0;
}
```
