# [P12087](https://www.luogu.com.cn/problem/P12087)

## 题目描述

给定一个 $n$ 位数 $x$。你需要计算**不大于** $x$ 的**非负整数**中，有多少非负整数在十进制表示下不含 $13$ 作为（连续）子串。

额外地，有 $q$ 次操作：

- $\texttt{1}$ $l$ $r$：将 $x$ 视为字符串，将 $x$ 的子串 $x_lx_{l+1}\ldots x_r$ 视为数字 $y$（$y=\overline{x_lx_{l+1}\ldots x_r}$）。计算**不大于** $y$ 的**非负整数**中，有多少非负整数在十进制表示下不含 $13$ 作为（连续）子串。
- $\texttt{2}$ $p$ $d$：将 $x$ 的第 $p$ 位替换成 $d$。

以上所有操作答案对 $(10^9+7)$ 取模。

**注意 $x$ 和 $y$ 可能有前导零。所有的答案都要对 $(10^9+7)$ 取模。**

## 分析

## Step1 数位 dp

先不考虑对 $x$ 的替换，那就是计算**不大于** $y$ 的**非负整数**中，有多少非负整数在十进制表示下不含 $13$ 作为（连续）子串。

那这就是单纯的数位 dp，此时的时间复杂度为 $O(n \times k)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define FIA(s) freopen(s".in","r",stdin),freopen(s".ans","w",stdout)
#define FIO(s) freopen(s".in","r",stdin),freopen(s".out","w",stdout)
const int _=1e5+5,mod=1e9+7;
int m,n,o,l,r,a[_],f[_][2];
char c[_];
inline int rmod(int x){	return x-=mod,x+(x>>31&mod);}
inline int dfs(int l,int u,int up,int fl)
{	if(u==0)	return 1;
	if(!up&&f[u][fl]!=-1)	return f[u][fl];
	int R=9,ans=0;
	if(up)	R=a[u+l];
	for(int i=0;i<=R;i++)
	{	if(fl&&i==3)	continue;
		ans=rmod(ans+dfs(l,u-1,up&&i==R,i==1));
	}
	if(!up)	f[u][fl]=ans;
	return ans;
}
signed main()
{	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
//	FIO("number");
	memset(f,-1,sizeof f);
	cin>>m>>n>>c+1;
	for(int i=1;i<=m;i++)	a[m+1-i]=c[i]-'0';
	cout<<dfs(0,m,1,0)<<'\n';
	while(n--)
	{	cin>>o>>l>>r;
		if(o==2)	a[m+1-l]=r;
		else
		{	for(int i=1;i<=m;i++)	f[i][0]=f[i][1]=-1;
			cout<<dfs(m-r,r-l+1,1,0)<<'\n';
		}
	}
	return 0;
}
```

## Step1.5 ~~不知名~~优化

~~注意到~~ $f$ 数组其实与 $a$ 数组无关，所以可以不清空 $f$ 数组。时间复杂度似乎没变，当 $up=1$ 时还是要正常更新，但由于在长度较长的情况下上界可能是不合法的，导致每次所用时间并不多，实测用时为 $115ms$，可以通过。**卡一卡还是能卡掉的**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define FIA(s) freopen(s".in","r",stdin),freopen(s".ans","w",stdout)
#define FIO(s) freopen(s".in","r",stdin),freopen(s".out","w",stdout)
const int _=1e5+5,mod=1e9+7;
int m,n,o,l,r,a[_],f[_][2];
char c[_];
inline int rmod(int x){	return x-=mod,x+(x>>31&mod);}
inline int dfs(int l,int u,int up,int fl)
{	if(u==0)	return 1;
	if(!up&&f[u][fl]!=-1)	return f[u][fl];
	int R=9,ans=0;
	if(up)	R=a[u+l];
	for(int i=0;i<=R;i++)
	{	if(fl&&i==3)	continue;
		ans=rmod(ans+dfs(l,u-1,up&&i==R,i==1));
	}
	if(!up)	f[u][fl]=ans;
	return ans;
}
signed main()
{	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
//	FIO("number");
	memset(f,-1,sizeof f);
	cin>>m>>n>>c+1;
	for(int i=1;i<=m;i++)	a[m+1-i]=c[i]-'0';
	cout<<dfs(0,m,1,0)<<'\n';
	while(n--)
	{	cin>>o>>l>>r;
		if(o==2)	a[m+1-l]=r;
		else	cout<<dfs(m-r,r-l+1,1,0)<<'\n';
	}
	return 0;
}
```

## Step2 优化

接下来是正常优化。

设 $f_{i,0/1,0/1}$ 为在前 $i-1$ 位确定，是否顶到数组上界且前一位为 $1$ 的方案数。递推式如下。

$$
f_{i,0,0}=9 \times f_{i-1,0,0}+f_{i-1,0,1}\\
f_{i,0,1}=8 \times f_{i-1,0,0}+f_{i-1,0,1}\\
f_{i,1,0}=
\begin{cases}
f_{i-1,1,0}&a_i=0\\
f_{i-1,0,0}+f_{i-1,1,1}&a_i=1\\
(a_i-1)\times f_{i-1,0,0}+f_{i-1,0,1}+f_{i-1,1,0}&a_i\ge 2
\end{cases}\\
f_{i,1,1}=
\begin{cases}
f_{i-1,1,0}&a_i=0\\
f_{i-1,0,0}+f_{i-1,1,1}&a_i=1\\
f_{i-1,0,0}+f_{i-1,0,1}+f_{i-1,1,0}&a_i=2\\
2 \times f_{i-1,0,0}+f_{i-1,0,1}&a_i=3\\
(a_i-2)\times f_{i-1,0,0}+f_{i-1,0,1}+f_{i-1,1,0}&a_i\ge 4
\end{cases}\\
$$

$f_i$ 的状态量并不多，不妨用矩阵乘法优化。

$$
dp_i=\begin{bmatrix}
f_{i,0,0}&f_{i,0,1}&f_{i,1,0}&f_{i,1,1}
\end{bmatrix}\\
dp_{i-1} \times b_{a_i}=dp_i\\
b_0=\begin{bmatrix}
9&8&0&0\\
1&1&0&0\\
0&0&1&1\\
0&0&0&0\\
\end{bmatrix}\\
b_1=\begin{bmatrix}
9&8&1&1\\
1&1&0&0\\
0&0&0&0\\
0&0&1&1\\
\end{bmatrix}\\
b_2=\begin{bmatrix}
9&8&1&1\\
1&1&1&1\\
0&0&1&1\\
0&0&0&0\\
\end{bmatrix}\\
b_3=\begin{bmatrix}
9&8&2&2\\
1&1&1&1\\
0&0&1&0\\
0&0&0&0\\
\end{bmatrix}\\
a\ge 4,
b_a=\begin{bmatrix}
9&8&a-1&a-2\\
1&1&1&1\\
0&0&1&1\\
0&0&0&0\\
\end{bmatrix}\\
c=\begin{bmatrix}
1&1&1&1
\end{bmatrix}\\
$$

这样求值一次时间复杂度为 $O(n)$。从第 $l$ 位到第 $r$ 位答案就是 $c \times b_{a_{n+1-r}} \times b_{a_{n+2-r}} \times ... \times b_{a_{n+1-l}}$ 矩阵第一行第三列的值。

题目就变成了给定 $n$ 个矩阵，需要单点修改与求区间积，可以用线段树或者树状数组维护。用树状数组维护需要矩阵求逆，代码量与时间复杂度的常数也与线段树接近。总之，线段树是本题的较好选择。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ls rt*2
#define rs rt*2+1
const int mod=1e9+7,_=1e5+5;
int n,q,o,x,y,a[_];
char A[_];
struct Mat
{	int a[4][4];
	Mat(int _a=0){	memset(a,0,sizeof a),a[0][0]=a[1][1]=a[2][2]=a[3][3]=_a;}
	inline int* operator[](int x){	return a[x];}
	inline void out(){	for(int i=0;i<4;i++,cout<<'\n')	for(int j=0;j<4;j++)	cout<<a[i][j]<<' ';}
	inline Mat operator*(Mat o)
	{	Mat b;
		for(int i=0;i<4;i++)	for(int j=0;j<4;j++)
		{	unsigned long long s=0;
			for(int k=0;k<4;k++)	s=s+1ull*a[i][k]*o.a[k][j];
			b.a[i][j]=s%mod;
		}
		return b;
	}
}	b[10],tr[_*4],c;
inline void B(int rt,int L,int R)
{	if(L==R)	return tr[rt]=b[a[L]],void();
	int M=L+R>>1;
	B(ls,L,M),B(rs,M+1,R),tr[rt]=tr[ls]*tr[rs];
}
inline void C(int rt,int L,int R,int p,int x)
{	if(L==R)	return tr[rt]=b[x],void();
	int M=L+R>>1;
	if(p<=M)	C(ls,L,M,p,x);
	else	C(rs,M+1,R,p,x);
	tr[rt]=tr[ls]*tr[rs];
}
inline void Q(int rt,int L,int R,int l,int r,Mat &x)
{	if(l<=L&&R<=r)	return x=x*tr[rt],void();
	int M=L+R>>1;
	if(l<=M)	Q(ls,L,M,l,r,x);
	if(M<r)	Q(rs,M+1,R,l,r,x);
}
signed main()
{	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q>>A+1;
	for(int i=1;i<=n;i++)	a[i]=A[n+1-i]-'0';
	b[0][0][0]=9,b[0][0][1]=8,b[0][1][0]=b[0][1][1]=b[0][2][2]=b[0][2][3]=1;
	b[1][0][0]=9,b[1][0][1]=8,b[1][1][0]=b[1][1][1]=b[1][0][2]=b[1][0][3]=b[1][3][2]=b[1][3][3]=1;
	b[2][0][0]=9,b[2][0][1]=8,b[2][1][0]=b[2][1][1]=b[2][0][2]=b[2][0][3]=b[2][1][2]=b[2][1][3]=b[2][2][2]=b[2][2][3]=1;
	b[3][0][0]=9,b[3][0][1]=8,b[3][0][2]=b[3][0][3]=2,b[3][1][0]=b[3][1][1]=b[3][1][2]=b[3][1][3]=b[3][2][2]=1;
	for(int i=4;i<=9;i++)	b[i][0][0]=9,b[i][0][1]=8,b[i][0][2]=i-1,b[i][0][3]=i-2,b[i][1][0]=b[i][1][1]=b[i][1][2]=b[i][1][3]=b[i][2][2]=b[i][2][3]=1;
	B(1,1,n),c=Mat(),c[0][0]=c[0][1]=c[0][2]=c[0][3]=1,c=c*tr[1],cout<<c[0][2]<<'\n';
	while(q--)
	{	cin>>o>>x>>y;
		if(o==1)	c=Mat(),c[0][0]=c[0][1]=c[0][2]=c[0][3]=1,Q(1,1,n,n+1-y,n+1-x,c),cout<<c[0][2]<<'\n';
		else	C(1,1,n,n+1-x,y);
	}
	return 0;
}
```

时间复杂度为 $O((n+q) \log n)$。
