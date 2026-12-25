### [[APIO2009] 会议中心](https://www.luogu.com.cn/problem/P3626)

考虑一种暴力，对于 $i$ 暴力的判断在之前的限制中，选择 $i$ 所能得到的最多区间数，判断和最大值的关系，如果相等，将限制加入，否则跳过。

考虑新加入的区间在之前的抉择区间中左侧是 $l$ 区间，右侧是 $r$ 区间。

那么 $l\sim r$ 的都没有定好，只不过有一个最大值，那么将最大值从中撤销，然后将 $i$ 加入，看 $l\sim i,i\sim r$ 区间的最大区间数是不是和之前一样。

这个过程可以倍增的维护，对于区间 $i$，向后的最优抉择是定死的。因此可以通过倍增快速求出。

### CODE
```cpp
#include<bits/stdc++.h>
#define N 200005
#define ls (now<<1)
#define rs (now<<1|1)
#define M 1000000001
using namespace std;
int read()
{
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
int n,nx[N][22],ans,num,lm[N];
struct lim
{
	int l,r,id,w;
	bool operator <(lim b)const
	{
		return l<b.l;
	}
}k[N];
bool cmp1(lim a,lim b)
{
	if(a.r==b.r)return a.l>b.l;
	return a.r<b.r;
}
bool cmp3(lim a,lim b)
{
	return a.id<b.id;
}
set<lim> s;
signed main()
{
	n=read();lm[0]=1;
	for(int i=1;i<=21;i++)lm[i]=lm[i-1]*2;
	for(int i=1;i<=n;i++)
	{
		k[i].l=read();
		k[i].r=read();
		k[i].id=i;
	}
	k[0].l=0;k[0].r=0;
	k[n+1].l=M;k[n+1].r=M;k[n+1].id=n+1;
	sort(k+1,k+1+n,cmp1);
	for(int i=0,x=0;i<=n;i++)
	{
		while(k[x].l<=k[i].r)x++;
		nx[k[i].id][0]=k[x].id;
	}
	for(int i=1;i<=21;i++)
	{
		nx[n+1][i-1]=n+1;
		for(int j=0;j<=n;j++)
		nx[j][i]=nx[nx[j][i-1]][i-1];
	}
	int x=k[1].id;
	sort(k+1,k+1+n,cmp3);
	while(x!=n+1)
	{
		ans++;
		x=nx[x][0];
	}
	cout<<ans<<"\n";
	k[0].w=ans;k[n+1].w=0;
	s.insert(k[0]);s.insert(k[n+1]);
	for(int i=1;i<=n;i++)
	{
		auto r=s.upper_bound(k[i]);r--;
		auto l=r;r++;
		if(l->r>=k[i].l||r->l<=k[i].r)continue;
		int x=i,wl=0,wr=0;
		for(int j=21;j>=0;j--)
		{
			if(k[nx[x][j]].r<r->l)
			x=nx[x][j],wr+=lm[j];
		}
		x=l->id;
		for(int j=21;j>=0;j--)
		{
			if(k[nx[x][j]].r<k[i].l)
			x=nx[x][j],wl+=lm[j];
		}
		if(wl+wr+1==l->w)
		{
			lim p=*l;
			p.w=wl;
			s.erase(l);
			s.insert(p);
			p=k[i];p.w=wr;
			s.insert(p);
			cout<<i<<" ";
		}
	}
	return 0;
}
```
