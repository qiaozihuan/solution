无脑一点，考虑 kruskal。

注意到有效的点只有 $O(m)$ 个，根据 kruskal 的原理，只需要从小到大考虑所有边权。

如果出现 $0$ 边权就优先考虑，接下来是 $1$ 的，这个时候我们就可以直接把 $2m$ 个点进行排序，然后相邻尝试连边，并且，一定是可以连就连上，最后搞出来连通的是若干个区间。

然后考虑那 $m$ 条边，因为相邻不能连所以必然相邻的点有边，所有我们可以把 $m$ 条边的端点左右扰动一下加入 kruskal 一起跑就好了。


```cpp
#include <bits/stdc++.h>
#define int long long 
using namespace std;
const int INF=8e6+5;
int n,m,aa[INF],bb[INF],cc[INF],p[INF],vis[INF];
int cnt[INF],fa_set[INF]; 
int find_set(int x) {return x==fa_set[x]?x:fa_set[x]=find_set(fa_set[x]);}
void mer(int x,int y) {x=find_set(x);y=find_set(y);fa_set[x]=y;}
int Get(int x) {
	int I=lower_bound(cnt+1,cnt+1+cnt[0],x)-cnt;
	if (I==cnt[0]+1) return cnt[0];
	return I;
}
struct P5{int x,y,z;}E[INF];int totE;
void solve() {
	cin>>n>>m;cnt[0]=0;map <int,map<int,int> >Map;
	for (int i=1;i<=m;i++) {
		cin>>aa[i]>>bb[i]>>cc[i];
		cnt[++cnt[0]]=aa[i];
		cnt[++cnt[0]]=bb[i];
		Map[aa[i]][bb[i]]=1;
	}
	sort(cnt+1,cnt+1+cnt[0]);
	cnt[0]=unique(cnt+1,cnt+1+cnt[0])-cnt-1;
	for (int w=1;w<=cnt[0];w++) fa_set[w]=w;
	for (int i=1;i<=m;i++) p[i]=i;
	for (int w=0;w<=cnt[0]+3;w++) vis[w]=0;
	for (int i=1;i<=m;i++)
		if (bb[i]==aa[i]+1) vis[Get(aa[i])]=1;
	sort(p+1,p+1+m,[](int x,int y){return cc[x]<cc[y];});
	int ans=0;
	for (int I=1;I<=m;I++) {
		int i=p[I];
		if (!cc[i]) 
			mer(Get(aa[i]),Get(bb[i]));			
	}
	// 1---cnt[1]
	if (cnt[0]) {
		ans+=cnt[1]-1;ans+=n-cnt[cnt[0]];
		for (int i=1;i<cnt[0];i++) {
			// cnt[i]---cnt[i+1]
			if (cnt[i]==cnt[i+1]-1) {
				if (vis[i]) ;
				else if (find_set(i)!=find_set(i+1))
					ans++,mer(i,i+1); 
			} else {
				if (find_set(i)!=find_set(i+1))
					ans+=cnt[i+1]-cnt[i],mer(i,i+1);
				else ans+=cnt[i+1]-cnt[i]-1;
			}
		}
	} else ans+=n-1;
	totE=0;
	for (int i=1;i<=m;i++) {
		E[++totE]={find_set(Get(aa[i])),find_set(Get(bb[i])),cc[i]};
		if (bb[i]+1<=n && !Map[aa[i]][bb[i]+1])
			E[++totE]={find_set(Get(aa[i])),find_set(Get(bb[i]+1)),abs(aa[i]-(bb[i]+1))};
		if (bb[i]-1>=1 && !Map[aa[i]][bb[i]-1])
			E[++totE]={find_set(Get(aa[i])),find_set(Get(bb[i]-1)),abs(aa[i]-(bb[i]-1))};
		if (aa[i]+1<=n && !Map[aa[i]+1][bb[i]])
			E[++totE]={find_set(Get(aa[i]+1)),find_set(Get(bb[i])),abs(aa[i]+1-bb[i])};
		if (aa[i]-1>=1 && !Map[aa[i]-1][bb[i]])
			E[++totE]={find_set(Get(aa[i]-1)),find_set(Get(bb[i])),abs(aa[i]-1-bb[i])};
		if (aa[i]-1>=1 && bb[i]+1<=n && !Map[aa[i]-1][bb[i]+1])
			E[++totE]={find_set(Get(aa[i]-1)),find_set(Get(bb[i]+1)),abs(aa[i]-1-(bb[i]+1))};
	}
	sort(E+1,E+1+totE,[](P5 A,P5 B){return A.z<B.z;});
	for (int w=1;w<=totE;w++) {
		if (find_set(E[w].x)==find_set(E[w].y)) continue;
//		cerr<<E[w].x<<" "<<<<" ok?\n";
		mer(E[w].x,E[w].y);ans+=E[w].z;
	}
	cout<<ans<<"\n";
}
signed main()
{
	ios::sync_with_stdio(false);
	int t=0;cin>>t;
	while (t--) solve();
	return 0;
}
```
