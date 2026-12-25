没有斜线的时候是一个经典的扫描线问题，我们把一条横线或者竖线直接当成一个矩形做矩形并面积，这是一个经典的扫描线问题，复杂度为 $O(q\log q)$。

有斜线的时候，我们先把重叠的斜线合并起来，剩余的斜线互相平行所以不会相交。

我们先画所有横竖线，然后统计每条斜线会让多少个点变黑，也就是统计一条斜线上有多少个点已经被染黑，用斜线长度减去这个值就是这条斜线的贡献。

只要枚举直线，由于每条直线与斜线最多有一个交点，求出有多少不同的交点即可。这部分复杂度为 $O(kq\log q)$，$k$ 为斜线数量。

```cpp
// wo shi huahua
#include <stdio.h>
#include <string.h>
#include <algorithm>
#include <queue>
#include <assert.h>
#include <math.h>
#include <set>
#define odb(x) printf("%lld ",x)
#define odl(x) printf("%lld\n",x)
#define odp(x,y) printf("%lld %lld\n",x,y)
#define int long long
inline int read()
{
    int num=0,f=1;char c=getchar();
    while(c<48||c>57){if(c=='-')f=-1;c=getchar();}
    while(c>47&&c<58)num=num*10+(c^48),c=getchar();
    return num*f;
}
int lx[1234567],ly[1234567];
struct op{
	int x,y,z,w,tp;
}a[1234567];
int cx,cy;
void FX(int &x){x=std::lower_bound(lx+1,lx+1+cx,x)-lx;}
void FY(int &y){y=std::lower_bound(ly+1,ly+1+cy,y)-ly;}
struct qwq{
	int l,r;
};
std::vector<qwq>s[1234567][2];
namespace segt{
	int mn[1234567],cc[1234567],tag[1234567];
	int Q(){return mn[1]==0?cc[1]:0;}
	#define lc o*2
	#define rc o*2+1
	void pd(int o){tag[lc]+=tag[o],tag[rc]+=tag[o],mn[lc]+=tag[o],mn[rc]+=tag[o],tag[o]=0;}
	void pu(int o)
	{
		mn[o]=std::min(mn[lc],mn[rc]);
		cc[o]=0;
		if(mn[o]==mn[lc])cc[o]+=cc[lc];
		if(mn[o]==mn[rc])cc[o]+=cc[rc];
	}
	void add(int o,int l,int r,int L,int R,int v)
	{
		if(L<=l&&r<=R)
		{
			tag[o]+=v;
			mn[o]+=v;
			return;
		}
		pd(o);
		int m=l+r>>1;
		if(L<=m)add(lc,l,m,L,R,v);
		if(m<R)add(rc,m+1,r,L,R,v);
		pu(o);
	}
	void add(int l,int r,int v)
	{
		add(1,1,cy-1,l,r,v);
	}
	void build(int o,int l,int r)
	{
		if(l==r)
		{
			cc[o]=ly[l+1]-ly[l];
			mn[o]=tag[o]=0;
			return;
		}
		int m=l+r>>1;
		build(lc,l,m);
		build(rc,m+1,r);
		pu(o);
	}
}
using namespace segt;
int tmp[1234567];
op b[9];
int ss;
void wugecu()
{
	// for(int q=1;q<=ss;q++)
	// puts("SDSADASD");
	while(1)
	{
		for(int i=1;i<=ss;i++)
			for(int j=1;j<=ss;j++)
				if(j!=i)
				{
					if(b[i].y-b[i].x==b[j].y-b[j].x)
					{
						// puts("yye");
						if(b[i].x<=b[j].x&&b[j].x<b[i].z)
						
						{
							b[i].z=std::max(b[i].z,b[j].z);
							b[i].w=std::max(b[i].w,b[j].w);
							if(j!=ss)std::swap(b[j],b[ss]);
							ss--;
							goto cu;
						}
					}
				}
		break;
		cu:;
	}
}
signed main()
{
	// freopen("color.in","r",stdin);
	// freopen("color.out","w",stdout);
	int ID=read();
	int n=read(),m=read(),q=read();cx=0,cy=0;
	for(int i=1;i<=q;i++)
	{
		int tp=read(),x=read(),y=read(),z=read(),w=read();
		if(x>z)std::swap(x,z);
		if(y>w)std::swap(y,w);
		z++,w++;
		a[i]={x,y,z,w,tp};
		if(tp==3)
		{
			// printf("%d %d %d\n",y-x,x,z);
			b[++ss]={x,y,z,w,tp};
			continue;
		}
		lx[++cx]=x;lx[++cx]=z;ly[++cy]=y;ly[++cy]=w;
	}
	wugecu();
	lx[++cx]=1,lx[++cx]=n+1;ly[++cy]=1,ly[++cy]=m+1;
	std::sort(lx+1,lx+1+cx);cx=std::unique(lx+1,lx+1+cx)-lx-1;
	std::sort(ly+1,ly+1+cy);cy=std::unique(ly+1,ly+1+cy)-ly-1;
	for(int i=1;i<=q;i++)
	{
		if(a[i].tp==3)continue;
		FX(a[i].x);FX(a[i].z);
		FY(a[i].y),FY(a[i].w);
		if(a[i].tp==1)
		{
			s[a[i].x][0].push_back({a[i].y,a[i].w-1});
			s[a[i].z][1].push_back({a[i].y,a[i].w-1});
		}
		else if(a[i].tp==2)
		{
			s[a[i].x][0].push_back({a[i].y,a[i].w-1});
			s[a[i].z][1].push_back({a[i].y,a[i].w-1});
		}
	}
	build(1,1,cy-1);
	int ans=0;
	for(int i=1;i<=cx;i++)
	{
		// printf("%d ",lx[i]);
		ans+=(m-Q())*(lx[i]-lx[i-1]);
		for(qwq t:s[i][0])add(t.l,t.r,1);
		for(qwq t:s[i][1])add(t.l,t.r,-1);
	}
	for(int i=1;i<=q;i++)if(a[i].tp!=3)
		a[i].x=lx[a[i].x],
		a[i].z=lx[a[i].z],
		a[i].y=ly[a[i].y],
		a[i].w=ly[a[i].w];
	for(int i=1;i<=ss;i++)a[q+i]=b[i];
	for(int i=q+1;i<=q+ss;i++)
	{
		int cc=0;
		for(int j=1;j<=q;j++)
		{
			if(a[j].tp==1)
			{
				int fx=a[j].y-a[i].y+a[i].x;
				if(a[i].y<=a[j].y&&a[j].y<a[i].w&&a[j].x<=fx&&fx<a[j].z)
					tmp[++cc]=fx-a[i].x;
			}
			else if(a[j].tp==2)
			{
				int fy=a[j].x-a[i].x+a[i].y;
				if(a[i].x<=a[j].x&&a[j].x<a[i].z&&a[j].y<=fy&&fy<a[j].w)
					tmp[++cc]=fy-a[i].y;
			}
			else
			{
				// 
			}
		}
		std::sort(tmp+1,tmp+cc+1);
		cc=std::unique(tmp+1,tmp+cc+1)-tmp-1;
		ans+=(a[i].z-a[i].x-cc);
	}
	odl(ans);
}	
```
