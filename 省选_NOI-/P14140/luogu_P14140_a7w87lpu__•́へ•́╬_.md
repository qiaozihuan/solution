## 思路

从右往左扫描线，树状数组维护哪些魔族是当前有贡献的，查询是容易的。

维护过程就是，给每个魔族一个权值。新加一个魔族时，把右边 $a$ 更大的魔族权值全体加一。权值达到 $k$ 的魔族立即失去贡献。

这个只需要一个以 $a$ 为下标的线段树，维护最大值，达到 $k$ 了就拎出来。

## 实现

跑的很慢。

```cpp
#include<stdio.h>
#include<algorithm>
#define N 1048576
#define lc ((i)<<1|1)
#define rc ((i)+1<<1)
using namespace std;
inline char nc()
{
	static char*l,*r,buf[99999];
	return l==r&&(r=(l=buf)+fread(buf,1,99999,stdin),l==r)?EOF:*l++;
}
inline void read(int&x)
{
	char c=nc();for(;c<'0'||'9'<c;c=nc());
	for(x=0;'0'<=c&&c<='9';x=(x<<3)+(x<<1)+(c^48),c=nc());
}
int n,k,q,a[N],inva[N],ans[N],maxn[N<<1],lazy[N<<1],szsz[N];
struct node
{
	int l,r,i;
	inline bool operator<(const node&kkk)const{return l>kkk.l;}
}b[N];
inline void upd(int i,int x){for(;i<=n;szsz[i]+=x,i+=i&-i);}
inline int qry(int i){int ans=0;for(;i;ans+=szsz[i],i&=i-1);return ans;}
inline void pd(int i)
{
	if(lazy[i])
	{
		maxn[lc]+=lazy[i],lazy[lc]+=lazy[i];
		maxn[rc]+=lazy[i],lazy[rc]+=lazy[i];
		lazy[i]=0;
	}
}
inline void work(int i,int l,int r)
{
	if(maxn[i]<k)return;
	if(l==r)
	{
		maxn[i]=-(1<<30);
		upd(inva[l],-1);
		return;
	}
	int mid=l+r>>1;pd(i);
	work(lc,l,mid);work(rc,mid+1,r);
	maxn[i]=max(maxn[lc],maxn[rc]);
}
inline void add(int i,int l,int r,int ql,int qr)
{
	if(qr<l||r<ql)return;
	if(ql<=l&&r<=qr){++lazy[i];++maxn[i];work(i,l,r);return;}
	int mid=l+r>>1;pd(i);
	add(lc,l,mid,ql,qr);add(rc,mid+1,r,ql,qr);
	maxn[i]=max(maxn[lc],maxn[rc]);
}
inline void upd(int i,int l,int r,int p)
{
	if(l==r){maxn[i]=0;return;}
	int mid=l+r>>1;pd(i);
	if(p<=mid)upd(lc,l,mid,p);
	else upd(rc,mid+1,r,p);
	maxn[i]=max(maxn[lc],maxn[rc]);
}
main()
{
	read(n);read(k);read(q);
	for(int i=1;i<=n;read(a[i]),--a[i],inva[a[i]]=i,++i);
	for(int i=0;i<N<<1;maxn[i++]=-(1<<30));
	for(int i=0;i<q;read(b[i].l),read(b[i].r),b[i].i=i,++i);
	sort(b,b+q);
	for(int i=n,j=0;i;--i)
	{
		add(0,0,n-1,a[i]+1,n-1);
		upd(0,0,n-1,a[i]);
		upd(i,1);
		for(;j<q&&b[j].l==i;ans[b[j].i]=qry(b[j].r),++j);
	}
	for(int i=0;i<q;printf("%d\n",ans[i++]));
}
```
