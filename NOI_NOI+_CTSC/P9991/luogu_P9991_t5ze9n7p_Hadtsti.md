### 题意简述

给定长为 $n$ 的序列 $a_i$，$q$ 次询问区间 $[l,r]$ 的一个最长的子区间 $[l',r']$，满足 $a_{l'},a_{l'+1},\cdots,a_{r'-1},a_{r'}$ 中出现的数个数比  $a_{l},a_{l+1},\cdots,a_{r-1},a_{r}$ 少。

### 题目分析

~~记得是某场 NOIP 模拟赛的 T4，当时我扫描线都不会，写了个 20pts 暴力还挂了……~~

考虑满足条件的子区间具有怎样的性质。设一个在 $a_{l}\sim a_{r}$ 中出现的数 $x$ 如果没在 $a_{l'}\sim a_{r'}$ 中出现，则每一个**极长**的 $[l',r']$ 一定是以下三种情况之一：

- $[l',r']=[l,i]$，且满足 $a_{i+1}=x$ 和 $\forall j\in[l,i],a_j\ne x$。

- $[l',r']=[i,r]$，且满足 $a_{i-1}=x$ 和 $\forall j\in[i,r],a_j\ne x$。

- $l'>l,r'<r$，且满足 $a_{l'-1}=a_{r'+1}=x$ 和 $\forall j\in[l',r'],a_j\ne x$。

考虑分开计算三种情况。我们设 $pre_i$ 为满足 $j<i$ 且 $a_i=a_j$ 最大的 $j$（当没有合法的 $j$ 时不妨设 $pre_i=0$）。则对第一种情况，当且仅当一个 $i\in[l,r]$ 且有 $pre_i<l$ 时 $[l,i-1]$ 满足条件。对 $r$ 维扫描线，用线段树维护，每次将 $pre_r$ 对应的值改为 $r$，对每个询问查询 $[0,l-1]$ 对应值的最大值再减去 $l$ 即可。第二种情况同理，把第一种情况反过来就好了。

对于第三种情况，当且仅当一个 $i\in[l+1,r-1]$ 且有 $pre_i\ge l$ 时 $[pre_i+1,i-1]$ 满足条件。同样使用扫描线和线段树维护即可。细节见代码。

总时间复杂度 $O(n\log n+q\log q+q\log n)$（使用 vector 代替询问排序可以消掉 $\log q$，但一般似乎更慢），空间 $O(n+q)$。不需要卡常的良心题。

### 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q,a[2000010],pre[2000010],ls[2000010],posQ,ans[2000010];
struct que
{
	int l,r,id;
	friend bool operator <(const que &a,const que &b)
	{
		return a.r<b.r;
	}
}Q[2000010];
template<typename T>void rd(T &x)
{
	x=0;
	char c=getchar();
	for(;c>'9'||c<'0';c=getchar());
	for(;c<='9'&&c>='0';c=getchar())
		x=(x<<3)+(x<<1)+c-'0';
}
template<typename T>void wt(T x)
{
	if(x>=10)
		wt(x/10);
	putchar(x%10+'0');
}
int mx[8000010];
void change(int p,int x,int v,int l=0,int r=n)
{
	if(l==r)
	{
		mx[p]=max(mx[p],v);
		return;
	}
	int mid=l+r>>1;
	if(mid>=x)
		change(p<<1,x,v,l,mid);
	else
		change(p<<1|1,x,v,mid+1,r);
	mx[p]=max(mx[p<<1],mx[p<<1|1]);
}
int query(int p,int L,int R,int l=0,int r=n)
{
	if(l>=L&&r<=R)
		return mx[p];
	int mid=l+r>>1,res=0;
	if(mid>=L)
		res=query(p<<1,L,R,l,mid);
	if(mid<R)
		res=max(res,query(p<<1|1,L,R,mid+1,r));
	return res;
}
int main()
{
	rd(n),rd(q);
	for(int i=1;i<=n;i++)
		rd(a[i]),pre[i]=ls[a[i]],ls[a[i]]=i;
	for(int i=1;i<=q;i++)
		rd(Q[i].l),rd(Q[i].r),Q[i].id=i;
	sort(Q+1,Q+q+1);
	for(int i=1;i<=n;i++)//第三种情况 
	{
		change(1,pre[i],i-pre[i]-1);
		while(Q[posQ+1].r==i)
			posQ++,ans[Q[posQ].id]=max(ans[Q[posQ].id],query(1,Q[posQ].l,i));
	}
	memset(mx,0,sizeof mx);
	posQ=0;
	for(int i=1;i<=n;i++)//第一种情况 
	{
		change(1,pre[i],i);
		while(Q[posQ+1].r==i)
		{
			posQ++;
			ans[Q[posQ].id]=max(ans[Q[posQ].id],query(1,0,Q[posQ].l-1)-Q[posQ].l);
		}
	}
	memset(ls,0,sizeof ls);
	memset(mx,0,sizeof mx);
	posQ=0;
	reverse(a+1,a+n+1);
	for(int i=1;i<=n;i++)
		pre[i]=ls[a[i]],ls[a[i]]=i;
	for(int i=1;i<=q;i++)
		Q[i].l=n-Q[i].l+1,Q[i].r=n-Q[i].r+1,swap(Q[i].l,Q[i].r);
	sort(Q+1,Q+q+1);
	for(int i=1;i<=n;i++)//第一种情况反过来就是第二种情况 
	{
		change(1,pre[i],i);
		while(Q[posQ+1].r==i)
		{
			posQ++;
			ans[Q[posQ].id]=max(ans[Q[posQ].id],query(1,0,Q[posQ].l-1)-Q[posQ].l);
		}
	}
	for(int i=1;i<=q;i++)
		wt(ans[i]),putchar('\n');
	return 0;
}
```
