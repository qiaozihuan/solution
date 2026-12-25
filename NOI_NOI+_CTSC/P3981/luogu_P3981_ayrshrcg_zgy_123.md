好题，真是好题！

个人评价：

- 思维难度：蓝
- 代码难度：黄到绿
- 代码长度：偏短

---

本题证明较复杂，在此不列出了，仅是对于打表更详细的讲解。

首先打出表，如下（不考虑 $Q$）：

```cpp
-       1       3       5       7
1       0       0       0       0     
2       1       0       0       0  
3       3       0       0       0
4       2       1       0       0
5       6       1       0       0
6       5       1       1       0
7       13      1       1       0
8       7       1       2       1
9       19      1       2       1
10      12      1       4       2
11      32      1       4       2
12      19      1       7       4
13      51      1       7       4
14      31      1       12      7
15      83      1       12      7
16      50      1       20      12
17      134     1       20      12
18      81      1       33      20
19      217     1       33      20
20      131     1       54      33
```

明显是按奇偶划分的，所以拆开奇偶。

```cpp
偶      1       3       5       7
4       2       1       0       0
6       5       1       1       0
8       7       1       2       1
10      12      1       4       2
12      19      1       7       4
14      31      1       12      7
16      50      1       20      12
18      81      1       33      20
20      131     1       54      33

奇      1       3       5       7
2       1       0       0       0  
3       3       0       0       0
5       6       1       0       0
7       13      1       1       0
9       19      1       2       1
11      32      1       4       2
13      51      1       7       4
15      83      1       12      7
17      134     1       20      12
19      217     1       33      20
```
这时规律就很明显了。

我们构造三组数列：

1. a 为斐波那契数列，前四项为：0，3，6，13；
1. b 为斐波那契数列，前三项为：1，2，5；
1. c 满足 $c_i=c_{i-1}+c_{i-2}+1$，前两项为：0，1。

则可以推出用矩阵快速幂求它们的方法：

- a,b 为斐波那契数列变形，转移矩阵与斐波那契数列相同；
- $\begin{pmatrix}c_i&c_{i-1}&1\end{pmatrix}\times\begin{pmatrix}1&1&0\\1&0&0\\1&0&1\end{pmatrix}=\begin{pmatrix}c_{i+1}&c_i&1\end{pmatrix}$

然后可以推出公式（不考虑 $Q$）：

|- |1 |3 |5 |7 |
|-:|-:|-:|-:|-:|
|奇|$a_{\frac{i-1}{2}+1}$|$\left\{\begin{matrix}0&i\le3\\1&i>3\end{matrix}\right.$|$\left\{\begin{matrix}0&i\le3\\c_{\frac{i}{2}-1}&i>3\end{matrix}\right.$|$\left\{\begin{matrix}0&i\le5\\c_{\frac{2}{i}-2}&i>5\end{matrix}\right.$|
|偶|$b_\frac{i}{2}$|$\left\{\begin{matrix}0&i\le3\\1&i>3\end{matrix}\right.$|$\left\{\begin{matrix}0&i\le3\\c_{\frac{i}{2}-1}&i>3\end{matrix}\right.$|$\left\{\begin{matrix}0&i\le5\\c_{\frac{2}{i}-2}&i>5\end{matrix}\right.$|

（ps：线在博客区没显示出来）

最后考虑 $Q$。

显然当 $x\ne Q$ 时才会对结果有影响，继续打表（不展示），发现如果 $Q\notin[1,3,5,7]$，则对答案的贡献始终为 $1$，而属于时贡献为 $\left\{\begin{matrix}0&i\le3\\1&i>3\end{matrix}\right.$。

最后可以写出代码：

```cpp
#include<bits/stdc++.h>
#define rep(a,l,r) for(int a=l;a<=r;a++)
#define ll long long
#define Mod 20171111
using namespace std;
struct node{
	ll a[15][15];
	int n,m;
	node(){memset(a,0,sizeof(a));}
};
node operator*(node x,node y){
	node c;
	int n=x.n,m=x.m,q=y.m;
	c.n=n,c.m=q;
	rep(i,1,n)rep(j,1,q)rep(k,1,m)
		c.a[i][j]=(c.a[i][j]+x.a[i][k]*y.a[k][j])%Mod;
	return c;
}
node qpow(node x,ll y){
	node c;
	c.n=c.m=x.n;
	rep(i,1,c.n)rep(j,1,c.m)
		c.a[i][j]=i==j?1:0;
	while(y){
		if(y&1) c=c*x;
		x=x*x,y>>=1;
	}
	return c;
}
int finda(ll x){
	if(x==1) return 0;
	if(x==2) return 3;
	node a,ans;
	a.n=a.m=2,ans.n=1,ans.m=2;
	ans.a[1][1]=13,ans.a[1][2]=6;
	a.a[1][1]=a.a[1][2]=a.a[2][1]=1;
	return (ans*qpow(a,x-3)).a[1][2];
}
int findb(ll x){
	if(x==1) return 1;
	node a,ans;
	a.n=a.m=2,ans.n=1,ans.m=2;
	ans.a[1][1]=5,ans.a[1][2]=2;
	a.a[1][1]=a.a[1][2]=a.a[2][1]=1;
	return (ans*qpow(a,x-2)).a[1][2];
}
int findc(ll x){
	node a,ans;
	a.n=a.m=3,ans.n=1,ans.m=3;
	ans.a[1][1]=ans.a[1][3]=1;
	a.a[1][1]=a.a[1][2]=a.a[2][1]=a.a[3][1]=a.a[3][3]=1;
	return (ans*qpow(a,x-1)).a[1][2];
}
int main(){
	ll q,i,x;
	cin>>q>>i>>x;
	int ans=0;
	if(i&1&&x==1) ans=finda(i/2+1);
	else if(x==1) ans=findb(i/2);
	if(x==3) ans=i<4?0:1;
	if(x==5) ans=i<4?0:findc(i/2-1);
	if(x==7) ans=i<6?0:findc(i/2-2);
	if(x==q) ans+=i<4?0:1;
	cout<<ans<<' ';
	return 0;
}
```
