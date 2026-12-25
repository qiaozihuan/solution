upd：2025-02-28 添加了分析复杂度时遗漏的算法

[传送门](https://www.luogu.com.cn/problem/P11261)

首先，膜拜其他几位大佬提供的线性与单 $\log$ 做法，我在这里提供一个双 $\log$ 做法。

### 题意

在一个宽度为 $n$（共 $n$ 列）的二维平面上，每一列有 $h$ 个相连的格子，高度为 $h$（$x$ 轴高度为 $0$），问你在这个二维平面中有多少个面积大于 $p$ 且底边为 $x$ 轴的矩形。

### 思路

先按 $h$ 从大到小排序，依次加入列。可以发现每到一个高度，比这个高度的值低的高度可以任选（在目前加入的列中）。

考虑用 set 维护每一段连接的列，共以下几种情况：

* 如果新加入的列的相邻列都没有加过，则新增一个段。

* 如果新加入的列的相邻列的其中一个被加过，则将新增的列与它所在的段连接（即长度加一）。

* 如果新加入的列的相邻列都被加过，则将两个列所在的段合并，且长度再加一。

这样，我们就能快速的了解处于当前高度时可用列相连形成的段的情况。

接下来考虑段长确定时取某个长度的方案数，设某一段段长为 $5$，则：



|选择的段长|方案数|
|:-:|:-:|
|1|5|
|2|4|
|3|3|
|4|2|
|5|1|

不难发现方案数是一个等差数列，合并时又分为以下情况：

* 如果新加入的列的相邻列都没有加过，则长度为 $1$ 的方案数加一。

* 如果新加入的列的相邻列的其中一个被加过，设其段长为 $k$，则 $1 \sim k$ 的方案数全部加一。

* 如果新加入的列的相邻列都被加过，设其段长分别为 $k1,k2$，则将 $l \sim r$ 的方案数全都加一，满足 $1 \le l \le \min(k1,k2),r=l+\max(k1,k2)$，并将 $k1+k2+1$ 的方案数加一。

可以发现第三种情况每次只需枚举 $1 \sim \min(k1,k2)$，使用线段树区间加与区间求和，再根据启发式合并的复杂度，总复杂度为 $O(n\log^2n)$。

统计答案细节有点多，代码比较构式，见谅。

### Code

```cpp
#include<bits/stdc++.h>
#define int __int128
using namespace std;
int n,p,h[200005],ans=0;
set<pair<int,int> > st;
struct node
{
	int sum,wz;
}s[200005];
struct sgt
{
	int l,r,sum,tag;
}t[1600005];
bool cmp(node x,node y)
{
	return x.sum>y.sum;
}
void push_up(int x)
{
	t[x].sum=t[x*2].sum+t[x*2+1].sum;
	return;
}
void push_down(int x)
{
	t[x*2].sum+=t[x].tag*(t[x*2].r-t[x*2].l+1);
	t[x*2].tag+=t[x].tag;
	t[x*2+1].sum+=t[x].tag*(t[x*2+1].r-t[x*2+1].l+1);
	t[x*2+1].tag+=t[x].tag;
	t[x].tag=0;
	return;
}
void build(int x,int l,int r)
{
	t[x].l=l;
	t[x].r=r;
	if(l==r)
	{
		t[x].sum=0;
		t[x].tag=0;
		return;
	}
	int mid=(l+r)/2;
	build(x*2,l,mid);
	build(x*2+1,mid+1,r);
	push_up(x);
	return;
}
void become(int x,int l,int r,int nl,int nr,int k)
{
	push_down(x);
	if(nl<=l&&r<=nr)
	{
		t[x].sum+=k*(r-l+1);
		t[x].tag+=k;
		return;
	}
	if(l>nr||r<nl)
	{
		return;
	}
	int mid=(l+r)/2;
	become(x*2,l,mid,nl,nr,k);
	become(x*2+1,mid+1,r,nl,nr,k);
	push_up(x);
	return;
}
int ask(int x,int l,int r,int nl,int nr)
{
	push_down(x);
	if(nl<=l&&r<=nr)
	{
		return t[x].sum;
	}
	if(l>nr||r<nl)
	{
		return 0;
	}
	int mid=(l+r)/2;
	return ask(x*2,l,mid,nl,nr)+ask(x*2+1,mid+1,r,nl,nr);
}
int read()
{
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-')
		{
			f=-1;
		}
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')
	{
		x=x*10+ch-'0';
		ch=getchar();
	}
	return x*f;
}
void write(int x)
{
	if(x<0)
	{
		putchar('-');
		x=-x;
	}
	if(x>9)
	{
		write(x/10);
	}
	putchar(x%10+'0');
    return;
}
signed main()
{
	n=read();
	p=read();
	for(int i=1;i<=n;i++)
	{
		h[i]=read();
		s[i].sum=h[i];
		s[i].wz=i;
	}
	sort(s+1,s+n+1,cmp);
	int d=0,last=s[1].sum;
	build(1,1,n);
	st.insert({-1,-1});
	st.insert({n+2,n+2});
	for(int now=1;now<=n;now++)
	{
		if(now*s[d+1].sum>=p)
		{
			ans+=(last-s[d+1].sum)*ask(1,1,n,now,n);
			last=s[d+1].sum;
		}
		while(d<n&&now*s[d+1].sum>=p)
		{
			d++;
			auto o1=st.upper_bound({s[d].wz,0}),o2=st.upper_bound({s[d].wz,0});
			o2--;
			pair<int,int> now1=*o1,now2=*o2;
			if(s[d].wz==now1.first-1&&s[d].wz==now2.second+1)
			{
				st.erase(o1);
				st.erase(o2);
				st.insert({now2.first,now1.second});
				int l1=now1.second-now1.first+1,l2=now2.second-now2.first+1;
				if(l1>l2)
				{
					swap(l1,l2);
				}
				for(int i=1;i<=l1;i++)
				{
					become(1,1,n,i+1,i+l2,1);
				}
				become(1,1,n,1,l1+l2+1,1);
			}
			else if(s[d].wz==now1.first-1)
			{
				st.erase(o1);
				st.insert({s[d].wz,now1.second});
				become(1,1,n,1,now1.second-s[d].wz+1,1);
			}
			else if(s[d].wz==now2.second+1)
			{
				st.erase(o2);
				st.insert({now2.first,s[d].wz});
				become(1,1,n,1,s[d].wz-now2.first+1,1);
			}
			else
			{
				st.insert({s[d].wz,s[d].wz});
				become(1,1,n,1,1,1);
			}
			if(s[d+1].sum*now>=p)
			{
				ans+=(s[d].sum-s[d+1].sum)*ask(1,1,n,now,n);
				last=s[d+1].sum;
			}
		}
		ans+=(last-(p+now-1)/now+1)*ask(1,1,n,now,n);
		last=(p+now-1)/now-1;
	}
	write(ans);
	return 0;
}
```
