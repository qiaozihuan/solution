## 前言
楼下dalao实力强悍，蒟蒻不会写树状数组套线段树，就给广大群众贡献一篇CDQ分治。

[题目传送门 ](https://www.luogu.com.cn/problem/P3136)

## 思路分析

首先，我们分析产生合法交点的条件：我们把其中的水平线段当作插入，垂直线段当作查询。设水平线段是 $(x, yl, yr, T1)$ ，垂直线段是 $(y, xl, xr, T2)$ ，则有 $ xl \le x \le xr ,\  yl \le y \le yr,\ |T1-T2|\ge T $。

同时，该点不是任何线段的端点，所以存储时应 $(xl,xr)$ 转化为 $[xl+1,xr-1]$，$(yl,yr)$ 同理。

这就获得了三维偏序的条件，不过每个都不能直接做，要做转化。对于 $x,y$ 两维可以用容斥，用 $ans_r-ans_{l-1}$ 得到答案，重点看 $T$ 的转化。

把绝对值展开，得到 $T1+T \le T2 $ 或  $T2+T \le T1$，发现连排序都不好搞。其实际意义为用竖线去交横线、用横线去交竖线，那么可以分别来求。即对与每条线都建一对查询和插入，把插入的时间提前加 $T$，则可以排序，再分别指定用较晚的横线查询竖线，和指定用较晚的竖线查询横线，这两种情况不会重复。

时间复杂度 $O(n \log^2n)$。

## Code:
```cpp
#include <cstring>
#include <iostream>
#include <string>
#include <algorithm>
using namespace std;
typedef long long LL;
int read()
{
	int d=0,f=0;char ch=getchar();
	while (!isdigit(ch)) f|=(ch=='-'),ch=getchar();
	while (isdigit(ch)) d=d*10+ch-'0',ch=getchar();
	return f?-d:d;
}
const int N=100005;
struct Node
{
	int op,a,b,c,t;//op 1 插入/ 2 查询 
	LL res;
}q[N*4],p[N*4];
bool cmp1(Node x,Node y)//竖查横
{
	if (x.a!=y.a) return x.a<y.a;
	if (x.b!=y.b) return x.b>y.b;
	if (x.c!=y.c) x.c<y.c;
	return x.op==1;
}
bool cmp2(Node x,Node y)//横查竖
{
	if (x.a!=y.a) return x.a>y.a;
	if (x.b!=y.b) return x.b<y.b;
	if (x.c!=y.c) x.c<y.c;
	return x.op==1;
}
struct BIT
{
	LL c[N*2];
	int lowbit(int x) {return x&-x;}
	void add(int x,int v) 
	{
		for (int i=x;i<N*2;i+=lowbit(i)) c[i]+=v;
	}
	LL sum(int x)
	{
		LL res=0;
		for (int i=x;i;i-=lowbit(i)) res+=c[i];
		return res;
	}
}tr;//树状数组 
int n,x[N],y[N],cnt,T;
void mergesort(int l,int r,int op)
{
	if (l>=r) return ;
	int mid=l+r>>1;
	mergesort(l,mid,op);mergesort(mid+1,r,op);
	
	int i=l,j=mid+1,k=0;
	while (i<=mid&&j<=r)
	{
		if ((q[i].b>=q[j].b&&op==1)||(q[i].b<=q[j].b&&op==2)) //分两种情况 
		{
			if (q[i].op==1) tr.add(q[i].c,q[i].t);
			p[k++]=q[i++];
		}
		else 
		{
			if (q[j].op==2) q[j].res+=tr.sum(q[j].c);
			p[k++]=q[j++];
		}
	}//基操 
	while (i<=mid)
	{
		if (q[i].op==1) tr.add(q[i].c,q[i].t);
		p[k++]=q[i++];
	}
	while (j<=r)
	{
		if (q[j].op==2) q[j].res+=tr.sum(q[j].c);
		p[k++]=q[j++];		
	}
	for (int i=l;i<=mid;i++) if (q[i].op==1) tr.add(q[i].c,-q[i].t);
	for (int i=l,j=0;j<k;j++,i++) q[i]=p[j];
}
LL ans=0;
int main()
{
	n=read();T=read();
	for (int i=1;i<=n;i++)
	{
		x[i]=read(),y[i]=read();
		if (i==1) continue;
		if (x[i]==x[i-1])
		{
			int mx=max(y[i],y[i-1]),mn=min(y[i],y[i-1]);
			q[++cnt]={1,x[i],mx-1,i+T,1,0};
			q[++cnt]={1,x[i],mn,i+T,-1,0};
		}
		else 
		{
			int mx=max(x[i],x[i-1]),mn=min(x[i],x[i-1]);
			q[++cnt]={2,mx-1,y[i],i,1,0};
			q[++cnt]={2,mn,y[i],i,-1,0};			
		}
	}
	sort(q+1,q+cnt+1,cmp1);
	mergesort(1,cnt,1);
	for (int i=1;i<=cnt;i++)
		if (q[i].op==2) ans+=q[i].res*q[i].t;
	//分别 CDQ 才可以不重不漏 
	cnt=0;
	for (int i=1;i<=n;i++)
	{
		if (i==1) continue;
		if (x[i]==x[i-1])
		{
			int mx=max(y[i],y[i-1]),mn=min(y[i],y[i-1]);
			q[++cnt]={2,x[i],mx-1,i,1,0};
			q[++cnt]={2,x[i],mn,i,-1,0};
		}
		else 
		{
			int mx=max(x[i],x[i-1]),mn=min(x[i],x[i-1]);
			q[++cnt]={1,mx-1,y[i],i+T,1,0};
			q[++cnt]={1,mn,y[i],i+T,-1,0};			
		}
	}
	sort(q+1,q+cnt+1,cmp2);
	mergesort(1,cnt,2);
	for (int i=1;i<=cnt;i++)
		if (q[i].op==2) ans+=q[i].res*q[i].t;
  //码量不大，复制前面

	printf("%lld",ans);
	return 0;
}
```
用时
1.21s/
内存
18.08MB。

无论是时间还是空间，都很优，最大的点就200ms，建议加强数据，可以扩到1e6。
