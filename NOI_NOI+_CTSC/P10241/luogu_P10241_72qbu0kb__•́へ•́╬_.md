## 思路

点分治套 LIS 板子。LIS 用 $f_i$ 表示长度为 $i$ 的最小结尾的那种。

时间复杂度 $\mathcal O(n\log^2n)$。

## code

```cpp
#include<stdio.h>
#include<algorithm>
#include<vector>
#define N 100009
#define explore(u,v) if(x.empty()||x.back()<u)\
{\
	x.emplace_back(u);if(ans<x.size())ans=x.size();\
	v;\
	x.pop_back();\
}\
else\
{\
	int org=*lower_bound(x.begin(),x.end(),u);\
	*lower_bound(x.begin(),x.end(),u)=u;\
	v;\
	*lower_bound(x.begin(),x.end(),u)=org;\
}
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
int n,a[N],h[N],e[N<<1],nxt[N<<1],cen,ans;bool ban[N];
inline int dfs(int n,int i,int f)
{
	int sz=1,maxn=-1;
	for(int j=h[i];j;j=nxt[j])if(e[j]^f)if(!ban[e[j]])
	{
		int x=dfs(n,e[j],i);sz+=x;
		if(x>maxn)maxn=x;
	}
	if(n-sz>maxn)maxn=n-sz;
	if(maxn<<1<=n)cen=i;
	return sz;
}
inline void onion(vector<int>&x,vector<int>y)
{
	if(x.size()<y.size())x.swap(y);
	for(int i=0;i<y.size();++i)x[i]=min(x[i],y[i]);
}
inline void down(int i,int f,vector<int>&x)
{
	explore(a[i],for(int j=h[i];j;j=nxt[j])if(e[j]^f)if(!ban[e[j]])down(e[j],i,x));
}
inline vector<int>up(int i,int f)
{
	vector<int>x;
	for(int j=h[i];j;j=nxt[j])if(e[j]^f)if(!ban[e[j]])onion(x,up(e[j],i));
	explore(a[i],return x);
}
inline void dfz(int i)
{
	ban[i]=1;
	vector<int>x,ee;
	for(int j=h[i];j;j=nxt[j])if(!ban[e[j]])
	{
		explore(a[i],down(e[j],i,x));
		onion(x,up(e[j],i));
		ee.emplace_back(e[j]);
	}
	explore(a[i],);
	x.clear();
	if(ee.size())for(int j=ee.size()-1;j>=0;--j)
	{
		explore(a[i],down(ee[j],i,x));
		onion(x,up(ee[j],i));
	}
	explore(a[i],);
	for(int j=h[i];j;j=nxt[j])if(!ban[e[j]])
		dfs(dfs(0,e[j],i),e[j],i),dfz(cen);
}
main()
{
	read(n);for(int i=0;i<n;read(a[i++]));
	for(int i=1,u,v;i<n;++i)read(u),read(v),--u,--v,
		e[i]=v,nxt[i]=h[u],h[u]=i,e[i+n]=u,nxt[i+n]=h[v],h[v]=i+n;
	dfs(n,0,0);dfz(cen);
	printf("%d",ans);
}
```
