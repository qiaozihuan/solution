### [题目传送门](https://www.luogu.com.cn/problem/P9510)

我看见许多大佬都写的是**数形结合**的（这确实非常易懂），我来写一篇纯数字的吧。

### 1、处理 $f(i)$

对于单个的 $fib^2(i)$：

$$fib^2(i)=((fib(i)+fib(i-1))\times fib(i))-fib(i)\times fib(i-1)=fib(i+1)\times fib(i)-fib(i)\times fib(i-1)$$

由于 $f(i)=\sum_{i=1}^{n}fib^2{i}$。

所以将 $\sum$ 展开，你就会发现两两相消了（类似小学奥数中的**裂项拆项**的思维）。

所以最后可以得出：$f(n)=fib(n+1)\times fib(n)$。

### 2、处理答案数列

$\sum_{i=1}^{n}fib(i)\times (f(i-2)+fib^2(i)+fib(i))$

将 $f(i-2)$ 替换成刚才推出来的式子。

$=\sum_{i=1}^{n}fib(i)\times (fib(i-1)\times fib(i-2)+fib^2(i)+fib(i))$

将 $fib(i)$ 乘进去。

$=\sum_{i=1}^{n}fib(i)\times fib(i-1)\times fib(i-2)+fib^2(i)+fib^3(i)$

将 $\sum_{i=1}^{n}fib^2(i)$ 单独拉出来，可见即为定义的 $f(i)$。

$=(\sum_{i=1}^{n}fib(i)\times fib(i-1)\times fib(i-2)+fib^3(i))+f(i)$

将式中的 $fib(i-2)$ 拆成 $fib(i)-fib(i-1)$，并将括号打开。

$=(\sum_{i=1}^{n}fib^2(i)\times fib(i-1)-fib(i)\times fib^2(i-1)+fib^3(i))+f(i)$

将 $fib^2(i)\times fib(i-1)$ 和 $fib^3(i)$ 提出一个 $fib^2(i)$，得到 $fib^2(i)\times (fib(i-1)+fib(i))=fib^2(i)\times fib(i+1)$。

$=(\sum_{i=1}^{n}fib^2(i)\times fib(i+1)-fib^2(i-1)\times fib(i))+f(i)$

可以发现 $\sum_{i=1}^{n}fib^2(i)\times fib(i+1)-fib^2(i-1)\times fib(i)$ 又可以像**步骤 1** 中一样处理。

所以最后：

$=fib^2(n)\times fib(n+1)+fib(n)\times fib(n+1)$

### 3、矩阵快速幂

这一步可以用矩阵快速幂处理出 $fib(n+1),fib(n)$。

（不会请见 [P1962 斐波那契数列](https://www.luogu.com.cn/problem/P1962)）

另外，不要乘一个模一个，不然有概率会 TLE，（根据写法不同而异）。

*code*

```cpp
#include <bits/stdc++.h>
#define int long long 
using namespace std;
inline long long read(){//快读
	long long x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
int n,m;
struct matrix{
	int a[3][3];
	matrix(){
		memset(a,0,sizeof(a));
	}
	inline void build(){
		a[1][1]=a[1][2]=1;
	}
	inline void init(){
		a[1][2]=a[2][1]=a[2][2]=1;
	}
	matrix operator *(const matrix &b)const{
		matrix c;
		for(int i=1;i<=2;i++)	
			for(int j=1;j<=2;j++)
				for(int k=1;k<=2;k++)
					c.a[i][j]+=a[i][k]*b.a[k][j],c.a[i][j]%=m;
		return c;
	}
}fib,ans;
matrix quick_pow(matrix a,long long x){
	matrix res;
	res.build();
	for(;x;x>>=1,a=a*a)
		if(x&1)res=res*a;
	return res;
}
signed main(){
	fib.init();
int t;t=read();
while(t--){ 
	n=read(),m=read();
	ans=quick_pow(fib,n-1);
	cout << (ans.a[1][1]*ans.a[1][1]%m*ans.a[1][2]%m+ans.a[1][1]%m*ans.a[1][2]%m)%m<<"\n";
}
		return 0;
} 
```
