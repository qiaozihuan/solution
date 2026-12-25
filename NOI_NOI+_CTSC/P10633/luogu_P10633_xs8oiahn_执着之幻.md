## 题意：

在一个平面直角坐标系中给出一些操作：

1. 在平面直角坐标系中加入一个点；
2. 在加入的点中选出一个点，查询这个点与其他点的距离小于 $k$ 的点有多少个。


## 思路：

涉及算法：cdq 分治，计算几何。

首先这道题需要在平面直角坐标系中进行维护与查询点的个数，不难想到可以用 cdq 分治来做，且这道题也没有要求强制在线，可用这个算法来完成这道题目。

现在我们需要思考如何查询这个点与其他点的距离小于 $k$ 的点有多少个，这里需要用到曼哈顿距离与切比雪夫距离的相互转化，即把原来的坐标系旋转 $45$ 度，就可以把原来是斜的矩阵变成一个与坐标轴平行的矩阵，而这个转化只需把原来的点坐标 $(x,y)$，改成 $(x+y,x-y)$ 即可，然后求出这个矩阵中覆盖了多少个点即为答案。

注意事项：

1. 数组要开够；
2. 要把进行树状数组的那个关键字进行离散化，否则可能会出现负数，树状数组就炸了；
3. 可在 cdq 分治中用归并排序来优化时间复杂度；

时间复杂度：

不使用归并：$O(n\log^2n)$；

使用归并：$O(n\log n)$


## AC 代码：


```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,t,p,b[310000],tr[310000],d[310000],e[310000],g[310000],kk;
char ch[100];
struct ll
{
	int x,y,z,w,ans;
}a[310000],c[310000];
void add(int x,int y,int op)
{
	b[++p]=a[++t].x=x;
	a[t].y=y;
	a[t].z=t;
	a[t].w=op;
}
void add(int x,int k)
{
	while(x<=p)
	{
		tr[x]+=k;
		x+=x&(-x);
	}
}
int qy(int x)
{
	int s=0;
	while(x)
	{
		s+=tr[x];
		x-=x&(-x);
	}
	return s;
}
void cdq(int l,int r)//CDQ分治 
{
	if(l==r)return;
	int mid=(l+r)>>1;
	cdq(l,mid);
	cdq(mid+1,r);
	int i=l,j=mid+1,cnt=0,tt=0;
	for(;j<=r;j++)
	{
		while(i<=mid&&a[i].y<=a[j].y)
		{
			if(a[i].w==0)add(a[i].x,1),d[++cnt]=a[i].x;
			c[++tt]=a[i++];
		}
		if(a[j].w!=0)a[j].ans+=qy(a[j].x);
		c[++tt]=a[j];
	}
	for(int i=1;i<=cnt;i++)add(d[i],-1);
	while(i<=mid)c[++tt]=a[i++];
	tt=0;//这里采用了归并排序 
	for(int i=l;i<=r;i++)a[i]=c[++tt];
}
bool cmp(ll a,ll b)
{
	return a.z<b.z;
}
int main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	{
		scanf("%d",&e[i]);
		add(i-e[i],i+e[i],0);
	}
	int cnt=0;
	for(int i=1;i<=m;i++)
	{
		int x,y;
		scanf("%s",ch+1);
		scanf("%d%d",&x,&y);
		if(ch[1]=='Q')
		{
			add(x-e[x]+y,e[x]+x+y,1);
			g[++cnt]=t;
			add(x-e[x]-y-1,e[x]+x-y-1,1);
			add(x-e[x]+y,e[x]+x-y-1,-1);
			add(x-e[x]-y-1,e[x]+x+y,-1);
		}//容斥原理计算矩阵覆盖的点 
		else
		{
			e[x]=y;
			add(x-e[x],e[x]+x,0);
		}
	}
	sort(b+1,b+1+p);
	kk=unique(b+1,b+1+p)-b-1;
	for(int i=1;i<=t;i++)a[i].x=lower_bound(b+1,b+1+kk,a[i].x)-b;
	cdq(1,t);
	sort(a+1,a+1+t,cmp);//还原一开始的顺序，输出答案 
	for(int i=1;i<=cnt;i++)printf("%d\n",a[g[i]].ans+a[g[i]+1].ans-a[g[i]+2].ans-a[g[i]+3].ans);
	return 0;
}
```
