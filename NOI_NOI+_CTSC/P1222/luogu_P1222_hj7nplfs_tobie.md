讲一个比较好理解和实现的做法。

对纵坐标扫描线。假设我们目前扫描到的纵坐标为 $y_0$。

三角形在扫描线上可以看做若干段线段 $[l_i,r_i]$。我们发现一个特点：如果存在 $i,j$ 两条线段满足 $[l_i,r_i]\subseteq [l_j,r_j]$，那么线段 $i$ 所对应的三角形一定会被 $j$ 覆盖住，所以我们可以忽略线段 $i$。

可以证明，舍弃无关线段并排序后的 $l_i$ 和 $r_i$ 分别单调递增。

有了这个性质之后便可以直接求出 $y_0$ 上的线段长度，对于每个 $y_0$ 时间复杂度为 $O(n\log n)$。

考虑哪些位置是重要的：如果两条线段相交，那么它们总会存在一个时刻被分开，如下图：

![image.png](https://s2.loli.net/2024/04/03/cmCzgaZuQXoRWI7.png)


所以我们可以将排序后的 $n$ 对相邻线段的分离时刻存下来。

事实上，每加入一个三角形，对分离时刻的贡献个数是 $O(1)$ 的，所以我们用 `std::set` 去重之后的关键点只有 $O(n)$ 个。

所以总时间为 $O(n)\times O(n\log n)=O(n^2\log n)$。

```cpp
#include<iostream>
#include<cstdio>
#include<set>
#include<algorithm>
using namespace std;
#define int long long
const int N=2009,inf=998244353;
struct sjx{
	int x,y,d;
	sjx(){} sjx(int x_,int y_,int d_){x=x_,y=y_,d=d_;}
}a[N];
bool operator< (sjx x,sjx y){return x.y<y.y;}
set<int> s;
struct xd{
	int l,r;
	xd(){} xd(int l_,int r_){l=l_,r=r_;}
}b[N],bb[N];
bool operator< (xd x,xd y){return x.l==y.l?x.r>y.r:x.l<y.l;}
int n,ans=0;
signed main()
{
	scanf("%lld",&n);
	for(int i=1;i<=n;i++)
	{
		scanf("%lld%lld%lld",&a[i].x,&a[i].y,&a[i].d);
		s.insert(a[i].y);
		s.insert(a[i].y+a[i].d);
	}
	int lsty0=(*s.begin()),lstlen=0;
	while(!s.empty())
	{
		set<int>::iterator it=s.begin();
		int y0=(*it);
		s.erase(s.begin());
		//求出上底边长度
		int cnt=0,cnt2=0;
		for(int i=1;i<=n;i++)
		if(a[i].y<y0&&y0<=a[i].y+a[i].d)
		b[++cnt]=xd(a[i].x,a[i].x+a[i].d+a[i].y-y0);
		sort(b+1,b+cnt+1);
		for(int i=1,lst=-inf;i<=cnt;i++)
		if(b[i].r>lst) lst=b[i].r,bb[++cnt2]=b[i];
		int sum=0,r0=-inf;
		for(int i=1;i<=cnt2;i++)
		{
			if(bb[i].l<r0)
			{
				sum+=bb[i].r-r0;
				s.insert(y0+(r0-bb[i].l));
			}
			else sum+=bb[i].r-bb[i].l;
			r0=bb[i].r;
		}
		ans+=(y0-lsty0)*(lstlen+sum);
		//以下需要考虑新加入的线段，更新下底边长度
		cnt=0,cnt2=0;
		for(int i=1;i<=n;i++)
		if(a[i].y<=y0&&y0<=a[i].y+a[i].d)
		b[++cnt]=xd(a[i].x,a[i].x+a[i].d+a[i].y-y0);
		sort(b+1,b+cnt+1);
		for(int i=1,lst=-inf;i<=cnt;i++)
		if(b[i].r>lst) lst=b[i].r,bb[++cnt2]=b[i];
		sum=0,r0=-inf;
		for(int i=1;i<=cnt2;i++)
		{
			if(bb[i].l<r0)
			{
				sum+=bb[i].r-r0;
				s.insert(y0+(r0-bb[i].l));
			}
			else sum+=bb[i].r-bb[i].l;
			r0=bb[i].r;
		}
		lstlen=sum;
		lsty0=y0;
	}
	printf("%lld",ans/2);
	puts((ans&1)?".5":".0");
}
```
