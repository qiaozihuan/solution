赛时被我 AC 了，不过 T3 没有过，喜提300分（不嘻嘻）。

## 题目简述
定义 $a(x)$ 为 $x$ 所有质因子的和，给定 $m_1,k$ 和数组 $w$ ，定义 $\max\limits_{1\le j<i}\{\dfrac{m_j}{a(\operatorname{lcm}(w_i,w_j))+a(\gcd(w_i,w_j))}+k\}$，求 $\sum\limits_{i=1}^nm_i$。

## 题解
首先要证明一个事实 $a(\gcd(x,y))+a(\text{lcm}(x,y))=a(x)+a(y)$，这是因为对于某个质数 $p$：

1. 如果 $p$ 是 $x,y$ 的公因子，那么 $p$ 是 $\gcd(x,y)$ 和 $\text{lcm}(x,y)$ 的因子，在左式中要被加上两次，而在右式也会被加上两次。
1. 如果 $p$ 是 $x,y$ 其中一个的因子，那么 $p$ 是 $\text{lcm}(x,y)$ 的因子，但不是 $\gcd(x,y)$ 的因子，在左式中要被加上一次，而在右式也会被加上一次。
1. 如果 $p$ 不是 $x,y$ 其中任何一个的因子，那么 $p$ 不是 $\gcd(x,y)$ 和 $\text{lcm}(x,y)$ 其中任何一个的因子，在左右两式都不会被加上。

由于上述讨论对所有 $p$ 均成立，所以每个质数对左右两式的贡献相等，根据定义，等式得证。

这样我们就可以完成化简：
$$\max\limits_{1\le j<i}\{\dfrac{m_j}{a(\operatorname{lcm}(w_i,w_j))+a(\gcd(w_i,w_j))}+k\}=\max\limits_{1\le j<i}\{\dfrac{m_j}{a(w_i)+a(w_j)}\}+k$$
为了快速求出右侧 $\max$ 的结果，需要使用数据结构维护，但是维护分式并没有很好的方法，注意到对于每个固定的 $j$ ，分子是常数，不确定的值全部在分母，所以考虑对 $\max$ 取倒数得：
$$\begin{aligned}\max\limits_{1\le j<i}\{\frac{m_j}{a(w_i)+a(w_j)}\}+k&=(\min\limits_{1\le j<i}\{\frac{a(w_i)+a(w_j)}{m_j}\})^{-1}+k\\&=(\min\limits_{1\le j<i}\{\frac{a(w_i)}{m_j}+\frac{a(w_j)}{m_j}\})^{-1}+k\end{aligned}$$
这样就得到了维护直线方程的结果。

使用李超线段树，维护对于每个点直线 $\dfrac{a(w_j)}{m_j}+\dfrac{1}{m_j}x$ 的最小值，在得到每个新的 $m_j$ 以后把上述直线加入线段树即可。

## 复杂度分析
那么线段树维护的点的值域 $V$ 是多少呢？我们将要证明 $V\le182376$，即 $\forall n\le182376,有a(n)\le182376$，当然可以暴力枚举，但是这里有一个优雅的方法。

只需证明 $a(n)\le n$ 即可，不妨设 $n=\prod\limits_{p\in\mathbb{P}}p^{e_p}\ge\prod\limits_{p\in\mathbb{P}}p$，由于上述乘积是有限的，我们将每一项**降序**排列为 $p_1,p_2,\cdots,p_k$，只需证明 $\prod\limits_{i=1}\limits^{k}p_i\ge\sum\limits_{i=1}\limits^{k}p_i$ ，对 $k$ 使用数学归纳法。

当 $k=1$ 时显然成立，当命题对于 $k-1$ 成立时，有

$$\prod\limits_{i=1}\limits^{k}p_i=p_k\prod\limits_{i=1}\limits^{k-1}p_i\ge p_k\sum\limits_{i=1}\limits^{k-1}p_i\ge2\sum\limits_{i=1}\limits^{k-1}p_i\ge\sum\limits_{i=1}\limits^{k}p_i$$
此处第一个不等号成立是因为数学归纳法，第二个不等号成立是因为 $p_k$ 是质数，所以 $p_k\ge2$，第三个不等号成立是因为 $p_i$ 降序排列，所以 $\sum\limits_{i=1}\limits^{k-1}p_i\ge p_k$。因此证明了 $$\prod\limits_{i=1}\limits^{k}p_i\ge\sum\limits_{i=1}\limits^{k}p_i$$

综上所述
$$n=\prod\limits_{p\in\mathbb{P}}p^{e_p}\ge\prod\limits_{p\in\mathbb{P}}p=\prod\limits_{i=1}\limits^{k}p_i\ge\sum\limits_{i=1}\limits^{k}p_i=a(n)$$
命题证毕。

使用筛法求出所有 $a(w_i)$ 的结果，然后使用每次 $O(\log^2V)$ 复杂度的李超线段树递推求出 $m_i$ ，最后求和，整体时间复杂度 $O(n\log^2V)$，可以通过。（好吧，其实我没用筛法，不过问题不大）

开了`long double`，不开被炸精度了。

## 代码
```cpp
#include <bits/stdc++.h>
#define double long double
using namespace std;
const int N=2e5+10;
const double inf=1e9;
struct LC_SGT
{
	struct line
	{
		double k,b;
	}p[N];
	int cnt,s[N<<2];
	double calc(int i,double d)
	{
		return p[i].b+p[i].k*d;
	}
	int ls(int x)
	{
		return x<<1;
	}
	int rs(int x)
	{
		return x<<1|1;
	}
	void upd(int rt,int pl,int pr,int u)
	{
		int &v=s[rt];
		int mid=pl+pr>>1;
		if(calc(u,mid)<calc(v,mid))
		{
			swap(u,v);
		}
		if(calc(u,pl)<calc(v,pl))
		{
			upd(ls(rt),pl,mid,u);
		}
		if(calc(u,pr)<calc(v,pr))
		{
			upd(rs(rt),mid+1,pr,u);
		}
		return;
	}
	void update(int rt,int pl,int pr,int l,int r,int u)
	{
		if(l<=pl&&r>=pr)
		{
			upd(rt,pl,pr,u);
			return;
		}
		int mid=pl+pr>>1;
		if(l<=mid)
		{
			update(ls(rt),pl,mid,l,r,u);
		}
		if(r>mid)
		{
			update(rs(rt),mid+1,pr,l,r,u);
		}
		return;
	}
	double query(int rt,int l,int r,int d)
	{
		if(d>r||d<l)
		{
			return inf;
		}
		int mid=l+r>>1;
		double res=calc(s[rt],d);
		if(l==r)
		{
			return res;
		}
		return min({res,query(ls(rt),l,mid,d),query(rs(rt),mid+1,r,d)});
	}
}g;
int n,k,w[N],a[N];
double m[N],res;
int geta(int x)
{
	int r=0;
	for(int i=2;i*i<=x;i++)
	{
		if(x%i==0)
		{
			r+=i;
			while(x%i==0)
			{
				x/=i;
			}
		}
	}
	if(x!=1)
	{
		r+=x;
	}
	return r;
}
signed main()
{
	cin>>n>>m[1]>>k;
	for(int i=1;i<=n;i++)
	{
		cin>>w[i];
		a[w[i]]=geta(w[i]);
	}
	g.p[0]={0.0,inf};
	g.p[++g.cnt]={1/m[1],a[w[1]]/m[1]};
	g.update(1,1,200000,1,200000,g.cnt);
	for(int i=2;i<=n;i++)
	{
		m[i]=k+1/g.query(1,1,200000,a[w[i]]);
		g.p[++g.cnt]={1/m[i],a[w[i]]/m[i]};
		g.update(1,1,200000,1,200000,g.cnt);
	}
	for(int i=1;i<=n;i++)
	{
		res+=m[i];
	}
	printf("%.15Lf",res);
	return 0;
}
```
