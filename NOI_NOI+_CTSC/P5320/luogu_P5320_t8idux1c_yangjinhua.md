# P5320 勘破神机题解
## 一. 引入
[原题链接](https://www.luogu.com.cn/problem/P5320)

校内模拟赛打的 BJOI2019，D1 只拿了 $30+25+0$，D2 拿了 $100+100+47$，总之是思维题全不会。

这是一道**非常好**的数学题。
## 二. 正解
### （一）题意
定义 $h(i)$ 为将 $m\times i$ 的格子用 $1\times 2$ 的块填满的方案数，所求即为:
$$ans=\frac{\large \sum _{i=l}^{r} \footnotesize\begin{pmatrix} h(i)\\ k \\\end{pmatrix}}{r-l+1}$$

### （二）推式子
令 
$$S= \sum _{i=l}^{r} \footnotesize\begin{pmatrix} h(i)\\ k \\\end{pmatrix}$$

此时：
$$ans=\frac{S}{r-l+1}$$

现我们来求 $S$:

$$\begin{aligned}
S&=\sum _{i=l}^{r} \footnotesize\begin{pmatrix} h(i)\\ k \\\end{pmatrix}\\
&=\sum _{i=l}^{r}\frac{\large\prod_{j=0}^{i-1}\normalsize(h(i)-j)}{k!}\\
\end{aligned}
$$
显然：由于 $k$ 很小，我们可以**多项式展开**上式并预处理系数。

设与处理完后第 $h^j(i)$ 项的系数为 $x_j$。

则原式:
$$\begin{aligned}
S&=\frac{\large\sum_{i=l}^{r}\sum_{j=0}^{k}\normalsize x_jh^j(i)}{k!}\\
&=\frac{\large\sum_{j=0}^{k}\normalsize x_j\large\sum_{i=l}^{r}\normalsize h^j(i)}{k!}
\end{aligned}
$$

现令：
$$H=\sum_{i=l}^{r}h^k(i)$$

由于我们可以枚举 $k$，所以我们只需求 $H$。但现在我们不会了，所以分类讨论 $m=2$ 和 $m=3$。

#### $m=2$：

设 $f(i)$ 表示 $2\times i$ 时的方案数。

显然这很 dp。


$2\times2$ 的块有以下 $2$ 种放法：

![](https://cdn.luogu.com.cn/upload/image_hosting/hn92gngx.png)

------

![](https://cdn.luogu.com.cn/upload/image_hosting/lpo3qly5.png)

------
所以有：
$$f(i)=f(i-1)+f(i-2)$$
且：
$$
\begin{cases}
  f(0)=1 \\
  f(1)=1 \\
\end{cases}
$$
#### $m=3$：
设 $g(i)$ 表示 $3\times (2\times i)$ 是的方案数。
> 显然，奇数列时必然无解，因为填入偶数块，而共奇数块。

在求 $H$ 时，只需让 $\large l\gets \lceil \frac{l}{2}\rceil$，$\large r\gets \lfloor \frac{r}{2}\rfloor$ 再计算即可。


首先，$3\times2$ 的块有以下 $3$ 种放法：

![](https://cdn.luogu.com.cn/upload/image_hosting/0dph72zq.png)

------

![](https://cdn.luogu.com.cn/upload/image_hosting/4364zu3i.png)

------

![](https://cdn.luogu.com.cn/upload/image_hosting/r1cqksg3.png)

------

其次，一个 $3\times (2\times i)$ 的块还有以下 $2$ 种填法：

![](https://cdn.luogu.com.cn/upload/image_hosting/49ulyv3t.png)

------

![](https://cdn.luogu.com.cn/upload/image_hosting/kqk9gdtc.png)

------
所以:
$$g(i)=3g(i-1)+2\sum_{j=1}^{i-2}g(j)$$

考虑将其与 $g(i-1)$ 作差，得：
$$g(i)=4g(i-1)-g(i-2)$$

其中满足：

$$
\begin{cases}
  g(0)=1 \\
  g(1)=3 \\
\end{cases}
$$

-----
所以：当 $m=2$ 和 $m=3$ 时 $h(i)$ 均为**常系数二次线性递推式**，其通项可表示为 $ax^n+by^n$，更具体地见**本章最后**。

现在，我们知：
$$\begin{aligned}
H&=\sum_{i=l}^{r}h^j(i)\\
&=\sum_{i=l}^{r}(ax^i+by^i)^k\\
\end{aligned}
$$
二项式展开 $(ax^i+by^i)^k$。
$$\begin{aligned}
H&=\sum_{i=l}^{r}\sum_{j=0}^{k}\footnotesize\begin{pmatrix} k\\ j \\\end{pmatrix}\normalsize(ax^i)^j(by^i)^{k-j}\\
&=\sum_{i=l}^{r}\sum_{j=0}^{k}\footnotesize\begin{pmatrix} k\\ j \\\end{pmatrix}\normalsize a^jx^{ij}b^{k-j}y^{i(k-j)}\\
&=\sum_{j=0}^{k}\footnotesize\begin{pmatrix} k\\ j \\\end{pmatrix}\normalsize a^jb^{k-j}\sum_{i=l}^{r}(x^jy^{k-j})^i
\end{aligned}
$$

这时，对于后面的部分，我们可以利用**等比数列求和**解决。

对于 $\footnotesize\begin{pmatrix} k\\ j \\\end{pmatrix}$ 的部分，只需预处理阶乘。

对于 $a$，$b$，$x$，$y$ 部分需手写实数乘，但因为根式部分相同，所以较好写。
### （三）等比数列求和部分
令 
$$p=x^jy^{k-j}$$
则：
$$\begin{aligned}
\sum_{i=l}^{r}(x^jy^{k-j})^i&=\sum_{i=l}^{r} p^i\\
\end{aligned}
$$
令
$$\begin{aligned}
P&=\sum_{i=l}^{r}p^i\\
pP&=\sum_{i=l+1}^{r+1}p^i\\
(p-1)P&=p^{r+1}-p^l\\
P&=\frac{p^{r+1}-p^l}{p-1}
\end{aligned}
$$
用快速幂即可。

**注意特判 $p=1$ 的情况**（卡了我一天）

### （四）常系数二次线性递推
对于 $h(i)=k_1h(i-1)+k_2h(i-2)$
求它的特征根，列方程 $x^2=k_1x+k_2$。

解得：
$$
\begin{cases}
  x_1=\frac{ k_1+\sqrt{k_1^2+4k_2}}{2} \\
  x_2=\frac{k_1-\sqrt{k_1^2+4k_2}}{2} \\
\end{cases}
$$

令
$$
\begin{cases}
  x=x_1 \\
  y=x_2 \\
\end{cases}
$$

则：
$$
\begin{cases}
  a+b=h(0) \\
  ax+by=h(1) \\
\end{cases}
$$

解得：
$$
\begin{cases}
  a=\frac{h(1)-h(0)y}{x-y} \\
  b=\frac{h(1)-h(0)x}{y-x} \\
\end{cases}
$$

这是便有：
$$h(i)=ax^i+by^i$$

-----
经带入易知:
$$f(i)=\frac{1+\sqrt{5}}{2\sqrt{5}}\times(\frac{1+\sqrt{5}}{2})^i-\frac{1-\sqrt{5}}{2\sqrt{5}}\times(\frac{1-\sqrt{5}}{2})^i$$

$$g(i)=\frac{\sqrt{3}-1}{2\sqrt{3}}\times(2+\sqrt{3})^i-\frac{\sqrt{3}+1}{2\sqrt{3}}\times(2-\sqrt{3})^i$$

### 三. 代码
```cpp
#include<bits/stdc++.h>
#define pow power
#define int long long
using namespace std;
template<typename T>void read(T &x)
{
	x=0;int f=1;
	char c=getchar();
	for(;!isdigit(c);c=getchar()) if(c=='-') f=-1;
	for(;isdigit(c);c=getchar()) x=(x<<3)+(x<<1)+c-'0';
	x=x*f;
}
const int mod=998244353,K=550;
int jc[K+10],xi[K+10][K+10],T,BASE=1;
int pow(int a,int k)
{
	if(!k) return 1;
	int tmp=pow(a,k/2);
	tmp=tmp*tmp%mod;
	if(k&1) tmp=tmp*a%mod;
	return tmp;
}
int inv(int x)
{
	return pow(x,mod-2);
}
struct rational 
{
	int a,b;
};
int l,r,k;
rational operator +(rational x,rational y)
{
	return rational{(x.a+y.a)%mod,(x.b+y.b)%mod};
}
rational operator -(rational x,rational y)
{
	return rational{(x.a-y.a+mod)%mod,(x.b-y.b+mod)%mod};
}
rational operator *(rational x,rational y)
{
	return rational{(x.a*y.a%mod+x.b*y.b%mod*BASE%mod)%mod,(x.a*y.b%mod+x.b*y.a%mod)%mod};
}
rational operator /(rational x,rational y)
{
	rational tmp={y.a,(mod-y.b)%mod};
	y=y*tmp;
	x=x*tmp;
	x.a=x.a*inv(y.a)%mod;
	x.b=x.b*inv(y.a)%mod;
	return x;
}
rational powr(rational a,int k)
{
	if(!k) return {1,0};
	rational tmp=powr(a,k/2);
	tmp=tmp*tmp;
	if(k&1) tmp=tmp*a;
	return tmp;
}
namespace nm2
{
	rational x[K+10],y[K+10];
	void init()
	{
		rational tmp1={inv(2),mod-inv(2)},tmp2={inv(2),inv(2)};
		x[0]=y[0]={1,0};
		for(int i=1;i<=K;i++)
		{
			x[i]=x[i-1]*tmp1;
			y[i]=y[i-1]*tmp2;
		}  
	}
	int sum(int kk)
	{
		rational ans={0,0};
		for(int j=0;j<=kk;j++)
		{
			int cc=jc[kk]*inv(jc[kk-j]*jc[j]%mod)%mod;
			if(j&1) cc=mod-cc;
			rational tmp=x[j]*y[kk-j];
			rational cur1;
			if(tmp.a==1&&tmp.b==0) ans.a=(ans.a+cc*((r-l+1)%mod)%mod)%mod;
			else 
			{
				cur1=(powr(tmp,r+2)-powr(tmp,l+1))/(tmp-(rational){1,0});
				ans=ans+(rational){cc*cur1.a%mod,cc*cur1.b%mod};
			}
		}
		ans=ans/powr({0,1},kk);
		return ans.a;
	}
	void solve()
	{
		BASE=5;
		init();
		while(T--)
		{
			int ans=0;
			read(l);
			read(r);
			read(k);
			for(int i=1;i<=k;i++) ans=(ans+xi[k][i]*sum(i)%mod)%mod;
			cout<<ans*inv(jc[k]*((r-l+1)%mod)%mod)%mod<<"\n";
		}
	}
}
namespace nm3
{
	rational x[K+10],y[K+10],a[K+10],b[K+10];
	int l,r,k;
	void init()
	{
		rational tmpx={2,1},tmpy={2,mod-1},tmpa={1,1},tmpb={mod-1,1};
		x[0]=y[0]=a[0]=b[0]={1,0};
		for(int i=1;i<=K;i++)
		{
			x[i]=x[i-1]*tmpx;
			y[i]=y[i-1]*tmpy;
			a[i]=a[i-1]*tmpa;
			b[i]=b[i-1]*tmpb;
		}  
	}
	int sum(int kk)
	{
		rational ans={0,0};
		for(int j=0;j<=kk;j++)
		{
			int cc=jc[kk]*inv(jc[kk-j]*jc[j]%mod)%mod;
			rational tmpxi=a[j]*b[kk-j],tmp=x[j]*y[kk-j];
			rational cur1;
			if(tmp.a==1&&tmp.b==0) cur1={(r-l+1)%mod,0};
			else cur1=(powr(tmp,r+1)-powr(tmp,l))/(tmp-(rational){1,0});
			cur1=cur1*tmpxi;
			ans=ans+(rational){cc*cur1.a%mod,cc*cur1.b%mod};
		}
		ans=ans/powr({0,2},kk);
		return ans.a;
	}
	void solve()
	{
		BASE=3;
		init();
		while(T--)
		{
			int ll,rr,ans=0;
			read(ll);
			read(rr);
			read(k);
			l=(ll+1)/2;
			r=rr/2;
			for(int i=1;i<=k;i++) ans=(ans+xi[k][i]*sum(i)%mod)%mod;
			cout<<ans*inv(jc[k]*((rr-ll+1)%mod)%mod)%mod<<"\n";
		}
	}
}
signed main()
{
//	freopen("calc.in","r",stdin);
//	freopen("calc.out","w",stdout);
	jc[0]=1;
	for(int i=1;i<=K;i++) jc[i]=jc[i-1]*i%mod;
	read(T);
	int m;
	read(m);
	xi[1][1]=1;
	for(int i=2;i<=K;i++)
		for(int j=0;j<=K;j++)
		{
			xi[i][j+1]+=xi[i-1][j];
			xi[i][j]+=xi[i-1][j]*(mod-((i-1)%mod))%mod;
			xi[i][j]%=mod;
			xi[i][j+1]%=mod;
		}
	if(m==2) nm2::solve();
	else nm3::solve();
	return 0;
}
```
