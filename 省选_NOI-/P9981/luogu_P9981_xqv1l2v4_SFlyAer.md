首先，最长的路径长度非常好求（直接 topo sort）。要确保字典序最小，就要确定

- 第一个边的权值是可能中的最小的。

- 满足第一个条件后，所有路径当中去掉第一个边，字典序最小的。

发现解决最长路径为 $d$ 的问题，转化成了如果能求出为 $d-1$ 的所有点的最小字典序的 rank，就可以了。其次发现，topo sort 的时候一定是 $d-1$ 在 $d$ 前面。所以可以在出现 $d$ 之前就预处理好 $d-1$ 的 rank。

因此就做完了。具体看代码。$\mathcal{O}(N\log N)$。


```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;

const int N = 4e5+5;
const int inf = 2e9;

int n,m,dis[N],in[N],rnk[N];
ll sum[N];
vector<pair<int,int> > g[N],rg[N]; 
pair<ll,ll> ans[N];

struct node {
	int vl,rk,id;
	bool operator < (const node &b) const {
		return vl!=b.vl?vl<b.vl:rk<b.rk;
	}
};

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);

	cin>>n>>m;
	for (int i=1; i<=m; i++){
		int a,b,l;
		cin>>a>>b>>l;
		in[a]++;
		rg[a].push_back({b,l});
		g[b].push_back({a,l});
	}
	memset(dis,-1,sizeof dis);
	int cur=0;
	queue<int> q;
	vector<node> v;
	for (int i=1; i<=n; i++){
		if (!in[i]){
			dis[i]=0;
			q.push(i);
		}
	}
	while (!q.empty()){
		int x=q.front();
		q.pop();
		if (cur!=dis[x]){
			sort(v.begin(),v.end());
			for (int i=0; i<v.size(); i++){
				rnk[v[i].id]=i;
			}
			v.clear();
			cur=dis[x];
		}
		node it={inf,inf,x};
		ll mx=0,psum=0;
		for (auto p : rg[x]){
			int y=p.first,l=p.second;
			node itt={l,rnk[y],x};
			if (itt<it&&mx==dis[y]+1 || mx<dis[y]+1){
				psum=sum[y]+l;
				mx=dis[y]+1;
				it=itt;
			}
		}
		ans[x]={mx,psum};
		sum[x]=psum;
		v.push_back(it);
		for (auto p : g[x]){
			int y=p.first,l=p.second;
			in[y]--;
			if (!in[y]){
				dis[y]=dis[x]+1;
				q.push(y);
			}
		}
	}
	for (int i=1; i<=n; i++){
		cout<<ans[i].first<<" "<<ans[i].second<<"\n";
	}
	return 0;
}
```
