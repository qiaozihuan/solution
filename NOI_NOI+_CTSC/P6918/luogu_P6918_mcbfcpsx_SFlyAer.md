主播差点不会写决策单调性。

首先预处理出每一个点从 $b+1$ 到它和从它到 $b+1$ 的距离，设和为 $dis_i$。我们发现如果 $i$ 被分到了一个大小为 $x$ 的组，$dis_i$ 就会贡献 $x-1$ 次。

如果我们已经确定了分成的组的大小，显然我们把 $dis_i$ 大的放到个数小的组里面更优。因此，有一个结论就是同一个组里面，都是 $dis_i$ 排序后连续的一段。这样我们把 $dis_i$ 从小到大排序，设 $sum_i$ 为 $dis_i$ 的前缀和，就可以有 dp：$dp_{i,j}$ 表示前 $i$ 个分了 $j$ 组了。转移是枚举组的大小，$dp_{i,j}=\min (dp_{k,j-1}+(i-k-1)\times (sum_i-sum_k)))$。可以 $\mathcal{O}(n^3)$ 暴力转移。

状态不能优化了，我们考虑优化转移。我们考虑：

假设 $dp_{i,j+1}$ 是从 $dp_{k,j}$ 转移过来的，比从 $dp_{k-1,j}$ 转移过来优。那么 $dp_{i+1,j}$ 的转移是不是 $dp_{k,j-1}$ 更优？我们计算 $(dp_{k,j}+(i-k)\times (s_{i+1}-s_k))-(dp_{k,j}+(i-k-1)\times(s_i-s_k))$ 和 $(dp_{k-1,j}+(i-k+1)\times (s_{i+1}-s_{k-1}))-(dp_{k-1,j}+(i-k)\times(s_{i}-s_{k-1}))$，发现前者是 $s_i-s_k+i-k$，后者是 $s_i-s_{k-1}+i-k+1$，显然前者小于后者。因此从 $dp_{k,j}$ 转移更优。

这样，就有决策单调性了。复杂度 $\mathcal{O}(n^2\log n)$。

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;

const int N = 5e3+3;

int n,b,s,r;
vector<pair<int,int> > g[N],_g[N];
int dis[N],vis[N],id[N],_dis[N];
ll sum[N],f[N],ff[N];

bool cmp(int x,int y){
	return dis[x]+_dis[x]<dis[y]+_dis[y];
}

void sol(int l,int r,int L,int R){
	if (r-l+1<=5 || R-L+1<=5){
		for (int i=L; i<=R; i++){
			ff[i]=1e18;
			for (int j=l; j<=min(i-1,r); j++){
				ff[i]=min(ff[i],f[j]+1ll*(i-j-1)*(sum[i]-sum[j]));
			}
		}
		return;
	}
	int mid=L+R>>1;
	ff[mid]=1e18;
	int pos=-1;
	for (int i=l; i<=r && i<mid; i++){
		if (ff[mid]>f[i]+1ll*(mid-i-1)*(sum[mid]-sum[i])){
			ff[mid]=f[i]+1ll*(mid-i-1)*(sum[mid]-sum[i]);
			pos=i;
		}
	}
	sol(l,pos,L,mid-1);
	sol(pos,r,mid+1,R);
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);

	cin>>n>>b>>s>>r;
	bool fl=1;
	for (int i=1; i<=r; i++){
		int u,v,w;
		cin>>u>>v>>w;
		fl&=(w==0);
		g[v].push_back({u,w});
		_g[u].push_back({v,w});
	}
	memset(dis,0x3f,sizeof dis);
	dis[b+1]=0;
	priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>> q;
	q.push({dis[b+1],b+1});
	while (!q.empty()){
		int u=q.top().second;
		q.pop();
		if (vis[u]){
			continue;
		}
		vis[u]=1;
		for (auto p : g[u]){
			int v=p.first,w=p.second;
			if (dis[v]>dis[u]+w){
				dis[v]=dis[u]+w;
				q.push({dis[v],v});
			}
		}
	}
	memset(vis,0,sizeof vis);
	memset(_dis,0x3f,sizeof _dis);
	_dis[b+1]=0;
	q.push({_dis[b+1],b+1});
	while (!q.empty()){
		int u=q.top().second;
		q.pop();
		if (vis[u]){
			continue;
		}
		vis[u]=1;
		for (auto p : _g[u]){
			int v=p.first,w=p.second;
			if (_dis[v]>_dis[u]+w){
				_dis[v]=_dis[u]+w;
				q.push({_dis[v],v});
			}
		}
	}
	for (int i=1; i<=b; i++){
		id[i]=i;
	}
	sort(id+1,id+1+b,cmp);
	for (int i=1; i<=b; i++){
		sum[i]=sum[i-1]+dis[id[i]]+_dis[id[i]];
	}
	memset(f,0x3f,sizeof f);
	f[0]=0;
	for (int i=1; i<=s; i++){
		sol(0,b,1,b);
		for (int j=0; j<=b; j++){
			f[j]=ff[j];
		}
	}
	cout<<f[b]<<"\n";
	return 0;
}
```
