乍一眼是个二维偏序，但发现要处理树上问题。

树上问题可以通过 $dfn$ 转化为区间问题，为方便下文解释，这里称 $l_i=dfn_i,r_i=dfn_i+size_i$。

那么另其 $dfn$ 为第三维，一样的三维偏序做，树状数组查询区间 $[l_i,r_i]$ 的数量即可。

这道题卡排序，对于本题的三维偏序，$x$ 对 $y$ 产生贡献，需满足：

- $red_x\le red_y$；
- $blue_x\le blue_y$；
- $l_y\le l_x\le r_y$。

发现第三维和一般三维偏序不太一样，那么排序的时候也要按照这个顺序，这么排：

```cpp
bool cmp(aa a,aa b) 
{
	return a.a==b.a?(a.b==b.b?(a.r==b.r?a.l>b.l:a.r<b.r):a.b<b.b):a.a<b.a;
}
```

剩下的 cdq 直接跑就行了。

```cpp
#include<bits/stdc++.h>
#define ll long long 
#define endl '\n'
#define sort stable_sort
using namespace std;
const int N=2e5+10;
template<typename Tp> inline void read(Tp&x)
{
	x=0;register bool z=true;
	register char c=getchar();
	for(;c<'0'||c>'9';c=getchar()) if(c=='-') z=0;
	for(;'0'<=c&&c<='9';c=getchar()) x=(x<<1)+(x<<3)+(c^48);
	x=(z?x:~x+1);
}
template<typename T,typename ...Tp> inline void read(T &x,Tp &...y){read(x);read(y...);}
template<typename Tp> inline void wt(Tp x)
{if(x>9)wt(x/10);putchar((x%10)+'0');}
template<typename Tp> inline void write(Tp x)
{if(x<0)putchar('-'),x=~x+1;wt(x);}
template<typename T,typename ...Tp> inline void write(T x,Tp ...y){write(x);putchar(' ');write(y...);}
int n,tot,ans[N],c[N];
vector<int>e[N];
struct aa {int a,b,l,r,id;}a[N],tmp[N];
bool cmp(aa a,aa b) 
{
	return a.a==b.a?(a.b==b.b?(a.r==b.r?a.l>b.l:a.r<b.r):a.b<b.b):a.a<b.a;
}
void dfs(int x,int fa)
{
	a[x].l=++tot; a[x].id=x;
	for(int y:e[x]) if(y!=fa) dfs(y,x);
	a[x].r=tot;
}
int lowbit(int x) {return x&-x;}
void add(int x,int d) {for(;x<=n;x+=lowbit(x)) c[x]+=d;}
int ask(int l,int r)
{
	int ans=0; l--;
	for(;r;r-=lowbit(r)) ans+=c[r];
	for(;l;l-=lowbit(l)) ans-=c[l];
	return ans;
}
void cdq(int l,int r)
{
	if(l==r) return ;
	int mid=(l+r)>>1,x=l,y=mid+1,tot=l;
	cdq(l,mid),cdq(mid+1,r);
	for(;y<=r;y++)
	{
		for(;a[x].b<=a[y].b&&x<=mid;x++)
		{
			add(a[x].l,1);
			tmp[tot++]=a[x];
		}
		ans[a[y].id]+=ask(a[y].l,a[y].r);
		tmp[tot++]=a[y];
	}
	for(int i=l;i<=x-1;i++) add(a[i].l,-1);
	for(;x<=mid;x++) tmp[tot++]=a[x];
	for(int i=l;i<=r;i++) a[i]=tmp[i];
}
signed main()
{
	read(n);
	for(int i=1,x,y;i<=n-1;i++)
	{
		read(x,y);
		e[x].push_back(y),e[y].push_back(x);
	}
	dfs(1,0);
	for(int i=1,x,y;i<=n;i++) read(a[i].a,a[i].b);
	sort(a+1,a+1+n,cmp);
	cdq(1,n);
	for(int i=1;i<=n;i++) 
		if(ans[i]) write(ans[i]),puts("");
}
```
