做了好久，但是好歹是我自己做出来的。

因为和位置没关系，先对高度进行排序，从小到大。

显然我们将酒店设在最矮的地方。

我们继续考虑显然如果我们要新建连接设施，一定是建在前缀中 $C$ 最小的位置。

而对于升高海拔接在某些点后面的操作，我们考虑假如 $x_u'\to x_w'\to x_v',x_u\le x_v\le x_w$，其中 $x_u$ 表示前 $u$ 这个点原高度，而 $x_u'$ 表示最后的高度。

如果存在上面这种情况，显然选择 $u\to v\to w$ 显然不劣。

所以我们考虑记 $f_{i,j,q}$ 表示前面有 $j$ 个可以连接，然后有 $q$ 个下放的后面了。

当然可能新建一些连接设施，可以直接从 $f_{i,j,q}\to f_{i,j+1,q-1}$，这个是容易的，原本我想这是枚举新建多少个，但是显然差分建造是方便的，这样复杂度就不是 $O(n^4)$，而是 $O(n^3)$ 的了。

至于其他的细节不多。

不过我们离散化之后，如果高度为 $x$ 的有 $t$ 个，那么 $x+1,x+2\dots x+t-1$ 也要加入我们的离散化数组中。

总时间复杂度 $O(n^3)$。


```
#include<bits/stdc++.h>
#define Yzl unsigned long long
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
#define pi pair<int,int>
typedef long long LL;

using namespace std;

const Yzl Lty=20120712;

const int MAXN=310,inf=1e9+1;
int n;
LL K;
struct ddl {
	LL x,y;
}a[MAXN];
bool cmp(ddl a,ddl b) {
	if(a.x!=b.x) return a.x<b.x;
	return a.y<b.y;
}
map<LL,LL> ma,mb,mc;
int ind[MAXN],sum[MAXN],bb[MAXN],cnt;
LL f[MAXN][MAXN][MAXN];
int main () {
	scanf("%d%lld",&n,&K);
	for(int i=1;i<=n;++i) {
		scanf("%lld%lld",&a[i].x,&a[i].y);
		LL ls=a[i].x; 
		while(ma.count(ls)) {
			++ma[ls];
			++ls;
		} ++ma[ls];
		if(!mb.count(a[i].x)) mb[a[i].x]=a[i].y;
		else mb[a[i].x]=min(mb[a[i].x],a[i].y);
		++mc[a[i].x];
	}
	for(auto t:ma) {
		ind[++cnt]=t.fi;
		sum[cnt]=mc[t.fi]; bb[cnt]=inf;
		if(mb.count(t.fi)) bb[cnt]=min(bb[cnt],(int)mb[t.fi]);
	}
	for(int i=0;i<=n;++i) {
		for(int j=0;j<=n+2;++j) {
			for(int q=0;q<=n+2;++q) {
				f[i][j][q]=1e15;
			}
		}
	}
	f[1][1][sum[1]-1]=0; LL tb=bb[1];
	for(int i=2;i<=cnt;++i) {
		for(int j=1;j<=n+1;++j) {
			for(int q=0;q<=n;++q) {
				int tt=q+sum[i];
				if(tt>n) continue;
				LL ls=f[i-1][j][q]+(LL)q*(ind[i]-ind[i-1])*K;
				tt=max(tt-j,0);
				if(ls<1e18&&(!q||(ind[i]-ind[i-1])*K<=1e13)) f[i][j][tt]=min(f[i][j][tt],ls);
				if(f[i][j][tt]<1e18&&tt) f[i][j+1][tt-1]=min(f[i][j+1][tt-1],f[i][j][tt]+tb);
			}
		} tb=min(tb,(LL)bb[i]);
	} LL ans=1e18;
	for(int i=0;i<=n+1;++i) ans=min(ans,f[cnt][i][0]);
	printf("%lld\n",ans);
	return 0;
}

```
