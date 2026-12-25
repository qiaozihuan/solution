upd on 2026/9/18：添加了树套树的代码实现。

首先我们先思考如何解决查询操作，

先给结论：
对于 $n$ 个实数 $x_1\ge x_2\ge\cdots\ge x_n\ge 0$，现在我们将它们分成 $k$ 个非空可重集 $S_1,S_2,\cdots,S_k$，令 $a_i=\frac{\sum_{x\in S_i}x}{|S_i|}$，$a$ 的平均值 $\frac{\sum_{i=1}^k a_i}{k}$ 最大为

$$\frac{\sum_{i=1}^{k-1}x_i+\frac{\sum_{i=k}^{n}x_i}{n-k+1}}{k}$$

::::info[证明]
原问题可以转换为：

给定 $n$ 个实数 $x_1,x_2,\cdots,x_n$，现在我们将它们分成 $k$ 个非空可重集 $S_1,S_2,\cdots,S_k$，令 $a_i=\frac{\sum_{x\in S_i}x}{|S_i|}$，求 $\frac{\sum_{i=1}^k a_i}{k}$ 的最大值。

首先，求 $\frac{\sum_{i=1}^k a_i}{k}$ 的最大值等价于求 $\sum_{i=1}^k a_i$ 的最大值。

假设在某种最优划分中，存在两个集合 $A$、$B$ 的大小均不小于 $2$，设 $|A|=a\ge2$，$|B|=b\ge2$，其平均值分别为 $\mu_A$ 与 $\mu_B$，不妨设 $\mu_A\ge \mu_B$，同时令 $M$ 为 $A$ 中的最大值。

现在考虑一种新的划分，只将一个 $M$ 保留在 $A$ 中，其余全部放入 $B$ 中，计算贡献变化：

- 原来的最优划分中，贡献为 $\mu_A+\mu_B$。
- 新的划分中，贡献为 $M+\frac{a\mu_A+b\mu_B-M}{a+b-1}$。

计算差值：

$
\begin{aligned}
\Delta&=M+\frac{a\mu_A+b\mu_B-M}{a+b-1}-(\mu_A+\mu_B)\\
&=\frac{(a+b-1)M+a\mu_A+b\mu_B-M-(a+b-1)(\mu_A+\mu_B)}{a+b-1}\\
&=\frac{(a+b-2)M-(b-1)\mu_A-(a-1)\mu_B}{a+b-1}
\end{aligned}
$

因为 $M\ge\mu_A\ge\mu_B$，所以有：

$
\begin{aligned}
\Delta &\ge \frac{(a+b-2)\mu_A-(b-1)\mu_A-(a-1)\mu_B}{a+b-1}\\
&=\frac{(a-1)(\mu_A-\mu_B)}{a+b-1}
\end{aligned}
$

因为 $a,b\ge 2$ 且 $\mu_A\ge\mu_B$，所以 $\Delta\ge0$。

也就是说，进行以上操作不会使答案变劣，由于我们选择的是一种最优方案，所以最优方案一定可以写成 $k-1$ 个数单独成集，剩下 $n-k+1$ 个数成集的形式。

设 $T$ 为单元素集合内的所有元素，$S$ 为剩余元素组成集合，则有 $|T|=k-1$，$|S|=n-k+1$，所以当前的贡献为：

$$
\sum_{x\in T}x+\frac{\sum_{x\in S}x}{n-k+1}
$$

令 $tot=\sum_{i=1}^n x_i$，则 $\sum_{x\in S}x=tot-\sum_{x\in T}x$。

将 $\sum_{x\in S}x=tot-\sum_{x\in T}x$ 代入 $\sum_{x\in T}x+\frac{\sum_{x\in S}x}{n-k+1}$，得：

$$
\begin{aligned}
\sum_{x\in T}x+\frac{\sum_{x\in S}x}{n-k+1}&=\sum_{x\in T}x+\frac{tot-\sum_{x\in T}x}{n-k+1}\\
&=\frac{tot}{n-k+1}+(1-\frac{1}{n-k+1})\sum_{x\in T}x
\end{aligned}
$$

因为 $\frac{tot}{n-k+1}$ 为定值且 $1-\frac{1}{n-k+1}\ge 0$，所以若要使结果更大，应最大化 $\sum_{x\in T}x$，即 $T$ 中的 $k-1$ 个元素应为前 $k-1$ 大。
::::

现在带上区间限制和单点修改，用树套树或整体二分维护区间内前 $k$ 大的和即可。

下面的码是树套树的，可能是实现原因导致这坨东西常数过大目前暂时无法通过，仅供参考。

https://www.luogu.com.cn/record/298306227 这个是在另外一个数据下的提交。

```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;// #define DEBUG 1  // 调试开关
struct IO {
#define MAXSIZE (1 << 20)
#define isdigit(x) (x >= '0' && x <= '9')
  char buf[MAXSIZE], *p1, *p2;
#if DEBUG
#else
  IO() : p1(buf), p2(buf){}

#endif
  char gc() {
#if DEBUG  // 调试，可显示字符
    return getchar();
#endif
    if (p1 == p2) p2 = (p1 = buf) + fread(buf, 1, MAXSIZE, stdin);
    return p1 == p2 ? ' ' : *p1++;
  }

  void read(int &x) {
    bool neg = false;
    x = 0;
    char ch = gc();
    for (; !isdigit(ch); ch = gc())
    #include<bits/stdc++.h>
#define LL long long
using namespace std;
struct IO {
#define MAXSIZE (1 << 20)
#define isdigit(x) (x >= '0' && x <= '9')
  char buf[MAXSIZE], *p1, *p2;
#if DEBUG
#else
  IO() : p1(buf), p2(buf){}

#endif
  char gc() {
#if DEBUG
    return getchar();
#endif
    if (p1 == p2) p2 = (p1 = buf) + fread(buf, 1, MAXSIZE, stdin);
    return p1 == p2 ? ' ' : *p1++;
  }

  void read(int &x) {
    bool neg = false;
    x = 0;
    char ch = gc();
    for (; !isdigit(ch); ch = gc())
      if (ch == '-') neg = true;
    if (neg)
      for (; isdigit(ch); ch = gc()) x = x * 10 + ('0' - ch);
    else
      for (; isdigit(ch); ch = gc()) x = x * 10 + (ch - '0');
  }

  void read(char *s) {
    char ch = gc();
    for (; isspace(ch); ch = gc());
    for (; !isspace(ch); ch = gc()) *s++ = ch;
    *s = 0;
  }
} io;
const int N=2e5+1;
struct Segment_Tree
{
	int ls,rs,cnt;
	LL sum;
}tree[N*361];
struct Problem
{
	int op,x,y,z;
}P[N];
int root[N],n,Q,A[N<<1],a[N],cnt,tot,L[20],R[20],totl,totr,bin[N*361],top;
LL sum[N];
void update(int &id,int l,int r,int p,int f)
{
	if(!id)id=top?bin[top--]:++tot;
	tree[id].cnt+=f;
	tree[id].sum+=A[p]*f;
	if(l==r)
	{
		if(tree[id].cnt==0)
		{
			bin[++top]=id;
			id=0;
		}
		return;
	}
	int mid=l+r>>1;
	if(p<=mid)update(tree[id].ls,l,mid,p,f);
	else update(tree[id].rs,mid+1,r,p,f);
	if(tree[id].cnt==0)
	{
		bin[++top]=id;
		id=0;
	}
}
int lowbit(int x)
{
	return x&-x;
}
void add(int p,int x,int f)
{
	while(p<=n)
	{
		update(root[p],1,cnt,x,f);
		sum[p]+=A[x]*f;
		p+=lowbit(p);
	}
}
void get_node(int p,bool f)
{
	if(f)totr=0;
	else totl=0;
	while(p)
	{
		if(f)R[++totr]=root[p];
		else L[++totl]=root[p];
		p-=lowbit(p);
	}
}
int get_cnt(bool f)
{
	int res=0;
	if(f)
	{
		for(int i=1;i<=totr;i++)
		{
			res+=tree[tree[R[i]].rs].cnt;
		}
	}
	else
	{
		for(int i=1;i<=totl;i++)
		{
			res+=tree[tree[L[i]].rs].cnt;
		}
	}
	return res;
}
LL get_sum(bool f)
{
	LL res=0;
	if(f)
	{
		for(int i=1;i<=totr;i++)
		{
			res+=tree[tree[R[i]].rs].sum;
		}
	}
	else
	{
		for(int i=1;i<=totl;i++)
		{
			res+=tree[tree[L[i]].rs].sum;
		}
	}
	return res;
}
void son(bool f)
{
	for(int i=1;i<=totl;i++)
	{
		if(f)L[i]=tree[L[i]].rs;
		else L[i]=tree[L[i]].ls;
	}
	for(int i=1;i<=totr;i++)
	{
		if(f)R[i]=tree[R[i]].rs;
		else R[i]=tree[R[i]].ls;
	}
}
LL query(int l,int r,int k)
{
	if(k==0)return 0;
	if(l==r)return (LL)A[l]*k;
	int l_cnt=get_cnt(0),r_cnt=get_cnt(1),mid=l+r>>1;
	if(r_cnt-l_cnt<k)
	{
		LL res=get_sum(1)-get_sum(0);
		son(0);
		return res+query(l,mid,k-r_cnt+l_cnt);
	}
	son(1);
	return query(mid+1,r,k);
}
LL ask(int p)
{
	LL res=0;
	while(p)
	{
		res+=sum[p];
		p-=lowbit(p);
	}
	return res;
}
long double get_ans(int l,int r,int k)
{
	get_node(l-1,0);
	get_node(r,1);
	LL x=query(1,cnt,k-1);
	return ((long double)x+(long double)(ask(r)-ask(l-1)-x)/(r-l-k+2))/k;
}
signed main()
{
	io.read(n);
	for(int i=1;i<=n;i++)
	{
		io.read(a[i]);
		A[i]=a[i];
	}
	io.read(Q);
	cnt=n;
	for(int i=1,op,x,y,z;i<=Q;i++)
	{
		io.read(op);
		io.read(x);
		io.read(y);
		if(op==2)io.read(z);
		else A[++cnt]=y;
		P[i]={op,x,y,z};
	}
	sort(A+1,A+1+cnt);
	cnt=unique(A+1,A+1+cnt)-A-1;
	for(int i=1;i<=n;i++)
	{
		a[i]=lower_bound(A+1,A+1+cnt,a[i])-A;
		add(i,a[i],1);
	}
	for(int i=1;i<=Q;i++)
	{
		if(P[i].op==1)
		{
			add(P[i].x,a[P[i].x],-1);
			a[P[i].x]=lower_bound(A+1,A+1+cnt,P[i].y)-A;
			add(P[i].x,a[P[i].x],1);
		}
		else printf("%.3Lf\n",get_ans(P[i].x,P[i].y,P[i].z));
	}
	return 0;
}
```
