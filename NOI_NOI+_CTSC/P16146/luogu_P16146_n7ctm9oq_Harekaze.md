是加强版 P2619 无疑了。

显然题目中有两种边，限制一种边的个数，这个可以直接挂上惩罚，再跑最小生成树，简单来说就是和 Tree I 一样的思路。

但是这个数据范围根本不够强，每次重排的 $O(m\log m\log c)$ 还是能在最大点 $<1$ 秒的时间里快速通过。但是我们发现每次挂还是那个惩罚的总是那一些边，所以直接将边分为两组，全局排序，再在 wqs 二分里进行一个归并类似物可以做到 $O(m\log c)$。

无解的话判一下连通性胡乱搞搞大概就可以了。

::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll R=1e5,INF=1e18;
const ll N=2e5+5,M=5e5+5;
struct node{int u,v,w;}a[M],b[M];
int n,m,k,t,x,p1,p2,f[N];bool vis[N];
inline int find(int x){return f[x]==x?x:f[x]=find(f[x]);}
inline bool cmp(node a,node b){return a.w==b.w?a.c>b.c:a.w<b.w;}
pair<ll,ll>solve(int mid)
{
	int pos1(0),pos2(0);
	ll ans(0),sum(0),cnt(0);
	for(int i=1;i<=n;i++)f[i]=i;
	for(int i=1;i<=p1;i++)a[i].w+=mid;
	while(cnt<n-1&&(pos1<=p1||pos2<=p2))
	{
		bool flag=true;
		if(pos1>p1)flag=false;
		else if(pos2>p2)flag=true;
		else flag=(a[pos1].w<=b[pos2].w);
		if(flag)
		{
			ll x=find(a[pos1].u),y=find(a[pos1].v);
			if(x!=y)f[x]=y,ans+=a[pos1].w,sum=sum+1,cnt=cnt+1;
			pos1=pos1+1;
		}
		else
		{
			ll x=find(b[pos2].u),y=find(b[pos2].v);
			if(x!=y)f[x]=y,ans+=b[pos2].w,cnt=cnt+1;
			pos2=pos2+1;
		}
	}
	for(int i=1;i<=p1;i++)a[i].w-=mid;
	if(cnt!=n-1)return {-1,-1};
	else return {ans,sum}; 
}
int main()
{
	scanf("%d%d%d%d",&n,&m,&k,&t);
	for(int i=1;i<=k;i++)scanf("%d",&x),vis[x]=1;
	for(int i=1;i<=m;i++)
	{
		int u,v,w;
		scanf("%d%d%d",&u,&v,&w);
		if(vis[u]^vis[v])a[++p1]={u,v,w};
		else b[++p2]={u,v,w};
	}
	sort(a+1,a+1+p1,cmp);
	sort(b+1,b+1+p2,cmp);
	ll l=-R,r=R,ans=INF;
	if(solve(l).second<k)return printf("-1\n"),0;
	if(solve(r).second>k)return printf("-1\n"),0;
	while(l<=r)
	{
		ll mid=(l+r)>>1;
		auto res=solve(mid);
		if(res.second>=t)l=mid+1,ans=res.first-t*mid;
		else r=mid-1;
	}
	printf("%lld\n",(ans==INF)?-1:ans);
	return 0;
}
```

::::
