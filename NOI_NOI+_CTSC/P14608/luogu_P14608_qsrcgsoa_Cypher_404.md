# 题解：P14608 [NWRRC 2025] Infection Investigation

神秘分治题。

## 题意
每次给定 $n,m$，和一个长度为 $n$ 的排列 $a$。

然后 $m$ 次询问，每次给出 $l,r$，你需要求出 $l\to r$ 的区间内最长上升子序列长度。设标准答案为 $x$，输出答案为 $y$，最大能接受的答案区间为：$\frac{\max(x,y)}{\min(x,y)}\le1.5$。

$n,q\le 2\times 10^5$。

## 思考
按照 jiangly 的话来说就是：“经典套路”。

考虑猫树分治，那么建出来就形如一颗线段树（当时不知道就按照 SGT 理解了）。

结论：一个询问区间会跨过至少一个分治中心。

如果不清楚，那么对着线段树的这一段代码看就好，分治中心也就是一个节点的 mid。
```c++
if(x<=mid&&y>mid)
{
	//do sth.
	return;
}
if(x<=mid)
{
	//do sth. 
}
else
{
	//do sth.
}
```

在过第一个分治中心时，直接分别计算左侧部分和右侧部分的最长上升子序列然后**取最大值** $\times 1.5$ 返回去就好。

至于为什么呢？

首先，还是设标准答案为 $x$，输出答案不乘系数 $1.5$ 为 $y$。

- $y$ 在最大时取到 $x$，那么乘上系数也就是 $\frac{1.5x}{x}=1.5$。
- $y$ 在最小时取到 $\lfloor\frac{x}{2}\rfloor$，乘上系数也就是 $\frac{x}{0.75x}\le 1.5$。

那么这个就是最终答案了。

但但但但但但但是，如果 $x$ 是 $2$，但刚好被分治中心分割成了两个 $1$，那就完蛋了。所以还要分别计算分治中心**左边的最小值**和分治中心**右边的最大值**。特判一下就好了。

另：要记得**分别**取两侧最长上升子序列**的最大值**而**不是以最后一个为结尾**的最长上升子序列的长度。

然后就可以搞定了。

时间复杂度 $O(n\log^2 n)$。

$O(n\log n)$ 分治。

$O(\log n)$ 树状数组。

## Code

你问我 $w_i$ 干啥用？

其实这道题还能加强成**加权**最长上升子序列。

```c++
#include<bits/stdc++.h>
using namespace std;
int T;
int n,m;
const int N=200020;
#define mid ((l+r)>>1)
long long pre[N][35],suf[N][35];
int minn[N][35],maxn[N][35];
int a[N];
long long w[N],t[N];
void clear()//多测不清空，__________
{
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<=34;j++)
		{
			pre[i][j]=suf[i][j]=0;
			minn[i][j]=1e9;
			maxn[i][j]=0;
		}
	}
}
int lowbit(int x)
{
	return x&(-x);
}
void add(int x,long long v)
{
	for(int i=x;i<=n;i+=lowbit(i))
	{
		t[i]=max(t[i],v);
	}
}
void cl(int x)
{
	for(int i=x;i<=n;i+=lowbit(i))
	{
		t[i]=0;
	}
}
long long query(int x)
{
	long long ans=0;
	for(int i=x;i>=1;i-=lowbit(i))
	{
		ans=max(ans,t[i]);
	}
	return ans;
}//使用树状数组维护 LIS
int del[N],cnt;
void build(int l,int r,int dep)
{
	for(int i=l;i<=r;i++)//分别求出从前往后的 LIS 长度的最大值
	{
		pre[i][dep]=query(a[i])+w[i];
		add(a[i],pre[i][dep]);
		del[++cnt]=a[i];
		if(i>l) pre[i][dep]=max(pre[i][dep],pre[i-1][dep]);//取总体 max
	}
	minn[r][dep]=a[r];
	for(int i=r-1;i>=l;i--)
	{
		minn[i][dep]=min(minn[i+1][dep],a[i]);
	}
	maxn[l][dep]=a[l];
	for(int i=l+1;i<=r;i++)
	{
		maxn[i][dep]=max(maxn[i-1][dep],a[i]);
	}
	while(cnt)
	{
		cl(del[cnt]);
		cnt--;
	}
	for(int i=r;i>=l;i--)
	{
		suf[i][dep]=query(n-a[i]+1)+w[i];
		add(n-a[i]+1,suf[i][dep]);
		del[++cnt]=n-a[i]+1;
		if(i<r) suf[i][dep]=max(suf[i][dep],suf[i+1][dep]);
	}
	while(cnt)
	{
		cl(del[cnt]);
		cnt--;
	}
	if(l==r)
	{
		return;
	}
	build(l,mid,dep+1);
	build(mid+1,r,dep+1);
}
int x,y;
long long Q(int l,int r,int dep)
{
	if(x<=mid&&y>mid)
	{
		if(max(suf[x][dep+1],pre[y][dep+1])==1&&maxn[y][dep+1]>minn[x][dep+1]) return 2;//特殊情况
		return (long long)((long double)1.5*max(suf[x][dep+1],pre[y][dep+1]));
	}
	if(x<=mid)
	{
		return Q(l,mid,dep+1);
	}
	else
	{
		return Q(mid+1,r,dep+1);
	}
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0); 
	cin>>T;
	while(T--)
	{
		cin>>n>>m;
		for(int i=1;i<=n;i++)
		{
			cin>>a[i];
		}
		for(int i=1;i<=n;i++)
		{
			w[i]=1;
		}
		clear();
		build(1,n,0);
		while(m--)
		{
			cin>>x>>y;
			if(x==y)//长度为 1 直接输出
			{
				cout<<w[x]<<'\n';
				continue;
			}
			cout<<Q(1,n,0)<<'\n';
		}
	}
    return 0;
}
```
感谢收看。
