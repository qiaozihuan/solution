## 思路

离线下来从右往左扫描线。

用 ODT 维护形如“$l$ 到 $r$ 时间最远能到达 $y$”的信息。

遇到灭灯的时间段，在这段时间里把最远到达位置改为当前扫到的位置。

把这些信息的出现与失效再离线下来，则有 $\mathcal O(n)$ 条。

查询操作应当在扫到的时候加入，形如“先前的信息中，最远到达 $\geq y$ 的时间中有多少是先于查询的时间的”。

这是三维偏序，直接上 cdq 即可。复杂度 $\mathcal O(n\log^2n)$。

为什么查询可以直接在“先前的信息”中找？因为只有中间全是亮灯，信息才能保留，否则信息会在中间灭灯的地方被删掉。

## code

ODT 常数有点大，跑得很慢。

```cpp
#include<stdio.h>
#include<vector>
#include<map>
#define pr pair<int,int> 
#define N 1048576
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
int n,m,q,sz;char s[N];vector<int>o[N],qx[N],qt[N],id[N];
map<int,pr>mmp;long long ans[N],sum[N],lazy[N];
struct node{int tl,tr,y,x;}a[N],b[N];
inline void pd(int i,int l,int mid,int r)
{
	if(lazy[i])
	{
		sum[lc]+=lazy[i]*(mid-l+1);lazy[lc]+=lazy[i];
		sum[rc]+=lazy[i]*(r-mid);lazy[rc]+=lazy[i];
		lazy[i]=0;
	}
}
inline void upd(int i,int l,int r,int ql,int qr,int x)
{
	if(qr<l||r<ql)return;
	if(ql<=l&&r<=qr){sum[i]+=x*(r-l+1);lazy[i]+=x;return;}
	int mid=l+r>>1;pd(i,l,mid,r);
	upd(lc,l,mid,ql,qr,x);upd(rc,mid+1,r,ql,qr,x);
	sum[i]=sum[lc]+sum[rc];
}
inline long long qry(int i,int l,int r,int ql,int qr)
{
	if(qr<l||r<ql)return 0;
	if(ql<=l&&r<=qr)return sum[i];
	int mid=l+r>>1;pd(i,l,mid,r);
	return qry(lc,l,mid,ql,qr)+qry(rc,mid+1,r,ql,qr);
}
inline void cdq(int l,int r)
{
	if(l==r)return;
	int mid=l+r>>1,k=l,i=l,j=mid+1;cdq(l,mid);cdq(mid+1,r);
	for(int i=l;i<=r;b[i]=a[i],++i);
	for(;i<=mid&&j<=r;)if(b[i].y>=b[j].y)
	{
		if(~b[i].tl)upd(0,0,m,b[i].tl,b[i].tr,b[i].x);
		a[k++]=b[i++];
	}
	else
	{
		if(b[j].tl>>31)ans[b[j].x]+=qry(0,0,m,0,b[j].tr);
		a[k++]=b[j++];
	}
	for(;j<=r;a[k++]=b[j++])
		if(b[j].tl>>31)ans[b[j].x]+=qry(0,0,m,0,b[j].tr);
	for(int j=l;j<i;++j)if(~b[j].tl)upd(0,0,m,b[j].tl,b[j].tr,-b[j].x);
	for(;i<=mid;a[k++]=b[i++]);
}
main()
{
	read(n);read(m);
	for(int i=1;i<=n;o[i++].emplace_back(0))
		for(;s[i]=nc(),(s[i]^'0')&&(s[i]^'1'););
	for(int i=1,c,x,y;i<=m;++i)
	{
		for(;c=nc(),(c^'q')&&(c^'t'););
		if(c^'q')read(x),o[x].emplace_back(i);
		else read(x),read(y),qx[x].emplace_back(y),
			qt[x].emplace_back(i),id[x].emplace_back(q++);
	}
	mmp[0]=(pr){m,n+1};
	a[sz++]=(node){0,m,n+1,1};
	for(int i=n;i;--i)
	{
		o[i].emplace_back(m+1);
		for(int j=s[i]^'0';j+1<o[i].size();j+=2)
		{
			map<int,pr>::iterator it=mmp.lower_bound(o[i][j]);
			for(;it!=mmp.end()&&it->first<o[i][j+1];)
				if(it->second.first<o[i][j+1])
			{
				a[sz++]=(node){it->first,it->second.first,
					it->second.second,-1};
				it=mmp.erase(it);
			}
			else
			{
				a[sz++]=(node){it->first,o[i][j+1]-1,it->second.second,-1};
				mmp[o[i][j+1]]=it->second;mmp.erase(it);break;
			}
			it=mmp.lower_bound(o[i][j]);
			if(it!=mmp.begin())
			{
				--it;
				if(it->second.first>=o[i][j])if(it->second.first<o[i][j+1])
				{
					a[sz++]=(node){o[i][j],it->second.first,
						it->second.second,-1};
					it->second.first=o[i][j]-1;
				}
				else
				{
					a[sz++]=(node){o[i][j],o[i][j+1]-1,it->second.second,-1};
					mmp[o[i][j+1]]=it->second;
					it->second.first=o[i][j]-1;
				}
			}
			a[sz++]=(node){o[i][j],o[i][j+1]-1,i,1};
			mmp[o[i][j]]=(pr){o[i][j+1]-1,i};
		}
		for(int j=0;j<qx[i].size();++j)
			a[sz++]=(node){-1,qt[i][j]-1,qx[i][j],id[i][j]};
	}
	cdq(0,sz-1);
	for(int i=0;i<q;printf("%lld\n",ans[i++]));
}
```
