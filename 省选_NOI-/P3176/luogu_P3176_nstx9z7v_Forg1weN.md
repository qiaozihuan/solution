## 题面

你有一个长度为 $n$ 的数字串 $s_0$。

定义 $f(s)$ 为将 $s$ 拆分成若干个 $1 \sim m$ 的数的和的方案数。

定义 $g(s)$ 为将 $s$ 这个数字串分割成若干个数字（允许前导 $0$），设他们的和为 $x$，则 $g(s)$ 为所有情况下 $f(x)$ 之和。

给定 $s_0$ 和 $m$，求 $g(s)$，取模 $998244353$。

保证 $1\le|s_0|\le 500$， $1\le m\le 5$。

## Solution

考虑如何求出 $f(s)$，可得显然转移 $f(s)=\sum\limits_{j=1}^mf(s-j)$。

用矩阵优化这个转移，但显然还不够。

定义 $F(i)$ 表示 $f(i)$ 转移次数。

定义 $G(i)$ 表示 $s$ 这个数字从左往右数第 $i$ 位为止构成的字符串的**转移次数和**。下面以样例举例。

$G_0=I$。

$G_1=F(1)$。

$G_2=(G_{1})^{10}\times F(2)$。

$G_3=(G_{1})^{100}\times F(23)+(G_{1})^{10}\times F(3)+F(123)$。

由于矩阵的结合律，$(AB)C=A(BC)$，所以要求出 $G(i)$，可得 $G(i)=\sum\limits_{j=0}^{i-1}G(j)^{10^{j-i}}\times F(x)$。

那么提前处理出 $F(10^i)$ 就可以快速处理上述转移。

值得注意的是，由于转移矩阵如下：

$$[f_{i-1},f_{i-2},f_{i-3},f_{i-4},f_{i-5}]\times \begin{bmatrix}
 1 & 1 & 0 & 0 & 0\\
 1 & 0 & 1 & 0 & 0\\
 1 & 0 & 0 & 1 & 0\\
 1 & 0 & 0 & 0 & 1\\
 1 & 0 & 0 & 0 & 0
\end{bmatrix}^x$$

其初值为 $[f_0=1,0,0,0,0]$，所以转移的次数 $F(x)$ 就是和答案直接挂钩的，**很多题解没有将清楚，为什么要将最后的答案矩阵行求和**，我觉得是很多人都没有理解而直接抄了题解，由于初值是 $1$，而我们要求的 $g_n$ 就是答案矩阵的系数乘上原矩阵，所以就是答案矩阵的系数，如上这个转移直接输出转移矩阵 $G_n$ 的 $a_{5,1}$ 就是所求的答案。根本不需要求和。

## code

参考了很多家的代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int mod=998244353;
LL n,m,sum;
char c[505];
struct mat {
	LL a[6][6];
	mat() {
		memset(a,0,sizeof(a));
	}
	void init() {
		for(int i=1;i<=m;i++)a[i][i]=1;
	}
}now,ans,T[505],pt,F[505][505],g[505];
void prework() {
	for(int i=1;i<=m;i++)now.a[i][1]=1;
	for(int i=1;i< m;i++)now.a[i][i+1]=1;
}
mat mul(mat a,mat b) {
	mat res;
	for(int i=1;i<=m;i++)
		for(int j=1;j<=m;j++)
			for(int k=1;k<=m;k++)
				(res.a[i][j]+=a.a[i][k]*b.a[k][j]%mod)%=mod;
	return res;
}
mat add(mat a,mat b) {
	for(int i=1;i<=m;i++)
		for(int j=1;j<=m;j++)
			(a.a[i][j]+=b.a[i][j])%=mod;
	return a;
}
mat Pow(mat a,LL x) {
	mat res;res.init();
	while(x) {
		if(x&1)res=mul(res,a);
		a=mul(a,a);
		x>>=1;
	}return res;
}
mat Pow_10(mat a) {
	mat res;
	a=mul(a,a);
	res=a;
	a=mul(a,a);a=mul(a,a);
	return mul(a,res);
}
int main() {
	scanf("%s",c+1);
	n=strlen(c+1),scanf("%d",&m);
	prework();
	T[0].init();
	T[1]=now;
	for(int i=2;i<=10;i++)T[i]=mul(T[i-1],now);
	for(int i=1;i<=n;i++) {
		F[i][i]=T[c[i]-'0'];
		for(int j=i+1;j<=n;j++) 
			F[i][j]=mul(T[c[j]-'0'],Pow(F[i][j-1],10));
	}
	g[0].init();
	for(int i=1;i<=n;i++)
		for(int j=0;j<i;j++)
			g[i]=add(g[i],mul(g[j],F[j+1][i]));
	printf("%lld",g[n].a[1][1]);
	return 0;
} 
```
