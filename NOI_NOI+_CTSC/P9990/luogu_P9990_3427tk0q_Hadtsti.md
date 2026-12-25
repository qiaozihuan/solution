### 题意简述

给定一个长度 $n(1\le n\le 10^6)$ 的序列 $a_1,\cdots,a_n$。再给出 $q(1\le q\le 10^6)$ 次询问，每次询问求区间 $[l,r]$ 中有多少子区间出现数个数为奇数。

### 题目分析

线段树历史版本和的板子……

将询问离线下来，对 $r$ 维扫描线。考虑使用线段树中 $i$ 位置的值维护 $[i,r]$ 出现数个数的奇偶性（奇为 $1$，偶为 $0$），则 $[l,r]$ 值之和就是 $[l,r],[l+1,r],\cdots,[r,r]$ 中出现数个数为奇数的区间数量。若设 $a_r$ 上一次出现的位置为 $pre_r$，则每次 $r\leftarrow r+1$ 时实际上只需要将线段树中 $pre_{r+1}+1\sim r+1$ 的出现数个数奇偶性改变即可，可以通过打 $tag$ 的方式简单实现。

现在我们的问题就是求出线段树上 $i$ 位置历史上所有版本值之和（这样就等价于求出左端点为 $i$，右端点分别为 $i,i+1,\cdots,r$ 时出现数个数为奇数的区间个数，因此 $i,i+1,\cdots,r$ 上所有历史版本和之和就是原询问答案）。考虑再多打两个 $tag$：$tag0$ 和 $tag1$。它们分别代表当前线段树节点区间里答案为 $0$ 的区间数量被统计的次数和答案为 $1$ 的区间数量被统计的次数，更新时将两个 $tag$ 分别乘上对应区间个数统计到答案里即可。需要注意的是统计历史和的 $tag$ 一定要在维护奇偶性的 $tag$ 之后下传，否则会得到错误答案。详细细节见代码。

代码写起来比较顺畅，少有地一遍过了。总时间复杂度 $O(q\log q+q\log n+n\log n)$（仍然可以使用 vector 代替排序消掉 $\log q$），空间 $O(n+q)$。

### 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q,a[1000010],ls[1000010],pre[1000010],x,y,posQ;
long long ans[1000010];
struct que
{
	int l,r,id;
	friend bool operator <(const que &a,const que &b)
	{
		return a.r^b.r?a.r<b.r:a.l<b.l;
	}
}Q[1000010];
struct node
{
	int len,cnt,tag0,tag1;
	long long sum;
	bool tag;
}tr[4000010];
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
inline void pushup(int p)
{
	tr[p].cnt=tr[p<<1].cnt+tr[p<<1|1].cnt;
	tr[p].sum=tr[p<<1].sum+tr[p<<1|1].sum;
}
inline void addtag(int p)
{
	tr[p].tag^=1;
	swap(tr[p].tag0,tr[p].tag1);
	tr[p].cnt=tr[p].len-tr[p].cnt;
}
inline void addtag2(int p,int tag0,int tag1)
{
	tr[p].sum+=1ll*tr[p].cnt*tag1+1ll*(tr[p].len-tr[p].cnt)*tag0;
	tr[p].tag0+=tag0;
	tr[p].tag1+=tag1;
}
void pushdown(int p)
{
	if(tr[p].tag)
	{
		addtag(p<<1);
		addtag(p<<1|1);
		tr[p].tag=0;
	}
	if(tr[p].tag0||tr[p].tag1)
	{
		addtag2(p<<1,tr[p].tag0,tr[p].tag1);
		addtag2(p<<1|1,tr[p].tag0,tr[p].tag1);
		tr[p].tag0=tr[p].tag1=0;
	}
}
void build(int p,int l,int r)
{
	tr[p].len=r-l+1;
	if(l==r)
		return;
	int mid=l+r>>1;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
}
void change(int p,int L,int R,int l=1,int r=n)
{
	if(l>=L&&r<=R)
		return addtag(p);
	pushdown(p);
	int mid=l+r>>1;
	if(mid>=L)
	    change(p<<1,L,R,l,mid);
	if(mid<R)
		change(p<<1|1,L,R,mid+1,r);
	pushup(p);
}
long long query(int p,int L,int R,int l=1,int r=n)
{
	if(l>=L&&r<=R)
		return tr[p].sum;
	pushdown(p);
	int mid=l+r>>1;
	long long res=0;
	if(mid>=L)
		res=query(p<<1,L,R,l,mid);
	if(mid<R)
		res+=query(p<<1|1,L,R,mid+1,r);
	return res;
}
int main()
{
	rd(n);
	for(int i=1;i<=n;i++)
		rd(a[i]);
	for(int i=1;i<=n;i++)
		pre[i]=ls[a[i]],ls[a[i]]=i;
	rd(q);
	for(int i=1;i<=q;i++)
		rd(Q[i].l),rd(Q[i].r),Q[i].id=i;
	sort(Q+1,Q+q+1);
	build(1,1,n);
	for(int i=1;i<=n;i++)
	{
		change(1,pre[i]+1,i);
		addtag2(1,0,1);
		while(Q[posQ+1].r==i)
			posQ++,ans[Q[posQ].id]=query(1,Q[posQ].l,i);
	} 
	for(int i=1;i<=q;i++)
		wt(ans[i]),putchar('\n');
	return 0;
}
```
