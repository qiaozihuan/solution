模拟赛遇到的，场上写挂了没有场切（大悲）。

## 思路

考虑最暴力思路：开 $63$ 棵线段树维护每一位，注意 $n,q\le 10^6$，所以显然会时间空间一起爆炸，考虑压位，设 $f$ 表示区间内所有数全部为 $1$ 的二进制位集合，$g$ 表示**仅有一个数为 $0$ 其余为 $1$** 的二进制位集合，显然：

$$
\begin{align*}
f_p&\leftarrow f_{ls}\cap f_{rs}\\
g_p&\leftarrow (g_{ls}\cap f_{rs})\cup(g_{rs}\cap f_{ls})
\end{align*}
$$

单点赋值直接改即可，对于区间与修改，相当于让区间内的一些位全部修改为 $0$，所以显然：

$$
\begin{align*}
f_p&\leftarrow f_{p}\cap x\\
g_p&\leftarrow g_{p}\cap x
\end{align*}
$$


::::warning[警告]
对于叶子节点， $g\leftarrow \neg f$，修改、下传标记时需要特判！
::::

查询时找到 $g$ 中的最高位（若 $g=\varnothing$ 直接特判输出 $f$ 即可），然后线段树二分找到 $0$ 所在位置 $x$，大部分题解的写法是直接查询 $f_{[l,x-1]}$ 和 $f_{[x+1,r]}$，有个常数更小的写法：单点查询 $x$ 点的 $g$，答案即为 $f_{[l,r]}\cup (g_{[l,r]}\cap g_x)$。

::::warning[警告]
线段树二分的时候需要查询区间与，这时候查询可以直接传入这一节点，不要从 $[1,n]$ 开始往下，否则复杂度会退化成 $O(log^2n)$。
::::

## 代码

```cpp
#include<iostream>
#include<climits>
using namespace std;
const int N=1e6+5;
int n,q;
unsigned long long a[N];
struct tree
{
	int l,r;
	unsigned long long f,g,lazy;
	#define l(x) c[x].l
	#define r(x) c[x].r
	#define f(x) c[x].f
	#define g(x) c[x].g
	#define lazy(x) c[x].lazy
}c[N<<2];
void pushup(int p)
{
	f(p)=(f(p<<1)&f((p<<1)|1));
	g(p)=((g(p<<1)&f((p<<1)|1))|(g((p<<1)|1)&f(p<<1)));
}
void build(int p,int l,int r)
{
	l(p)=l,r(p)=r,lazy(p)=ULLONG_MAX;
	if(l==r)
	{
		f(p)=a[l];
		g(p)=(~a[l]);
		return;
	}
	int mid=(l+r)>>1;
	build(p<<1,l,mid);
	build((p<<1)|1,mid+1,r);
	pushup(p);
}
void spread(int p)
{
	if(lazy(p)!=ULLONG_MAX)
	{
		lazy(p<<1)&=lazy(p);
		lazy((p<<1)|1)&=lazy(p);
		f(p<<1)&=lazy(p);
		f((p<<1)|1)&=lazy(p);
		if(l(p<<1)==r(p<<1))
			g(p<<1)=(~f(p<<1));
		else
			g(p<<1)&=lazy(p);
		if(l((p<<1)|1)==r((p<<1)|1))
			g((p<<1)|1)=(~f((p<<1)|1));
		else
			g((p<<1)|1)&=lazy(p);
		lazy(p)=ULLONG_MAX;
	}
}
void change(int p,int l,int r,unsigned long long x)
{
	if(l<=l(p)&&r>=r(p))
	{
		lazy(p)&=x;
		f(p)&=x;
		if(l(p)==r(p))
			g(p)=(~f(p));
		else
			g(p)&=x;
		return;
	}
	spread(p);
	int mid=(l(p)+r(p))>>1;
	if(l<=mid)
		change(p<<1,l,r,x);
	if(r>mid)
		change((p<<1)|1,l,r,x);
	pushup(p);
}
void change(int p,int x,unsigned long long d)
{
	if(l(p)==r(p))
	{
		f(p)=d;
		g(p)=(~d);
		return;
	}
	spread(p);
	int mid=(l(p)+r(p))>>1;
	if(x<=mid)
		change(p<<1,x,d);
	else
		change((p<<1)|1,x,d);
	pushup(p);
}
unsigned long long ask_f(int p,int l,int r)
{
	if(l<=l(p)&&r>=r(p))
		return f(p);
	spread(p);
	int mid=(l(p)+r(p))>>1;
	unsigned long long ans=ULLONG_MAX;
	if(l<=mid)
		ans&=ask_f(p<<1,l,r);
	if(r>mid)
		ans&=ask_f((p<<1)|1,l,r);
	return ans;
}
tree ask_g(int p,int l,int r)
{
	if(l<=l(p)&&r>=r(p))
		return c[p];
	spread(p);
	int mid=(l(p)+r(p))>>1;
	if(l<=mid&&r>mid)
	{
		tree ls=ask_g(p<<1,l,r);
		tree rs=ask_g((p<<1)|1,l,r);
		tree node={0,0,0,0,0};
		node.f=(ls.f&rs.f);
		node.g=((ls.f&rs.g)|(ls.g&rs.f));
		return node;
	}
	else if(l<=mid)
		return ask_g(p<<1,l,r);
	else
		return ask_g((p<<1)|1,l,r);
}
int ask_id(int p,int l,int r,int x)
{
	if(l(p)==r(p))
		return l(p);
	spread(p);
	int mid=(l(p)+r(p))>>1;
	if(l<=mid&&r>mid)
	{
		if((ask_f(p<<1,l,mid)>>x)&1)
			return ask_id((p<<1)|1,l,r,x);
		return ask_id(p<<1,l,r,x);
	}
	else if(l<=mid)
		return ask_id(p<<1,l,r,x);
	else
		return ask_id((p<<1)|1,l,r,x);
}
int main()
{
//	freopen("energy.in","r",stdin);
//	freopen("energy.out","w",stdout);
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++)
		scanf("%llu",&a[i]);
	build(1,1,n);
	while(q--)
	{
		int op;
		scanf("%d",&op);
		if(op==1)
		{
			int l,r;
			unsigned long long x;
			scanf("%d%d%llu",&l,&r,&x);
			change(1,l,r,x);
		}
		else if(op==2)
		{
			int x;
			unsigned long long d;
			scanf("%d%llu",&x,&d);
			change(1,x,d);
		}
		else
		{
			int l,r;
			scanf("%d%d",&l,&r);
			unsigned long long ans=ask_f(1,l,r),res=ask_g(1,l,r).g;
			if(res!=0)
			{
				int id=ask_id(1,l,r,63-__builtin_clzll(res));
				ans|=(res&ask_g(1,id,id).g);
//				ans=ask_f(1,l,id-1)&ask_f(1,id+1,r);
			}
			printf("%llu\n",ans);
		}
	}
	return 0;
}
```
