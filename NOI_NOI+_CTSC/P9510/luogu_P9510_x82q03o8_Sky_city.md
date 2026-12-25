# Part 1-数学部分：
## 第一部分：证明 $f(n)=\operatorname{fib}(n)\operatorname{fib}(n+1)$

数学归纳法证明：
$$\text{当}\ n=1\ \text{时，显然成立}$$
$$\text{令}\ n=k\ \text{原式成立}$$
$$\text{只需证明}\ n=k+1\ \text{即可}$$
$$f(k+1)=f(k)+\operatorname{fib^2}(k+1)$$
$$=\operatorname{fib}(k)\operatorname{fib}(k+1)+\operatorname{fib^2}(k+1)$$
$$=\operatorname{fib}(k+1)[\operatorname{fib}(k+1)+\operatorname{fib}(k)]$$
$$=\operatorname{fib}(k+1)\operatorname{fib}(k+2)$$
证毕。

## 第二部分：将求和公式展开：

将 $f(x)$ 关于 $\operatorname{fib}(x)$ 的表达式带入和式：

$$\sum\limits_{i=1}\limits^n\operatorname{fib}(i)\cdot(\operatorname{fib}(i-2)\operatorname{fib}(i-1)+\operatorname{fib^2}(i)+\operatorname{fib}(i))$$
展开：
$$\sum\limits_{i=1}\limits^n(\operatorname{fib}(i-2)\operatorname{fib}(i-1)\operatorname{fib}(i)+\operatorname{fib^3}(i))+\sum\limits_{i=1}\limits^n\operatorname{fib^2}(i)$$
注意到右边和式即为 $f(n)$，也是 $\operatorname{fib}(n)\operatorname{fib}(n+1)$，并把 $\operatorname{fib}(i-2)$ 替换为 $\operatorname{fib}(i)-\operatorname{fib}(i-1)$，带入并展开整理得：
$$\sum\limits_{i=1}\limits^{n}(\operatorname{fib}^2(i)\operatorname{fib}(i-1)+\operatorname{fib}^3(i)-\operatorname{fib}^2(i-1)\operatorname{fib}(i))+\operatorname{fib}(n)\operatorname{fib}(n+1)$$
提出 $\operatorname{fib}^2(i)$:
$$\sum\limits_{i=1}\limits^n(\operatorname{fib}^2(i)(\operatorname{fib}(i-1)+\operatorname{fib}(i))-\operatorname{fib}^2(i-1)\operatorname{fib}(i))+\operatorname{fib}(n)\operatorname{fib}(n+1)$$
将 $\operatorname{fib}(i-1)+\operatorname{fib}(i)$ 替换成 $\operatorname{fib}(i+1)$:
$$\sum\limits_{i=1}\limits^n(\operatorname{fib}^2(i)\operatorname{fib}(i+1)-\operatorname{fib}^2(i-1)\operatorname{fib}(i))+\operatorname{fib}(n)\operatorname{fib}(n+1)$$
展开相消，并注意到 $\operatorname{fib}(0)=0$，因此解得答案为：
$$\operatorname{fib}^2(n)\operatorname{fib}(n+1)+\operatorname{fib}(n)\operatorname{fib}(n+1)$$
## 第三部分：矩阵快速幂求斐波那契数列
得到答案后，若采取 $F_n=F_{n-1}+F_{n-2}(n\ge2)$ 的递推通项公式算时间复杂度为 $O(n)$，必会超时，需采取矩阵快速幂求解，下面讲解原理：

设 $F_n=[f_n,f_{n+1}]$，定义矩阵 $A=\left[\begin{array}{c}
a & b \\
c & d
\end{array}\right]
$，令 $F_{n+1}=F_n\times A$，解得 $A=\left[\begin{array}{c}0&1\\1&1\end{array}\right]$，已知 $F_1=[1,1]$，因此 $F_n=F_1\times A^{n-1}$，利用矩阵快速幂求解，时间复杂度 $O(\log n)$。
# Part 2-代码部分
先介绍一下矩阵乘法，设 $n\times m$ 阶的矩阵 $A$ 乘 $m\times k$ 阶的矩阵 $B$ 的结果 $n\times k$ 阶的矩阵 $C$，则 $C[i][j]=A[i][0]\times B[0][j]+A[i][1]\times B[j][1]+\cdots+A[i][m-1]\times B[m-1][j]$，代码如下：
```cpp
for(int i=1;i<=n;i++)
	for(int j=1;j<=k;j++)
		for(int p=1;p<=m;p++)
			c[i][j]+=a[i][p]*b[p][j];
```
然后对矩阵乘法进行重载，从而实现快速幂，快速幂部分代码如下：
```cpp
matrix qpow(matrix A,int b){
    matrix res;
    res.build();
    while(b)
    {
        if(b&1)
            res=res*A;
        b/=2;
        A=A*A;
    }
    return res;
}
```
* 注意事项：不开 `long long` 见祖宗！

My AC code:
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int T,n,p,sum;
struct matrix{
	int a[3][3];
	matrix(){
		memset(a,0,sizeof(a));
	}
	inline void build(){
		a[0][0]=a[0][1]=a[1][0]=a[2][1]=a[2][2]=0;
		a[1][1]=a[1][2]=1;
	}//F_1
	inline void init(){
		a[0][0]=a[0][1]=a[1][0]=a[1][1]=0;
		a[1][2]=a[2][1]=a[2][2]=1;
	}//A
	matrix operator *(const matrix &b)const{
		matrix c;
		for(int i=1;i<=2;i++)	
			for(int j=1;j<=2;j++)
				for(int k=1;k<=2;k++)
					c.a[i][j]+=a[i][k]*b.a[k][j],c.a[i][j]%=p;
		return c;
	}
}fib,ans;
matrix qpow(matrix A,int b){
    matrix res;
    res.build();
    while(b)
    {
        if(b&1)
            res=res*A;
        b/=2;
        A=A*A;
    }
    return res;
}
signed main(){
	fib.init();
	scanf("%lld",&T);
	while(T--)
	{
		scanf("%lld%lld",&n,&p);
		ans=qpow(fib,n-1);
		sum=((ans.a[1][1]*ans.a[1][1]%p*ans.a[1][2]%p)+ans.a[1][1]*ans.a[1][2]%p)%p;
		printf("%lld\n",sum);
	}
	return 0;
}
```
