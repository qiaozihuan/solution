# 题目大意
给你多组向量，每组中选一个向量，使得所有选出的向量之和离原点的欧几里得距离的平方最大。
# 思路
我们发现暴力会超时，所以只考虑保留对我们更新答案有用的点，当我们将对我们有用的点画出来时，我们发现其实有用的点都在这几个点围成的凸包上，所以第一步，考虑将每组点的凸包求出来(这里使用 Graham 算法)。

然后我们将所有的凸包画出来之后，我们发现答案其实就在这几个凸包的闵可夫斯基和的凸包的边上，所以将所有凸包合并之后再把这个大凸包的边上的所有点遍历一遍即可(合并过程使用极角排序)。

时间复杂度 $O(n \log n)$。
# code
```cpp
#include<cstdio>
#include<cmath>
using namespace std;
long long n,cnt=0,cntt=0,t=0,h=0,ans=0;
struct node{
	long long x,y;
	double p;
}a[200005],s[200005],k[200005],first;
void read(long long &x)
{
	x=0;
	int w=1;
	char ch=0;
	while(ch<'0'||ch>'9')
	{
		if(ch=='-') w=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')
	{
		x=(x<<3)+(x<<1)+ch-48;
		ch=getchar();
	}
	x*=w;
}
void write(long long x)
{
	if(x<0) putchar('-'),x=-x;
	int sta[100];
	int top=0;
	do
	{
		sta[top++]=x%10,x/=10;
	}while(x);
	while(top) putchar(sta[--top]+48);
	putchar(' ');
}
long long max(long long a,long long b){return a>b?a:b;}
double dis(node a1,node b1){return sqrt((a1.x-b1.x)*(a1.x-b1.x)+(a1.y-b1.y)*(a1.y-b1.y));}
void swap(node &a,node &b)
{
	node p=a;
	a=b;b=p;
}
long long pd(node a1,node aa1,node b1,node bb1)
{
	return (aa1.x-a1.x)*(bb1.y-b1.y)-(bb1.x-b1.x)*(aa1.y-a1.y);
}
void qsort(long long l,long long r)
{
	double mid=a[l+r>>1].p;
	long long i=l,j=r;
	do
	{
		while(a[i].p>mid) i++;
		while(a[j].p<mid) j--;
		if(i<=j)
		{
			swap(a[i],a[j]);
			i++;j--;
		}
	}while(i<=j);
	if(i<r) qsort(i,r);
	if(l<j) qsort(l,j);
}
void qsort1(long long l,long long r)
{
	double mid=k[l+r>>1].p;
	long long i=l,j=r;
	do
	{
		while(k[i].p>mid) i++;
		while(k[j].p<mid) j--;
		if(i<=j)
		{
			swap(k[i],k[j]);
			i++;j--;
		}
	}while(i<=j);
	if(i<r) qsort1(i,r);
	if(l<j) qsort1(l,j);
}
void Graham(long long n)
{
	cnt=0;
	node minn;
	minn.x=minn.y=2147483647;
	for(int i=1;i<=n;i++)
	{
		read(a[i].x);read(a[i].y);
		if(i>1 and a[i].y<a[1].y)
		{
			swap(a[i],a[1]);
		}
		if(i>1 and a[i].y==a[1].y&&a[i].x<a[1].x)
		{
			swap(a[i],a[1]);
		}
	}
	for(int i=1;i<=n;i++)
	{
		a[i].p=atan2(a[i].x-a[1].x,a[i].y-a[1].y);
	}
	qsort(2,n);
	s[++cnt]=a[1];
	for(int i=2;i<=n;i++)
	{
		while(cnt>1 and pd(s[cnt-1],s[cnt],s[cnt],a[i])<=0) cnt--;
		s[++cnt]=a[i];
	}
	
	if(s[1].x==minn.x)
	{
		if(s[1].y>minn.y)
		{
			minn.x=s[1].x;
			minn.y=s[1].y;
		}
	}
	else if(s[1].x<minn.x)
	{
		minn.x=s[1].x;
		minn.y=s[1].y;
	}
	k[++cntt].x=s[1].x-s[cnt].x;
	k[cntt].y=s[1].y-s[cnt].y;
	k[cntt].p=atan2(k[cntt].x,k[cntt].y);
	for(int i=2;i<=cnt;i++)
	{
		k[++cntt].x=s[i].x-s[i-1].x;
		k[cntt].y=s[i].y-s[i-1].y;
		k[cntt].p=atan2(k[cntt].x,k[cntt].y);
		if(s[i].x==minn.x)
		{
			if(s[i].y>minn.y)
			{
				minn.x=s[i].x;
				minn.y=s[i].y;
			}
		}
		else if(s[i].x<minn.x)
		{
			minn.x=s[i].x;
			minn.y=s[i].y;
		}
	}
	first.x+=minn.x;
	first.y+=minn.y;
	return ;
}
int main()
{
	read(t);
	while(t--)
	{
		read(h);
		Graham(h);
	}
	qsort1(1,cntt);
	for(int i=1;i<=cntt;i++)
	{
		ans=max(ans,first.x*first.x+first.y*first.y);
		first.x+=k[i].x;
		first.y+=k[i].y;
	}
	write(ans);
	return 0;
}
```
