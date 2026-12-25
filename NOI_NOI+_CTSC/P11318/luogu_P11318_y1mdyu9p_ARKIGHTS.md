## 前置知识

[吉司机线段树](https://www.luogu.com.cn/problem/P10639)。

## 题目大意

写一个数据结构，支持单点修改，区间求和，执行 $k$ 次将区间内最左边的最大值减一。

## 思路

我们考虑线段树。

操作 $2,3$ 就是线段树的普通操作，关键在于操作 $1$。

我们可以想到一个简单的暴力，就是每次查询区间的最大值，如果 $k$ 还够，那么就将所有最大值减一，否则将左边 $k$ 个最大值减一。

由于 $k$ 最大为 $10^9$，所以这个做法显然会超时。

我们考虑优化。可以想到，这个暴力的时间大主要是因为会执行很多次将最大值减一的操作，那么我们可以直接批量处理，一次给最大值减到可以减到的最小值。

可以减到的最小值实际上就是尽可能的多减，但要注意，一次操作最多可以将所有最大值减到次大值的大小，如果再减，次大值就会变成最大值，操作就错了，那么我们外层就要再多一个循环，用于查看是否还要再次操作。

上面讨论的情况是 $k$ 的大小还足以让整个区间至少减一次的情况，但如果 $k$ 已经不足以让整个区间减一次了，我们就要使用上面的暴力，直接将最左边的 $k$ 个最大值减一。

那么，我们现在的问题就是算出可以减到的最小值。实际上，我们这个优化的操作就是执行了多次将区间最大值减一，那么我们最多可以减的次数就是现在还剩的 $k$ 除上这个区间最大值的个数。我们用区间最大值减去这个算出来的数就是减到的最小值了。

吗？不要忘了，我们的最大值最小可以减到次大值的大小，所以我们要把这个值和次大值取 $\max$，这才是现在可以减到的最小值。

将最大值减到可以减到的最小值的操作我们可以想到用吉司机线段树维护，先算出可以减到的最小值，再把区间和这个值取 $\min$。

如果还有不懂可以看代码。

## 毒点

算出可以减到的最小值后，我们需要把它和 $0$ 取 $\max$，因为当区间只有一个元素时，区间次大值是负无穷，当 $k$ 足以把最大值减到小于 $0$ 时，区间就会有负数，不符合题目要求的“若区间 $[l,r]$ 的最大值为 $0$，无事发生”。（在此膜拜 [xuan_never](https://www.luogu.com.cn/user/1017253) 大佬）

**十年 OI 一场空，不开 long long 见祖宗！！！**

## 复杂度分析

这个代码的复杂度是 $O((n + q) \log n)$，但由于我不会势能分析，所以我不会证。

## 代码

```cpp
#include<bits/stdc++.h>
#define ll long long
#define F for
#define W while
#define lch (i*2)
#define rch (i*2+1)
using namespace std;
const ll MAXN=3e5+5,INF=0x3f3f3f3f3f3f3f3f;
struct Tree
{
	ll l,r;
	ll sum;//区间和
	ll maxx;//区间最大值
	ll max_cnt;//区间最大值个数
	ll sec_max;//区间次大值
	ll add1;//最大值的懒标记
}tree[4*MAXN];
struct klein
{
	ll maxx,max_cnt,sec_max;//同上
};
//下面是吉司机板子
inline void push_up(ll i)
{
	tree[i].maxx=max(tree[lch].maxx,tree[rch].maxx);
	tree[i].sum=tree[lch].sum+tree[rch].sum;
	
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
}
inline void change_min(ll i,ll k)
{
	if(tree[i].maxx<=k) return ;
	tree[i].sum+=1ll*(k-tree[i].maxx)*tree[i].max_cnt;
	tree[i].maxx=k;
	tree[i].add1=min(tree[i].add1,k);
}
inline void push_down(ll i)
{
	change_min(lch,tree[i].add1);
	change_min(rch,tree[i].add1);
	tree[i].add1=INF;
}
inline void build(ll i,ll l,ll r,int a[])
{
	tree[i].l=l,tree[i].r=r;
	tree[i].add1=INF;
	if(l==r)
	{
		tree[i].sum=tree[i].maxx=a[l];
		tree[i].max_cnt=1;
		tree[i].sec_max=-INF;
		return ;
	}
	ll mid=(tree[i].l+tree[i].r)/2;
	build(lch,l,mid,a);
	build(rch,mid+1,r,a);
	push_up(i);
}
inline void update_min(ll i,ll l,ll r,ll k)
{
	if(tree[i].maxx<=k) return ;
	if(l<=tree[i].l&&tree[i].r<=r&&tree[i].sec_max<k)
	{
		change_min(i,k);
		return ;
	}
	push_down(i);
	ll mid=(tree[i].l+tree[i].r)/2;
	if(l<=mid) update_min(lch,l,r,k);
	if(r>mid) update_min(rch,l,r,k);
	push_up(i);
}
inline ll ask_sum(ll i,ll l,ll r)
{
	if(l<=tree[i].l&&tree[i].r<=r)
	{
		return tree[i].sum;
	}
	ll mid=(tree[i].l+tree[i].r)/2;
	push_down(i);
	ll res=0;
	if(l<=mid) res+=ask_sum(lch,l,r);
	if(r>mid) res+=ask_sum(rch,l,r);
	return res;
}
inline klein ask(ll i,ll l,ll r)//用于求区间最大值，最大值个数，次大值
{
	if(l<=tree[i].l&&tree[i].r<=r)
	{
		return {tree[i].maxx,tree[i].max_cnt,tree[i].sec_max};
	}
	push_down(i);
	ll mid=(tree[i].l+tree[i].r)/2;
	if(r<=mid) return ask(lch,l,r);
	if(l>mid) return ask(rch,l,r);
	klein L=ask(lch,l,r);
	klein R=ask(rch,l,r);
	klein res;
	//下面的合并逻辑和 push_up 一样
	res.maxx=max(L.maxx,R.maxx);
	if(L.maxx>R.maxx)
	{
		res.max_cnt=L.max_cnt;
		res.sec_max=max(L.sec_max,R.maxx);
	}
	else if(L.maxx==R.maxx)
	{
		res.max_cnt=L.max_cnt+R.max_cnt;
		res.sec_max=max(L.sec_max,R.sec_max);
	}
	else
	{
		res.max_cnt=R.max_cnt;
		res.sec_max=max(L.maxx,R.sec_max);
	}
	return res;
}
inline void update_point(ll i,ll goal,ll k)//单点修改
{
	if(tree[i].l==tree[i].r)
	{
		tree[i].sum=tree[i].maxx=k;
		tree[i].max_cnt=1;
		tree[i].sec_max=-INF;
		tree[i].add1=INF;
		return ;
	}
	push_down(i);
	ll mid=(tree[i].l+tree[i].r)/2;
	if(goal<=mid) update_point(lch,goal,k);
	else update_point(rch,goal,k);
	push_up(i);
}
inline void update(ll i,ll l,ll r,ll v,int &k)//将区间最左边的 k 个最大值减一
{
	if(tree[i].maxx<v||k==0) return ;//当当前区间最大值比整个区间最大值小时或 k 已经被剪完了是，直接返回
	if(l<=tree[i].l&&tree[i].r<=r)//当当前区间被包含再整个区间中时
	{
		if(tree[i].l==tree[i].r)//如果只有单点，暴力修改
		{
			tree[i].sum--;
			tree[i].maxx--;
			k--;
			return ;
		}
		if(tree[i].sec_max<v-1&&k>=tree[i].max_cnt)//如果满足区间批量修改的条件，直接批量修改
		{
			k-=tree[i].max_cnt;
			change_min(i,v-1);
			return ;
		}
		//否则只能继续递归
	}
	push_down(i);
	ll mid=(tree[i].l+tree[i].r)/2;
	if(l<=mid) update(lch,l,r,v,k);//优先递归左子树
	if(r>mid) update(rch,l,r,v,k);
	push_up(i);
}
void initialise(int N, int Q, int h[])
{
	build(1,1,(ll)N,h);//建树
}
void cut(int l, int r, int k)
{
	W(k)//当还有 k
	{
		auto [maxx,max_cnt,sec_max]=ask(1,l,r);
		if(maxx==0) break;//区间全为 0，跳过
		if(k<max_cnt) update(1,l,r,maxx,k);//当前的值不足以覆盖全区间，将区间最左边的 k 个最大值减一
		else
		{
			ll val=max(sec_max,maxx-(k/max_cnt));//可以减到的最小值
			val=max(0ll,val);//和 0 取max
			k-=(maxx-val)*max_cnt;
			update_min(1,l,r,val);
		}
	}
}
void magic(int i, int x)
{
	update_point(1,i,x);//单点修改
}
long long int inspect(int l, int r)
{
	return ask_sum(1,l,r);//区间求和
}
//完结撒花！
```
