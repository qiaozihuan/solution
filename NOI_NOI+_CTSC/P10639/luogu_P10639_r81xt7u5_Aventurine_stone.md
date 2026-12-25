## 1. 题目分析
看到二操作和三操作，我们很容易想到用吉司机线段树来做这道题。~~本来想用第二分块的。~~  
如果不会吉司机线段树，请先完成线段树三。
## 2. 题目做法
有六个操作，这里只讲前三个操作，后三个操作都是普通线段树的基础操作，相信大家都会。  
操作一，区间加减修改。我们只需要维护一个标记 $tag$ 即可完成。  
[区间加减代码](https://www.luogu.com.cn/paste/8brazpoe)  
操作二，吉司机线段树的基础操作之一，我们要维护一个变化标记，和区间最小值还有区间次小值即可。  
[操作二代码](https://www.luogu.com.cn/paste/8a4757lu)  
操作三，我们要维护一个变化标记，和区间最大值还有区间次大值。  
[操作三代码](https://www.luogu.com.cn/paste/zgsv3hgt)  
接下来是本体的重点，且代码非常容易写错，我因为这个调了整整一天。  
首先是上传操作。我们要维护区间和，最大值，次大值，最小值，次小值。代码稍微有点长。  
[上传操作代码](https://www.luogu.com.cn/paste/6fzf9nq3)  
然后是下传操作。我们可以分成三部分来写，然后汇总在一起，这样不仅代码短，而且容易调试。  
三部分分别是维护的三个懒标记。  
[下传操作代码](https://www.luogu.com.cn/paste/w4zvg3ds)  
如此我们便可完成此题，最后放一下完整代码。
## 3. 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=500010;
inline int read()
{
	int x=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9')
		c=='-'?f=-1:1,c=getchar();
	while(c>='0'&&c<='9')
		x=(x<<1)+(x<<3)+c-'0',c=getchar();
	return x*f;
}
inline void write_int(int x)
{
	if(x<0)
		putchar('-'),x=-x;
	if(x>9)
		write_int(x/10);
	putchar(x%10+'0');
}
inline void write_ll(long long x)
{
	if(x<0)
		putchar('-'),x=-x;
	if(x>9)
		write_ll(x/10);
	putchar(x%10+'0');
}
struct tree{
	int l,r;
	int mx,cmx,mn,cmn;
	int mxcnt,mncnt;
	int tag,small,big;
	long long sum;
}t[N<<2];
int n,m;
int a[N];
inline void pushup(int idx)
{
	int l=idx*2,r=l+1;
	t[idx].sum=t[l].sum+t[r].sum;
	if(t[l].mx>t[r].mx)//最/次大 
	{
		t[idx].mx=t[l].mx;
		t[idx].mxcnt=t[l].mxcnt;
		t[idx].cmx=max(t[l].cmx,t[r].mx);
	}
	else if(t[l].mx==t[r].mx)
	{
		t[idx].mx=t[l].mx;
		t[idx].mxcnt=t[l].mxcnt+t[r].mxcnt;
		t[idx].cmx=max(t[l].cmx,t[r].cmx);
	}
	else
	{
		t[idx].mx=t[r].mx;
		t[idx].mxcnt=t[r].mxcnt;
		t[idx].cmx=max(t[l].mx,t[r].cmx);
	}
	if(t[l].mn<t[r].mn)//最/次小 
	{
		t[idx].mn=t[l].mn;
		t[idx].mncnt=t[l].mncnt;
		t[idx].cmn=min(t[l].cmn,t[r].mn);
	}
	else if(t[l].mn==t[r].mn)
	{
		t[idx].mn=t[l].mn;
		t[idx].mncnt=t[l].mncnt+t[r].mncnt;
		t[idx].cmn=min(t[l].cmn,t[r].cmn);
	}
	else
	{
		t[idx].mn=t[r].mn;
		t[idx].mncnt=t[r].mncnt;
		t[idx].cmn=min(t[l].mn,t[r].cmn);
	}
}
inline void pushadd(int u,int x)
{
	t[u].tag+=x;
	t[u].mx+=x,t[u].mn+=x;
	t[u].cmx!=-INT_MAX?t[u].cmx+=x:1;
	t[u].cmn!=INT_MAX?t[u].cmn+=x:1;
	t[u].small!=-INT_MAX?t[u].small+=x:1;
	t[u].big!=INT_MAX?t[u].big+=x:1;
	t[u].sum+=1ll*x*(t[u].r-t[u].l+1);
	if(t[u].l==t[u].r)
		t[u].tag=0;
}
inline void pushsmall(int u,int x)
{
	if(x>t[u].mn)
	{
		t[u].small=x;
		t[u].sum+=1ll*(x-t[u].mn)*t[u].mncnt;
		t[u].cmx==t[u].mn?t[u].cmx=x:1;
		t[u].mx==t[u].mn?t[u].mx=x:1;
		t[u].mn=x;
		t[u].big<x?t[u].big=x:1;
		if(t[u].l==t[u].r)
			t[u].small=-INT_MAX;
	}
}
inline void pushbig(int u,int x)
{
	if(x<t[u].mx)
	{
		t[u].big=x;
		t[u].sum-=1ll*(t[u].mx-x)*t[u].mxcnt;
		t[u].cmn==t[u].mx?t[u].cmn=x:1;
		t[u].mn==t[u].mx?t[u].mn=x:1;
		t[u].mx=x;
		t[u].small>x?t[u].small=x:1;
		if(t[u].l==t[u].r)
			t[u].big=INT_MAX;
	}
}
inline void pushdown(int idx)
{
	int l=idx*2,r=l+1;
	if(t[idx].tag)
	{
		pushadd(l,t[idx].tag);
		pushadd(r,t[idx].tag);
		t[idx].tag=0;
	}
	if(t[idx].big!=INT_MAX)
	{
		pushbig(l,t[idx].big);
		pushbig(r,t[idx].big);
		t[idx].big=INT_MAX;
	}
	if(t[idx].small!=-INT_MAX)
	{
		pushsmall(l,t[idx].small);
		pushsmall(r,t[idx].small);
		t[idx].small=-INT_MAX;
	}
}
inline void build(int idx,int l,int r)
{
	t[idx].l=l,t[idx].r=r;
	t[idx].small=-INT_MAX;
	t[idx].big=INT_MAX;
	if(l==r)
	{
		t[idx].sum=t[idx].mx=t[idx].mn=a[l];
		t[idx].cmx=-INT_MAX;
		t[idx].cmn=INT_MAX;
		t[idx].mxcnt=t[idx].mncnt=1;
		return ;
	}
	int mid=l+r>>1;
	build(idx*2,l,mid);
	build(idx*2+1,mid+1,r);
	pushup(idx);
}
inline long long sum(int idx,int l,int r)
{
	if(t[idx].r<l||t[idx].l>r)
		return 0;
	if(t[idx].l>=l&&t[idx].r<=r)
		return t[idx].sum;
	pushdown(idx);
	return sum(idx*2,l,r)+sum(idx*2+1,l,r);
}
inline int maxx(int idx,int l,int r)
{
	if(t[idx].r<l||t[idx].l>r)
		return -INT_MAX;
	if(t[idx].l>=l&&t[idx].r<=r)
		return t[idx].mx;
	pushdown(idx);
	return max(maxx(idx*2,l,r),maxx(idx*2+1,l,r));
}
inline int minn(int idx,int l,int r)
{
	if(t[idx].r<l||t[idx].l>r)
		return INT_MAX;
	if(t[idx].l>=l&&t[idx].r<=r)
		return t[idx].mn;
	pushdown(idx);
	return min(minn(idx*2,l,r),minn(idx*2+1,l,r));
}
inline void change1(int idx,int l,int r,int x)//加 
{
	if(t[idx].r<l||t[idx].l>r)
		return ;
	if(t[idx].l>=l&&t[idx].r<=r)
	{
		pushadd(idx,x);
		return ;
	}
	pushdown(idx);
	change1(idx*2,l,r,x);
	change1(idx*2+1,l,r,x);
	pushup(idx);
}
inline void change2(int idx,int l,int r,int x)//小 
{
	if(t[idx].r<l||t[idx].l>r||t[idx].mn>=x)
		return ;
	if(t[idx].l>=l&&t[idx].r<=r&&t[idx].cmn>x)
	{
		pushsmall(idx,x);
		return ;
	}
	pushdown(idx);
	change2(idx*2,l,r,x);
	change2(idx*2+1,l,r,x);
	pushup(idx);
}
inline void change3(int idx,int l,int r,int x)//大 
{
	if(t[idx].r<l||t[idx].l>r||t[idx].mx<=x)
		return ;
	if(t[idx].l>=l&&t[idx].r<=r&&t[idx].cmx<x)
	{
		pushbig(idx,x);
		return ;
	}
	pushdown(idx);
	change3(idx*2,l,r,x);
	change3(idx*2+1,l,r,x);
	pushup(idx);
}
int op,l,r,x;
int main()
{
	n=read();
	for(int i=1;i<=n;i++)
		a[i]=read();
	build(1,1,n);
	m=read();
	while(m--)
	{
		op=read(),l=read(),r=read();
		if(op==1)
		{
			x=read();
			change1(1,l,r,x);
		}
		else if(op==2)
		{
			x=read();
			change2(1,l,r,x);
		}
		else if(op==3)
		{
			x=read();
			change3(1,l,r,x);
		}
		else if(op==4)
			write_ll(sum(1,l,r)),putchar(10);
		else if(op==5)
			write_int(maxx(1,l,r)),putchar(10);
		else
			write_int(minn(1,l,r)),putchar(10);
	}
	return 0;
}
```
