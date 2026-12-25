线段树可爱捏。

## 解题思路

考虑将黑白格子加权，然后将每一种状态用二进制表示。

尝试对状态进行分析，容易发现状态数只有 $2^{Rx+Ry-1}$ 个。

状态用二进制表示显然可以将每一次操作转化成进行一次异或操作。

图例：

![](https://cdn.luogu.com.cn/upload/image_hosting/h9u78p3d.png)

如图所示，使用按钮 $4$ 等价于将先前的状态异或 $18$。

考虑维护前缀的异或和，如此，一次询问等价于查询目标状态的二进制表示在前缀异或和数组中出现的次数。显然可以线段树维护。

这里维护的细节其实很多：

- 询问直接查询出现次数即可。

- 修改操作作用于前缀异或和等价于一次区间覆盖和一次区间异或。具体而言：

1. 简单分析会发现覆盖操作在奇数位和偶数位的值不同。如下：

$$a_i=
\begin{cases}
a_{l-1} &\ (l-i+1)\nmid 2 \\
a_{l-1} \text{\textasciicircum} c &\ (l-i+1)\mid 2
\end{cases}$$

即：当 $i$ 之前已经覆盖了偶数个相同数时 $a_i=a_{l-1}$，否则还要异或上覆盖的数。

2. 区间异或的操作具体而言就是 $a_{r,\cdots,n}$ 异或上修改前的 $a_{r}$，再异或修改后的 $a_{r}$。

## 代码

代码有注释。

**相当长**，请注意。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=1001000,MAXB=229,MAXP=19;
struct segtree
{
	int sum[MAXP],lazy1,lazy1a,lazy1b,lazy2,l,r,len;
};
//lazy1 是覆盖，lazy2 是区间异或。 
//lazy1a 和 lazy1b 的意思是：按照 abababab... 的顺序将 lazy1a(b) 放入区间。 
segtree a[MAXN*4+1];
int book[MAXB],rec[MAXP],work[MAXP],rx,ry,tmap[MAXB][MAXB],tag[MAXB],m,n,q,w[MAXP];
void pushup(int x)
{
	int i;
	for(i=1;i<=16;i++)
	{
		a[x].sum[i]=a[x*2].sum[i]+a[x*2+1].sum[i];
	}
	return;
}
void pushdown(int x)
{
	int i;
	if(a[x].lazy1!=0)
	{
		for(i=1;i<=16;i++)
		{
			a[x*2].sum[i]=a[x*2+1].sum[i]=0;
		}
		a[x*2].sum[book[a[x].lazy1a]]=(a[x*2].len+1)/2;
		a[x*2].sum[book[a[x].lazy1b]]=a[x*2].len/2;
		a[x*2].lazy1=1;
		a[x*2].lazy2=0;
		a[x*2].lazy1a=a[x].lazy1a;
		a[x*2].lazy1b=a[x].lazy1b;
		if(a[x*2].len%2==1)//如果左端点的长度为奇数，那么右端点的第一个数就是左端点的第二个数。 
		{
			swap(a[x].lazy1a,a[x].lazy1b);
		}
		a[x*2+1].sum[book[a[x].lazy1a]]=(a[x*2+1].len+1)/2;
		a[x*2+1].sum[book[a[x].lazy1b]]=a[x*2+1].len/2;
		a[x*2+1].lazy1=1;
		a[x*2+1].lazy2=0;
		a[x*2+1].lazy1a=a[x].lazy1a;
		a[x*2+1].lazy1b=a[x].lazy1b;
		a[x].lazy1=0;
	}
	if(a[x].lazy2!=0)
	{
		for(i=1;i<=16;i++)
		{
			w[i]=a[x*2].sum[book[rec[i]^a[x].lazy2]];
		}
		for(i=1;i<=16;i++)
		{
			a[x*2].sum[i]=w[i];
		}
		a[x*2].lazy2^=a[x].lazy2;
		for(i=1;i<=16;i++)
		{
			w[i]=a[x*2+1].sum[book[rec[i]^a[x].lazy2]];
		}
		for(i=1;i<=16;i++)
		{
			a[x*2+1].sum[i]=w[i];
		}
		a[x*2+1].lazy2^=a[x].lazy2;
		a[x].lazy2=0;
	}
	return;
}
void build(int x,int l,int r)
{
	a[x].l=l;
	a[x].r=r;
	a[x].len=r-l+1;
	if(l==r)
	{
		if(l%2==1)
		{
			a[x].sum[book[work[1]]]=1;
		}
		else
		{
			a[x].sum[book[0]]=1;
		}
		return;
	}
	int mid=(l+r)/2;
	build(x*2,l,mid);
	build(x*2+1,mid+1,r);
	pushup(x);
	return;
}
void inc1(int x,int l,int r,int ca,int cb)
{
	if(l>r)
	{
		return;
	}
	int i;
	if(a[x].l==l&&a[x].r==r)
	{
		for(i=1;i<=16;i++)
		{
			a[x].sum[i]=0;
		}
		a[x].sum[book[ca]]=(a[x].len+1)/2;
		a[x].sum[book[cb]]=a[x].len/2;
		a[x].lazy1=1;
		a[x].lazy2=0;
		a[x].lazy1a=ca;
		a[x].lazy1b=cb;
		return;
	}
	pushdown(x);
	int mid=(a[x].l+a[x].r)/2;
	if(l<=mid)
	{
		inc1(x*2,l,min(mid,r),ca,cb);
	}
	if(r>=mid+1)
	{
		if(l<=mid&&(a[x*2].r-l+1)%2==1)//如果左区间长度为奇数，那么右区间的第一个数就是左端点的第二个数。 
		{
			swap(ca,cb);
		}
		inc1(x*2+1,max(l,mid+1),r,ca,cb);
	}
	pushup(x);
	return;
}
void inc2(int x,int l,int r,int c)
{
	if(l>r)
	{
		return;
	}
	int i;
	if(a[x].l==l&&a[x].r==r)
	{
		for(i=1;i<=16;i++)
		{
			w[i]=a[x].sum[book[rec[i]^c]];
		}
		for(i=1;i<=16;i++)
		{
			a[x].sum[i]=w[i];
		}
		a[x].lazy2^=c;
		return;
	}
	pushdown(x);
	int mid=(a[x].l+a[x].r)/2;
	if(l<=mid)
	{
		inc2(x*2,l,min(mid,r),c);
	}
	if(r>=mid+1)
	{
		inc2(x*2+1,max(l,mid+1),r,c);
	}
	pushup(x);
	return;
}
int query1(int x,int p)
{
	if(p==0)
	{
		return 0;
	}
	int i;
	if(a[x].l==p&&a[x].r==p)
	{
		for(i=1;i<=16;i++)
		{
			if(a[x].sum[i]!=0)
			{
				return rec[i];
			}
		}
		return 0;
	}
	pushdown(x);
	int mid=(a[x].l+a[x].r)/2;
	if(p<=mid)
	{
		return query1(x*2,p);
	}
	if(p>=mid+1)
	{
		return query1(x*2+1,p);
	}
	return 0;
}
int query2(int x,int l,int r,int c)
{
	if(l>r)
	{
		return 0;
	}
	if(a[x].l==l&&a[x].r==r)
	{
		return a[x].sum[book[c]];
	}
	pushdown(x);
	int mid=(a[x].l+a[x].r)/2,ans=0;
	if(l<=mid)
	{
		ans+=query2(x*2,l,min(r,mid),c);
	}
	if(r>=mid+1)
	{
		ans+=query2(x*2+1,max(l,mid+1),r,c);
	}
	return ans;
}
void dfs(int x,int c)
{
	if(x>rx+ry)
	{
		if(tag[c]==0)
		{
			tag[c]=1;
			m++;
			book[c]=m;
			rec[m]=c;
		}
		return;
	}
	dfs(x+1,c);
	dfs(x+1,c^work[x]);
	return;
}
void init()
{
	int i,j,t=1;
	for(i=1;i<=rx;i++)
	{
		for(j=1;j<=ry;j++)
		{
			tmap[i][j]=t;
			t*=2;
		}
	}
	t=1;
	for(i=1;i<=rx;i++)
	{
		for(j=1;j<=ry;j++)
		{
			work[t]+=tmap[i][j];
		}
		t++;
	}
	for(j=1;j<=ry;j++)
	{
		for(i=1;i<=rx;i++)
		{
			work[t]+=tmap[i][j];
		}
		t++;
	}
	dfs(1,0);
	return;
}
int main()
{
//	freopen("P5232.in","r",stdin);
//	freopen("P5232.out","w",stdout);
	int i,j,T,t,t1,t2,t3,ta,tb,opt;
	scanf("%d%d",&rx,&ry);
	init();
	T=0;
	for(i=1;i<=rx;i++)
	{
		for(j=1;j<=ry;j++)
		{
			scanf("%d",&t);
			T+=t*tmap[i][j];
		}
	}
	scanf("%d%d",&n,&q);
	build(1,1,n);
	for(i=1;i<=q;i++)
	{
		scanf("%d%d%d",&opt,&ta,&tb);
		if(opt==0)
		{
			t1=query1(1,ta-1);
			t2=query1(1,ta);
			inc1(1,ta,ta,work[tb]^t1,t1);
			t3=query1(1,ta);
			inc2(1,ta+1,n,t2^t3);
		}
		else if(opt==1)
		{
			printf("%d\n",query2(1,ta,tb,T));
		}
		else
		{
			scanf("%d",&t);
			t1=query1(1,ta-1);
			t2=query1(1,tb);
			inc1(1,ta,tb,work[t]^t1,t1);
			t3=query1(1,tb);
			inc2(1,tb+1,n,t2^t3);
		}
	}
	return 0;
}
```
