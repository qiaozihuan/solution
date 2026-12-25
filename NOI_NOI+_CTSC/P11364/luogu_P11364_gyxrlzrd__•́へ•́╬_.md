## 思路

我是先考虑了链的性质再得到这个做法的。

考虑对于一个点（即一棵子树）找他能贡献到哪些询问。这个贡献显然就是这个点（子树根）的深度。找出该子树的所有编号值域连续段。当然应该找极长的。

设 $u$ 为 $v$ 的父亲。如果某个连续段，$u$ 也有，$v$ 也有，那么 $u$ 的这个连续段就完全没用，显然 $v$ 的深度更大，答案更优。故不在 $u$ 处记录这个连续段。

根据上面一段话，考虑树上启发式合并，儿子的连续段直接给到父亲的，父亲无须记录；儿子给到父亲的时候发生了多个儿子的多个连续段合并，产生了新的大连续段，则记录下来。

编号 $i$ 与 $i+1$ 之间只会合并一次，故合并只会有至多 $n-1$ 次，再加上 $n$ 个单点，总共是至多 $2n-1$ 个记录下来的段。

这些段记录下来怎么贡献到询问呢？

设我有一个段 $[L,R]$，一个询问 $[l,r,k]$。

当 $L\leq l\leq R\leq r$ 时，有贡献当且仅当 $R-l+1\geq k$。此时 $\operatorname{LCA^*}(l,R)$ 就是这个段的来源的那个点。

当 $l\leq L\leq r\leq R$ 时，同理。

这两种二维偏序贡献一下即可。

当 $l\leq L\leq R\leq r$ 时，有贡献当且仅当 $R-L+1\geq k$。

根据 stcm 的结论，注意到所有的段 $[L,R]$ 只包含或相离，不交叉。把所有的段按 $R-L$ 从大到小排序，所有询问按 $k$ 从大到小排序。加入小的段的时候删除大的段，线段树一下即可。

贡献复杂度 $\mathcal O(n\log n)$。前面的找出连续段的过程，我场上写的启发式合并 $\mathcal O(n\log^2 n)$，也可以优化到 $\mathcal O(n\log n)$，但是没写。

## Implementation

```cpp
#include<stdio.h>
#include<map>
#include<string.h>
#include<algorithm>
#define N 500009
#define lc ((i)<<1|1)
#define rc ((i)+1<<1)
using namespace std;
inline char nc()
{
	static char buf[99999],*l,*r;
	return l==r&&(r=(l=buf)+fread(buf,1,99999,stdin),l==r)?EOF:*l++;
}
inline void read(int&x)
{
	char c=nc();for(;c<'0'||'9'<c;c=nc());
	for(x=0;'0'<=c&&c<='9';x=(x<<3)+(x<<1)+(c^48),c=nc());
}
int n,m,q,h[N],e[N<<1],nxt[N<<1],ans[N],szsz[N],tre[N<<2];
map<int,int>mmp;
struct node{int l,r,k,id;}a[N<<1],b[N];
inline bool cmp1(const node&x,const node&y){return x.l<y.l;}
inline bool cmp2(const node&x,const node&y){return x.r>y.r;}
inline bool cmp3(const node&x,const node&y){return x.r-x.l>y.r-y.l;}
inline bool cmp4(const node&x,const node&y){return x.k>y.k;}
inline map<int,int>dfs(int i,int f,int dep)
{
	map<int,int>u;u[i]=i;a[m++]=(node){i,i,dep};
	for(int j=h[i];j;j=nxt[j])if(e[j]^f)
	{
		map<int,int>v=dfs(e[j],i,dep+1);
		if(u.size()<v.size())u.swap(v);
		for(map<int,int>::iterator it=v.begin();it!=v.end();++it)
		{
			map<int,int>::iterator i=u.emplace(*it).first,j=i;
			bool ok=0;
			if(j!=u.begin())
			{
				--j;
				if(j->second+1==i->first)
				{
					ok=1;
					j->second=i->second;
					u.erase(i);i=j;
				}
			}
			j=i;++j;
			if(j!=u.end())if(i->second+1==j->first)
			{
				ok=1;
				i->second=j->second;
				u.erase(j);
			}
			if(ok)a[m++]=(node){i->first,i->second,dep};
		}
	}
	return u;
}
inline void max(int&x,int y){if(x<y)x=y;}
inline void upd(int i,int x){for(;i<=n;max(szsz[i],x),i+=i&-i);}
inline int qry(int i){int ans=0;for(;i;max(ans,szsz[i]),i&=i-1);return ans;}
inline void upd(int i,int l,int r,int p,int x)
{
	max(tre[i],x);
	if(l==r)return;
	int mid=l+r>>1;
	if(p<=mid)upd(lc,l,mid,p,x);
	else upd(rc,mid+1,r,p,x);
}
inline int qry(int i,int l,int r,int ql,int qr)
{
	if(qr<l||r<ql)return 0;
	if(ql<=l&&r<=qr)return tre[i];
	int mid=l+r>>1;
	int x=qry(lc,l,mid,ql,qr);
	max(x,qry(rc,mid+1,r,ql,qr));
	return x;
}
main()
{
	freopen("query.in","r",stdin);freopen("query.out","w",stdout);
	read(n);
	for(int i=1,u,v;i<n;++i)read(u),read(v),--u,--v,
		e[i]=v,nxt[i]=h[u],h[u]=i,
		e[i+n]=u,nxt[i+n]=h[v],h[v]=i+n;
	dfs(0,0,1);

	read(q);
	for(int i=0;i<q;++i)read(b[i].l),--b[i].l,read(b[i].r),--b[i].r,
		read(b[i].k),b[i].id=i;

	sort(a,a+m,cmp1);sort(b,b+q,cmp1);
	for(int i=0,j=0;j<q;)if(i<m&&a[i].l<b[j].l)
		upd(n-a[i].r,a[i].k),++i;
	else max(ans[b[j].id],qry(n-(b[j].l+b[j].k-1))),++j;

	sort(a,a+m,cmp2);sort(b,b+q,cmp2);memset(szsz,0,sizeof(szsz));
	for(int i=0,j=0;j<q;)if(i<m&&a[i].r>b[j].r)
		upd(a[i].l+1,a[i].k),++i;
	else max(ans[b[j].id],qry(b[j].r-b[j].k+1+1)),++j;

	sort(a,a+m,cmp3);sort(b,b+q,cmp4);
	for(int i=0,j=0;j<q;)if(i<m&&a[i].r-a[i].l+1>=b[j].k)
	{
		map<int,int>::iterator it=mmp.upper_bound(a[i].l);
		if(it!=mmp.begin())
		{
			--it;
			if(it->first<=a[i].l&&a[i].r<=it->second)mmp.erase(it);
		}
		mmp[a[i].l]=a[i].r;
		upd(0,0,n-1,a[i].r,a[i].k);++i;
	}
	else
	{
		map<int,int>::iterator it=mmp.lower_bound(b[j].l);
		if(it!=mmp.end())
			max(ans[b[j].id],qry(0,0,n-1,it->first,b[j].r));
		++j;
	}

	for(int i=0;i<q;printf("%d\n",ans[i++]));
}
```
