注意到边 $(a,b)$ 和删掉 $(a,b)$ 后的最短路 $path(a,b)$ 构成一个环，把删掉的两条边补上后，得到的是两个环。

容易发现第一问答案是找最小的两个环长度之和 $-2$。首先这肯定是下界，然后在这两个环上分别找到一条不在另一个环上的边，取这两条边即可取到下界。

接下来考虑怎么求第二问。

枚举两条边后，我们相当于要判断删掉这两条边 $(a,b),(c,d)$ 之后的 $dis(a,b)$ 和 $dis(c,d)$ 之和是否等于第一问答案。

只考虑一半：固定一条边 $(a,b)$，对每条边 $(c,d)$ 判断在 $(a,b)$ 已经删掉的情况下，再删掉 $(c,d)$ 会不会让 $a,b$ 之间的最短路变长。

注意到我们并不需要真的求出所有 $dis(a,b)$，只需要判断对于每条边 $(c,d)$，删去 $(c,d)$ 后会不会使得 $dis(a,b)$ 增加。

注意到删掉边 $(c,d)$ 后不应该让 $dis(a,b)$ 增大，否则这一组解一定取不到最小值。

我们先对每条边求出 $dis(a,b)$ 表示删除 $(a,b)$ 后两点的最短路长度。枚举两条边 $(a,b),(c,d)$ 后，我们相当于判断：

- $dis(a,b)+dis(c,d)=ans$；
- 删除 $(c,d)$ 不影响 $dis(a,b)$；
- 删除 $(a,b)$ 不影响 $dis(c,d)$。

如何判断删除 $(c,d)$ 是否影响 $dis(a,b)$？可以先分别以 $a,b$ 为起点跑一次 bfs 分层，把所有在最短路上的点找出来。我们仅保留在最短路上的边，即连接相邻两层的边。我们相当于判定每条边是否是这个图上的桥，这个是简单的：如果某两层之间只有一条边，那么它就是桥。

枚举每条边，然后跑两次 bfs 分层后对每条边判断一下即可，复杂度 $O(m^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5010;
int n,m,eu[N],ev[N],ew[N];
vector<int> g[N];
int d1[N],d2[N],vis[N],col[N];
bool mp[N][N];
void solve(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=m;i++){
		scanf("%d%d",&eu[i],&ev[i]);
	}
	for(int i=1;i<=m;i++){
		for(int u=1;u<=n;u++)g[u].clear();
		for(int j=1;j<=m;j++)if(i!=j){
			g[eu[j]].push_back(ev[j]);
			g[ev[j]].push_back(eu[j]);
		}
		queue<int> q;
		while(!q.empty())q.pop();
		for(int u=1;u<=n;u++)d1[u]=N;
		d1[eu[i]]=0;
		q.push(eu[i]);
		while(!q.empty()){
			int u=q.front();q.pop();
			for(int v:g[u])if(d1[v]==N){
				d1[v]=d1[u]+1;
				q.push(v);
			}
		}
		for(int u=1;u<=n;u++)d2[u]=N;
		d2[ev[i]]=0;
		q.push(ev[i]);
		while(!q.empty()){
			int u=q.front();q.pop();
			for(int v:g[u])if(d2[v]==N){
				d2[v]=d2[u]+1;
				q.push(v);
			}
		}
		for(int j=0;j<=n;j++)vis[j]=0;
		for(int u=1;u<=n;u++){
			if(d1[u]+d2[u]==d1[ev[i]])vis[d1[u]]++;
		}
		for(int u=1;u<=n;u++){
			if(d1[u]+d2[u]==d1[ev[i]]&&vis[d1[u]]==1)col[u]=1;
			else col[u]=0;
		}
		for(int j=1;j<=m;j++)if(i!=j){
			if(col[eu[j]]&&col[ev[j]])mp[i][j]=0;
			else mp[i][j]=1;
		}
		ew[i]=d1[ev[i]];
	}
	int ans1=N*N,ans2=0;
	for(int i=1;i<m;i++)for(int j=i+1;j<=m;j++)if(mp[i][j]&&mp[j][i]){
		int sum=ew[i]+ew[j];
		if(sum<ans1)ans1=sum,ans2=0;
		if(sum==ans1)++ans2;
	}
	printf("%d %d\n",ans1,ans2);
}

signed main(){
	int T=1;
	scanf("%d",&T);
	for(;T--;)solve();
}
```

@[310802] mp 判定仅检查候选边两端是否处于唯一最短路层，没有确认该边属于最短路 DAG 的相邻层转移。跳层边会被误判为删除后影响当前最短路，导致答案/计数错误。

回复：因为分层图是根据最短路建立的，所以对于每条边 $(u,v)$，一定有 $|d_u-d_v|\le 1$，因此节点 $u,v$，要么在同一层，要么在相邻两层；对于同一层的情况，我本身已要求所属层只有唯一点，因此不会误判。
