## 题目大意
首先，这道题的题面非常复杂，但是他实际上就是让我们求出：

$$
\frac{2}{n \cdot (n+1)} \cdot \sum_{i=1}^{n} (i \cdot \operatorname{Fib}(i))
$$
## 定理
我们需要推出一个斐波那契数列的求和公式，即推出 $\sum_{i=1}^{n} \operatorname{Fib}(i)$
 的值。

首先，根据递推公式，我们有：

- $\operatorname{Fib}(n-1)+\operatorname{Fib}(n-2)=\operatorname{Fib}(n)$

- $\operatorname{Fib}(n-2)+\operatorname{Fib}(n-3)=\operatorname{Fib}(n-1)$

- $\cdots$

- $\operatorname{Fib}(3)+\operatorname{Fib}(2)=\operatorname{Fib}(4)$

- $\operatorname{Fib}(2)+\operatorname{Fib}(1)=\operatorname{Fib}(3)$

我们可以把所有等式加起来，得：

$$
\sum_{i=2}^{n-2} 2 \cdot \operatorname{Fib}(i)+\operatorname{Fib}(n-1)+\operatorname{Fib}(1)=\sum_{i=3}^{n} \operatorname{Fib}(i)
$$

然后，我们可以把左右两边相同的部分抵消掉，得：

$$
2 \cdot \operatorname{Fib}(2)+\operatorname{Fib}(1)+\sum_{i=3}^{n-2} \operatorname{Fib}(i)=\operatorname{Fib}(n)
$$

这个公式不是很美观，可以改一下：

$$
\sum_{i=1}^{n-2} \operatorname{Fib}(i)+1=\operatorname{Fib}(n)
$$

那么，我们就得到了最终的求和公式：

$$
\boxed{\sum_{i=1}^{n} \operatorname{Fib}(i)=\operatorname{Fib}(n+2)-1}
$$
 ## 解题思路
 我的想法就是把我们要求的式子往定理上凑。我们可以把式子变成：

$$
\sum_{i=1}^{n} \sum_{j=i}^{n} \operatorname{Fib}(j)
$$

然后，我们可以利用前面的定理和前缀和的思想求出后面那个循环的值，得到：

$$
\sum_{i=1}^{n} (\operatorname{Fib}(n+2)-\operatorname{Fib}(i+1)-1+1)
$$

然后，我们就可以把一些跟 $i$ 没关系的提出来：

$$
n \cdot \operatorname{Fib}(n+2) + \sum_{i=1}^{n} \operatorname{Fib}(i+1)
$$

我们会发现，后面的那个循环又可以用求和公式来做：

$$
n \cdot \operatorname{Fib}(n+2) - (\operatorname{Fib}(n+3)-1 -1)
$$

那么，最后的答案就是：

$$
\boxed{\frac{2}{n \cdot (n+1)} \cdot (n \cdot \operatorname{Fib}(n+2)-\operatorname{Fib}(n+3)+2)}
$$

我们可以用矩阵快速幂来计算出最终答案。

## 程序
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
struct Matrix
{
	int val[2][2];
	Matrix(int val_00=0,int val_01=0,int val_10=0,int val_11=0)
	{
		val[0][0]=val_00;
		val[0][1]=val_01;
		val[1][0]=val_10;
		val[1][1]=val_11;
	}
	Matrix operator * (const Matrix &x) const
	{
		Matrix res;
		for(int i=0;i<2;i++)
		{
			for(int j=0;j<2;j++)
			{
				res.val[i][j]=0;
				for(int k=0;k<2;k++)
				{
					res.val[i][j]=(res.val[i][j]+val[i][k]*x.val[k][j])%mod;
				}
			}
		}
		return res;
	}
};
Matrix matrix_pow(Matrix a,int b)
{
	Matrix res(1,0,0,1);
	while(b)
	{
		if(b&1) res=res*a;
		a=a*a;
		b>>=1;
	}
	return res;
}
int fib(int n)
{
	if(n==0) return 0;
	if(n==1) return 1;
	Matrix m(1,1,1,0);
	m=matrix_pow(m,n-1);
	return m.val[0][0];
}
int qpow(int a,int b,int p)
{
	int res=1;
	while(b)
	{
		if(b&1) res=(res*a)%p;
		a=(a*a)%p;
		b>>=1;
	}
	return res;
}
int inv(int a)
{
	return matrix_pow(Matrix(a,0,0,1),mod-2).val[0][0];
}
int n;
void solve()
{
	cin>>n;
	int fib_n2=fib(n+2),fib_n3=fib(n+3);
	int num=((n*fib_n2)%mod-fib_n3+2)%mod;
	if(num<0) num+=mod;
	cout<<(((2*num)%mod)*qpow((n*(n+1)%mod),mod-2,mod))%mod<<endl;
}
signed main()
{
	int t;
	cin>>t;
	while(t--) solve();
	return 0;
}
```

然后就跑进最优解第一页了！
