这篇文章为了与题面公式保持一致，有些公式的写法可能与当代标准不一致，如有不足之处还请审核大大指点。

# 思路

## 朴素算法

首先 $f(x)$ 显然是可以矩阵快速幂求的。这里说一下我的求法，定义初始矩阵 $S$ 与转移矩阵 $K$：

$$
S=
\begin{bmatrix}
0 & 0 & \cdots & f(0)
\end{bmatrix},
K=
\begin{bmatrix}
0 & 0 & \cdots & 1 \\
1 & 0 & \cdots & 1 \\
0 & 1 & \cdots & 1 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & 1
\end{bmatrix}
$$

根据定义，$f(0)=1$。这里我们以题目中的样例为例，则：
$$
S=
\begin{bmatrix}
0 & 0 & 1
\end{bmatrix},
K=
\begin{bmatrix}
0 & 0 & 1 \\
1 & 0 & 1 \\
0 & 1 & 1 \\
\end{bmatrix}
$$

定义 $K_{i,j}$ 表示矩阵 $K$ 第 $i$ 行第 $j$ 列的元素，则 $f(x)=(SK^x)_{1,m}=(K^x)_{m,m}$。

注意到矩阵乘法具有分配率，即 $(A+B)C = AC + BC$，因此将 $s$ 的最后一个数字单独分割出来的方案数就为：

$$
\begin{align*}
ans&=f(12+3)+f(1+2+3) \\
&=f(12+3)+f(3+3) \\
&=(K^{12}K^3)_{3,3}+(K^3K^3)_{3,3} \\
&=[(K^{12}+K^3)K^3]_{3,3}
\end{align*}
$$

因此想到定义**矩阵** $dp_{i}$ 表示 $g(s_{1 \sim i})$ 的所有方案对应的矩阵加起来（特别地，$dp_0$ 为单位矩阵）， $\operatorname{num}(s)$ 表示将数字串 $s$ 对应的数，则：

$$
g(s)=(dp_{|s|})_{m,m} \\
dp_{i}=\sum_{j=1}^{i} dp_{i-j} \times K^{\operatorname{num}(s_{i-j+1 \sim i})}
$$

这个算法看似 $O(n^2m^3 \log n)$，但是由于 $\operatorname{num}(s_{i-j+1 \sim i})$ 的范围可能到 $10^{500}$，需要高精度计算，因此复杂度会来到 $O(n^3 \log n + n^2m^3 \log n)$，在本题中无法接受，于是考虑优化。

## 算法优化

注意到算法复杂度的瓶颈在于用矩阵快速幂计算 $K^{\operatorname{num}(s_{i-j+1 \sim i})}$，于是考虑更换计算方式。定义 $A_{i,j}=K^{i \times 10^j}$，$D_{i,j}=K^{\operatorname{num}(s_{i \sim j})}$，则：

$$
A_{i,j}=(A_{i,j-1})^{10} \\
D_{i,j}=D_{i+1,j} \times A_{s_l,j-i}
$$

显然可以 $O(wnm^3)$ 求 $A$，$O(n^2m^3)$ 求 $D$，其中 $w$ 为 $s$ 的字符集大小。于是我们在对 $A$ 和 $D$ 进行预处理后转移方程变为：

$$
dp_i=\sum_{j=1}^{i} dp_{i-j} \times D_{i-j+1,i}
$$

由此 DP 部分的复杂度降为 $O(n^2m^3)$，总时间复杂度 $O(wnm^3+n^2m^3)$，可以通过本题。

# 代码

十年 OI 一场空，_______________。

```cpp
#include<bits/stdc++.h>
#define MAXN 505
#define MAXM 6
#define MAXW 15
#define MOD 998244353
#define int long long

using namespace std;
namespace FastIO
{
	inline string _rs()
	{
		string str="";
		int ch=getchar();
		while(ch==' ' || ch=='\n' || ch=='\r') ch=getchar();
		while(ch!=' ' && ch!='\n' && ch!='\r' && ch!=EOF){
			str.push_back(ch);
			ch=getchar();
		}
		return str;
	}
	inline void _ws(string a,char b)
	{
		int len=a.size();
		for(int i=0;i<len;i++) putchar(a[i]);
		putchar(b);
		return ;
	}
	inline int _r()
	{
		int flag=1,ans=0,ch=getchar();
		while((ch<'0' || ch>'9') && ch!=EOF){
			if(ch=='-') flag=-1;
			ch=getchar();
		}
		while(ch>='0' && ch<='9'){
			ans=(ans<<1)+(ans<<3)+(ch^48);
			ch=getchar();
		}
		return flag*ans;
	}
	inline void _w(int a,char b)
	{
		if(a<0) a=-a,putchar('-');
		int sta[22],top=0;
		do{
			sta[top++]=a%10;
			a/=10;
		}while(a);
		while(top) putchar(sta[--top]+48);
		putchar(b);
		return ;
	}
}
using namespace FastIO;

int n,m,dp[MAXN][MAXM][MAXM],D[MAXN][MAXN][MAXM][MAXM],A[MAXW][MAXN][MAXM][MAXM],B[MAXM][MAXM],ans;
string s;

void mul1(int a1,int a2,int b)
{
	for(int i=1;i<=m;i++){
		for(int j=1;j<=m;j++){
			B[i][j]=0;
			for(int kk=1;kk<=m;kk++) B[i][j]=(B[i][j]+A[a1][b][i][kk]*A[a2][b][kk][j])%MOD;
		}
	}
	
	int Na1=a1+a2,Nb1=b;
	if(Na1>=10) Na1=1,Nb1++;
	for(int i=1;i<=m;i++) for(int j=1;j<=m;j++) A[Na1][Nb1][i][j]=B[i][j];
	return ;
}

void mul2(int a1,int b1,int a2,int b2,int a3,int b3)
{
	for(int i=1;i<=m;i++){
		for(int j=1;j<=m;j++){
			B[i][j]=0;
			for(int kk=1;kk<=m;kk++) B[i][j]=(B[i][j]+D[a1][b1][i][kk]*A[a2][b2][kk][j])%MOD;
		}
	}
	
	for(int i=1;i<=m;i++) for(int j=1;j<=m;j++) D[a3][b3][i][j]=B[i][j];
	return ;
}

void mul3(int l,int r)
{
	for(int i=1;i<=m;i++){
		for(int j=1;j<=m;j++){
			B[i][j]=0;
			for(int kk=1;kk<=m;kk++) B[i][j]=(B[i][j]+dp[l-1][i][kk]*D[l][r][kk][j])%MOD;
		}
	}
	
	for(int i=1;i<=m;i++) for(int j=1;j<=m;j++) dp[r][i][j]=(dp[r][i][j]+B[i][j])%MOD;
	return ;
}

void init()
{
	for(int i=1;i<m;i++) A[1][0][i+1][i]=1,A[1][0][i][m]=1;
	A[1][0][m][m]=1;
	for(int b=0;b<=n;b++){
		for(int a=2;a<=10;a++){
			mul1(a-1,1,b);
		}
	}
	for(int a=0;a<=n;a++) for(int i=1;i<=m;i++) A[0][a][i][i]=1;
	
	for(int i=1;i<=n;i++){
		int p=s[i]-'0';
		for(int j=1;j<=m;j++) for(int kk=1;kk<=m;kk++) D[i][i][j][kk]=A[p][0][j][kk];
	}
	for(int r=1;r<=n;r++){
		for(int l=r-1;l>=1;l--){
			int p=s[l]-'0';
			mul2(l+1,r,p,r-l,l,r);
		}
	}
	
	return ;
}

signed main()
{
	s=" "+_rs();
	m=_r();
	n=s.size()-1;
	
	init();
	for(int i=1;i<=m;i++) dp[0][i][i]=1;
	for(int i=1;i<=n;i++){
		for(int j=0;j<i;j++){
			mul3(j+1,i);
		}
	}
	_w(dp[n][m][m],'\n');
	
	return 0;
}
```
