无聊缝合题。

显然二分转化为判定，容易做 $k$ 遍 dij 求出每个点能合法地到达哪些点，显然原图可以是一个二分图的形式，问题转化为判定是否有完美匹配。

显然流是没有前途的，但是这个一脸就是很可以上 Hall 定理的样子。不是很好枚举经典形式中左边的点集并计算邻域，但是我们右边的点压缩一下只有 $k$ 个啊，正难则反，考虑枚举右边点集，那这个点集可以称为哪些左边点集的邻域呢？显然我们只需要关注点数最多的那个，也就是连边完全包含在 $S$ 内的，高维前缀和扫一遍就做完了。复杂度 $O(k(n\log (n+m)+2^k))$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#include <queue>
#define int long long
using namespace std;

int n,m,k;
int a[18];
int lim[18];
int f[200005];
int h[200005];
bool vis[300005];
int dis[18][300005];
vector <pair <int,int>> g[300005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline void dij(int S,int dis[]){
	for(int i=1;i<=n;i++) dis[i]=1e18,vis[i]=0;
	dis[S]=0;
	priority_queue <pair <int,int>> q;
	q.push({0,S});
	while(!q.empty()){
		int u=q.top().second;
		q.pop();
		if(vis[u]) continue;
		vis[u]=1;
		for(auto tmp:g[u]){
			int v=tmp.first,w=tmp.second;
			if(dis[v]>dis[u]+w){
				dis[v]=dis[u]+w;
				q.push({-dis[v],v});
			}
		}
	}
	return ;
}

inline bool check(int mid){
	memset(f,0,sizeof(f));
	for(int i=1;i<=n;i++){
		int x=0;
		for(int j=1;j<=k;j++)
			if(dis[j][i]<=mid) x|=1<<(j-1);
		if(!x) return 0;
		f[x]++;
	}
	for(int j=0;j<k;j++)
		for(int i=0;i<(1<<k);i++)
			if(i&(1<<j)) f[i]+=f[i^(1<<j)];
	for(int s=1;s<(1<<k);s++) if(h[s]<f[s]) return 0;
	return 1;
}

signed main(){
	in(n),in(m),in(k);
	for(int i=1;i<=m;i++){
		int u,v,w;
		in(u),in(v),in(w);
		g[u].push_back({v,w});
		g[v].push_back({u,w});
	}
	for(int i=1;i<=k;i++) in(a[i]),in(lim[i]);
	for(int i=1;i<=k;i++) dij(a[i],dis[i]);
	for(int i=1;i<=n;i++) vis[i]=0;
	for(int i=1;i<=k;i++) vis[a[i]]=1;
	for(int s=1;s<(1<<k);s++){
		int ss=0;
		for(int i=1;i<=k;i++) if(s&(1<<(i-1))) ss+=lim[i];
		h[s]=ss;
	}
	int l=0,r=1e14,mid,ans=0;
	while(l<=r){
		mid=(l+r)>>1;
		if(check(mid)) ans=mid,r=mid-1;
		else l=mid+1;
	}
	printf("%lld\n",ans);

	return 0;
}
```
