题目相当于先进行 $n$ 次矩阵加，然后查询有几个点的值为 $x$，其中 $x$ 是 $m$ 的倍数。

矩阵加考虑每行单独差分，然后就变成了 $\mathcal{O}(1)$ 次列加，然后我们从左往右扫描线。

就是 $\mathcal{O}(n)$ 次区间加，然后查询 $\displaystyle \mathcal{O}(\frac{n^2}{m})=\mathcal{O}(n\sqrt{n})$ 次区间中某 $m$ 倍数出现次数。

考虑分块，但这个问题没办法直接用做到 $\mathcal{O}(1)$ 查询。

正难则反，对于每个块 $c$，其整块加的标记为 $t_c$，我们反过来考虑块中的元素在查询序列中出现了几次，也就是最后查询 $x-t_c$，记录每个 $x-t_c$ 出现几次即可。注意标记是查询时的。

遇见散块加直接重构，因为区间只有 $\pm 1$，所以单个块总变化量是 $\mathcal{O}(n)$，重构时只对所有 $x-t_c$ 中最小与最大之间的重构就可以。

离线逐块处理空间复杂度降至 $\mathcal{O}(n)$，时间复杂度为 $\mathcal{O}(n\sqrt{n})$。

```cpp
#include<bits/stdc++.h>
#define rd read()
#define gc pa == pb && (pb = (pa = buf) + fread(buf, 1, 10000, stdin), pa == pb) ? EOF : *pa++
#define min(x,y) (x<y?x:y)
#define max(x,y) (x<y?y:x)
using namespace std;
static char buf[10000], * pa(buf), * pb(buf);
inline int read()
{
	unsigned int x=0,s=gc;
	while(!isdigit(s))s=gc;
	while(isdigit(s))x=(x<<1)+(x<<3)+(s^48),s=gc;
	return x;
}
const int N=300005,block=700,S=N/block+5,inf=1e7;
int n,m,k,L,R,tot,t,mx,mn,a[N],w[N<<1];
long long ans[N];
struct node{int l,r,c;};vector<node> v[N];
inline void rebuild()
{
	for(int i=L;i<=R;++i)
		for(int j=max((a[i]-mx-1)/m+1,1),r=min((a[i]-mn)/m,k);j<=r;++j)ans[j]+=w[a[i]-j*m+N];
	if(mn<=mx)memset(w+N+mn,0,(mx-mn+1)<<2);
	mx=-inf,mn=inf;
}
signed main()
{
	n=rd,m=rd,k=n/m,tot=(n-1)/block+1,mx=-inf,mn=inf;
	for(int i=1,a,b,c,d;i<=n;++i)
		a=rd,b=rd,c=rd,d=rd-1,v[a].push_back({c,d,1}),v[b].push_back({c,d,-1});
	for(int g=1;g<=tot;rebuild(),++g)
	{
		L=R+1,R=min(R+block,n);
		for(int i=1;i<=n;++w[N-t],mn=min(mn,-t),mx=max(mx,-t),++i)for(auto [l,r,c]:v[i])
		{
			if(l>R||r<L)continue;if(l<=L&&r>=R)t+=c;
			else {rebuild();for(int j=max(l,L);j<=min(r,R);++j)a[j]+=c;}
		}
	}
	for(int i=1;i<=k;++i)cout<<ans[i]<<'\n';
	return 0;
}
```

但是这份离线逐块处理的代码被卡常了，我们发现即使不使用离线逐块处理，空间也不会爆太多，我们直接将前一半和后一半的块分两次处理即可喜提最劣解。

```cpp
#include<bits/stdc++.h>
#define rd read()
#define gc pa == pb && (pb = (pa = buf) + fread(buf, 1, 100000, stdin), pa == pb) ? EOF : *pa++
#define min(x,y) (x<y?x:y)
#define max(x,y) (x<y?y:x)
using namespace std;
static char buf[100000], * pa(buf), * pb(buf);
inline int read()
{
	unsigned int x=0,s=gc;
	while(!isdigit(s))s=gc;
	while(isdigit(s))x=(x<<1)+(x<<3)+(s^48),s=gc;
	return x;
}
const int N=300005,block=390,S=N/block+5,inf=1e7;
int n,m,k,tot,p,P;
int a[N],t[S],w[S>>1][N],bl[N],L[S],R[S],mn[S],mx[S];
long long ans[N];
struct node{int l,r,c;};vector<node> v[N];
inline void rebuild(int x)
{
	for(int i=L[x];i<=R[x];++i)
		for(int j=max((a[i]-mx[x]-1)/m+1,1),r=min((a[i]-mn[x])/m,k);j<=r;++j)
			ans[j]+=w[x-p][a[i]-j*m+N];
	if(mn[x]<=mx[x])memset(w[x-p]+N+mn[x],0,(mx[x]-mn[x]+1)<<2);
	mx[x]=-inf,mn[x]=inf;
}
inline void add(int l,int r,int c)
{
	if(bl[l]==bl[r]){rebuild(bl[l]);for(int i=l;i<=r;++i)a[i]+=c;return;}
	if(l!=L[bl[l]])add(l,R[bl[l]],c);else t[bl[l]]+=c;
	if(r!=R[bl[r]])add(L[bl[r]],r,c);else t[bl[r]]+=c;
	for(int i=bl[l]+1;i<bl[r];++i)t[i]+=c;
}
signed main()
{
	n=rd,m=rd,k=n/m,tot=(n-1)/block+1;
	for(int i=1;i<=tot;++i)mn[i]=inf,mx[i]=-inf;
	for(int i=1,a,b,c,d;i<=n;bl[i]=(i-1)/block+1,++i)
		a=rd,b=rd,c=rd,d=rd-1,v[a].push_back({c,d,1}),v[b].push_back({c,d,-1});
	for(int i=1;i<=tot;++i)L[i]=R[i-1]+1,R[i]=i*block;R[tot]=n;
	P=R[tot>>1];
	for(int i=1;i<=n;++i)
	{
		for(auto [l,r,c]:v[i])if(l<=P)add(l,min(r,P),c);
		for(int j=1;j<=(tot>>1);++j)++w[j][N-t[j]],mn[j]=min(mn[j],-t[j]),mx[j]=max(mx[j],-t[j]);
	}
	for(int i=1;i<=(tot>>1);++i)rebuild(i);
	p=tot>>1;
	for(int i=1;i<=n;++i)
	{
		for(auto [l,r,c]:v[i])if(r>=P)add(max(l,P),r,c);
		for(int j=p+1;j<=tot;++j)++w[j-p][N-t[j]],mn[j]=min(mn[j],-t[j]),mx[j]=max(mx[j],-t[j]);
	}
	for(int i=p+1;i<=tot;++i)rebuild(i);
	for(int i=1;i<=k;++i)cout<<ans[i]<<'\n';
	return 0;
}
```
