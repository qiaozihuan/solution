## 前置知识

[吉司机线段树](https://www.luogu.com.cn/problem/P10639)。

## 题目大意

实现一个数据结构，支持区间取 $\max$，区间赋值，区间查询。

## 思路

一眼看过去，这不就是吉司机板子加一个区间赋值再加一个奇奇怪怪的查询吗。

对于区间赋值，最常见的做法是新加一个懒标记，但我认为太难打了，于是我们可以发现，区间赋值可以等同于区间取 $\max$ 和区间取 $\min$ 各做一次，直接用板子就行。

对于这个奇怪的查询，我们可以注意到，题面中，有：

> `2 u v c`，对于 $\forall i \in [u,v]$，将 $a_i$ 更改为 $\max(a_i+c,0)$；

和

> 对于操作 $1$，保证 $0\leq c\leq 10^9$。

由这些我们可以知道，序列中，每个元素都是正整数，而正整数的最小值是 $0$，吉司机线段树又恰好维护了区间最小值和区间最小值个数，那么我们就可以在区间内看最小值是不是 $0$，如果是，那么返回最小值个数，否则返回 $0$。

对于这个修改，我们可以把它拆成两个操作，先区间加 $c$，再区间和 $0$ 取 $\max$。

## 复杂度分析

- 操作 $1$ $O(2 \log^2 n)$；
- 操作 $2$ $O(\log n + \log^2 n)$；
- 操作 $3$ $O(\log n)$。

总复杂度 $O(m \log^2 n)$，对于 $10^5$ 的数据来说可以接受。

## 代码

**注意：十年 OI 一场空，不开 long long 见祖宗！！！**

```cpp
#include<bits/stdc++.h>
#define ll long long
#define F for
#define W while
#define lch (i*2)
#define rch (i*2+1)
using namespace std;
inline int read()
{
	int x = 0,f = 1;
	char ch = getchar();
	while (ch < '0' || ch > '9') {
		if (ch == '-') f = -1;
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9') {
		x = x*10 + (ch - '0');
		ch = getchar();
	}
	return x*f;
}
inline void write(ll x)
{
	if (x < 0) {
		putchar('-');
		x = -x;
	}
	if (x > 9) write(x / 10);
	putchar(x % 10 + '0');
}
const int MAXN=3e5+5;
const ll INF=0x3f3f3f3f3f3f3f3f;//注意要 long long的最大值
struct klein
{
	int l,r;
	ll maxx;//最大值
	ll minn;//最小值
	int max_cnt;//最大值个数
	int min_cnt;//最小值个数
	ll sec_max;//次大值
	ll sec_min;//次小值
	ll add1;//对区间最大值的懒标记
	ll add2;//整个区间的懒标记
	ll add3;//对区间最小值的懒标记
}tree[4*MAXN];
int n,m;
int a[MAXN];
//下面是吉司机线段树模板
inline void push_up(int i)
{
	tree[i].maxx=max(tree[lch].maxx,tree[rch].maxx);
	tree[i].minn=min(tree[lch].minn,tree[rch].minn);
	
	if(tree[lch].maxx>tree[rch].maxx)
	{
		tree[i].max_cnt=tree[lch].max_cnt;
		tree[i].sec_max=max(tree[lch].sec_max,tree[rch].maxx);
	}
	else if(tree[lch].maxx==tree[rch].maxx)
	{
		tree[i].max_cnt=tree[lch].max_cnt+tree[rch].max_cnt;
		tree[i].sec_max=max(tree[lch].sec_max,tree[rch].sec_max);
	}
	else
	{
		tree[i].max_cnt=tree[rch].max_cnt;
		tree[i].sec_max=max(tree[lch].maxx,tree[rch].sec_max);
	}
	
	if(tree[lch].minn<tree[rch].minn)
	{
		tree[i].min_cnt=tree[lch].min_cnt;
		tree[i].sec_min=min(tree[lch].sec_min,tree[rch].minn);
	}
	else if(tree[lch].minn==tree[rch].minn)
	{
		tree[i].min_cnt=tree[lch].min_cnt+tree[rch].min_cnt;
		tree[i].sec_min=min(tree[lch].sec_min,tree[rch].sec_min);
	}
	else
	{
		tree[i].min_cnt=tree[rch].min_cnt;
		tree[i].sec_min=min(tree[lch].minn,tree[rch].sec_min);
	}
}
inline void change_all(int i,ll k)
{
	if(k==0) return ;
	tree[i].maxx+=k;
	tree[i].minn+=k;
	if(tree[i].sec_min!=INF) tree[i].sec_min+=k;
	if(tree[i].sec_max!=-INF) tree[i].sec_max+=k;
	if(tree[i].add1!=-INF) tree[i].add1+=k;
	if(tree[i].add3!=INF) tree[i].add3+=k;
	tree[i].add2+=k;
}
inline void change_max(int i,ll k)
{
	if(tree[i].minn>=k) return ;
	if(tree[i].sec_max==tree[i].minn) tree[i].sec_max=k;
	if(tree[i].maxx==tree[i].minn) tree[i].maxx=k;
	tree[i].minn=k;
	tree[i].add3=max(tree[i].add3,k);
	tree[i].add1=max(tree[i].add1,k);
}
inline void change_min(int i,ll k)
{
	if(tree[i].maxx<=k) return ;
	if(tree[i].sec_min==tree[i].maxx) tree[i].sec_min=k;
	if(tree[i].minn==tree[i].maxx) tree[i].minn=k;
	tree[i].maxx=k;
	tree[i].add1=min(tree[i].add1,k);
	tree[i].add3=min(tree[i].add3,k);
}
inline void push_down(int i)
{
	change_all(lch,tree[i].add2);
	change_all(rch,tree[i].add2);
	tree[i].add2=0;
	
	change_min(lch,tree[i].add3);
	change_min(rch,tree[i].add3);
	tree[i].add3=INF;
	
	change_max(lch,tree[i].add1);
	change_max(rch,tree[i].add1);
	tree[i].add1=-INF;
}
inline void build(int i,int l,int r)
{
	tree[i].l=l,tree[i].r=r;
	tree[i].add2=0;
	tree[i].add1=-INF;
	tree[i].add3=INF;
	if(l==r)
	{
		tree[i].maxx=tree[i].minn=a[l];
		tree[i].max_cnt=tree[i].min_cnt=1;
		tree[i].sec_max=-INF;
		tree[i].sec_min=INF;
		return ;
	}
	int mid=(tree[i].l+tree[i].r)/2;
	build(lch,l,mid);
	build(rch,mid+1,r);
	push_up(i);
}
inline void update_add(int i,int l,int r,ll k)
{
	if(l<=tree[i].l&&tree[i].r<=r)
	{
		change_all(i,k);
		return ;
	}
	push_down(i);
	int mid=(tree[i].l+tree[i].r)/2;
	if(l<=mid) update_add(lch,l,r,k);
	if(r>mid) update_add(rch,l,r,k);
	push_up(i);
}
inline void update_min(int i,int l,int r,ll k)
{
	if(tree[i].maxx<=k) return ;
	if(l<=tree[i].l&&tree[i].r<=r&&tree[i].sec_max<k)
	{
		change_min(i,k);
		return ;
	}
	push_down(i);
	int mid=(tree[i].l+tree[i].r)/2;
	if(l<=mid) update_min(lch,l,r,k);
	if(r>mid) update_min(rch,l,r,k);
	push_up(i);
}
inline void update_max(int i,int l,int r,ll k)
{
	if(tree[i].minn>=k) return ;
	if(l<=tree[i].l&&tree[i].r<=r&&tree[i].sec_min>k)
	{
		change_max(i,k);
		return ;
	}
	push_down(i);
	int mid=(tree[i].l+tree[i].r)/2;
	if(l<=mid) update_max(lch,l,r,k);
	if(r>mid) update_max(rch,l,r,k);
	push_up(i);
}
//奇奇怪怪的查询
inline ll ask(int i,int l,int r)
{
	if(l<=tree[i].l&&tree[i].r<=r)//在区间内
	{
		if(tree[i].minn==0) return tree[i].min_cnt;//如果最小值是 0，返回最小值个数
		return 0;//否则返回 0
	}
	int mid=(tree[i].l+tree[i].r)/2;
	push_down(i);
	ll res=0;
	if(l<=mid) res+=ask(lch,l,r);
	if(r>mid) res+=ask(rch,l,r);
	return res;
}
int main()
{
	n=read(),m=read();
	F(int i=1;i<=n;i++) a[i]=read();
	build(1,1,n);
	int op,l,r;
	ll k;
	W(m--)
	{
		op=read();
		if(op==1)
		{
			l=read(),r=read(),k=read();
			//区间取 max 和 min
			update_max(1,l,r,k);
			update_min(1,l,r,k);
		}
		else if(op==2)
		{
			l=read(),r=read(),k=read();
			//先区间加再区间取 max
			update_add(1,l,r,k);
			update_max(1,l,r,0);
		}
		else
		{
			l=read(),r=read();
			write(ask(1,l,r));
			putchar('\n');
		}
	}
	return 0;//完结撒花！！！
}
```
