由于不存在长度为无限的路径，所以不难发现这是一个 DAG。

然后第一问是最长路，直接拓扑排序时 dp 就可以了。

第二问要找字典序最小的最长路，所以考虑怎么比较字典序的问题，比较字典序时一般使用的工具是二分哈希，即二分最长公共前缀并且用哈希来判定，这里同理，我们考虑倍增出每一个点的前驱节点，然后记录一个到目前这个节点为止的哈希值，那么就可以快速地求出一段路径的哈希值，因为预处理的是倍增出数组，所以直接在倍增数组上跳最长公共前缀即可。

```cpp
#include<bits/stdc++.h>
#define int unsigned long long
//#define lowbit(x) (x&(-x))
using namespace std;
const int maxn = 5e5+114;
const int base = 1145141;
int fa[maxn][25];
int val[maxn],d[maxn],Hash[maxn];
int _pow[maxn];
int lst_E[maxn];
int Out[maxn];
vector<int> edge[maxn],fedge[maxn];
int n,m;
map<int,int> w[maxn];
void topo(){
	queue<int> q;
	for(int i=1;i<=n;i++){
		if(Out[i]==0){
			q.push(i);
		}
	}
	while(q.size()>0){
		int u=q.front();
		q.pop();
		for(int v:fedge[u]){
			Out[v]--;
			if(Out[v]==0){
				vector<int> L;
				int mx=0;
				for(int lst:edge[v]){
					if(d[lst]>mx){
						L.clear();
						mx=d[lst];
						L.push_back(lst);
					}
					else if(d[lst]==mx) L.push_back(lst);
				}
				d[v]=mx+1;
				int mi=L.back();
				L.pop_back();
				for(int lst:L){
					if(w[v][lst]!=w[v][mi]){
						if(w[v][lst]<w[v][mi]) mi=lst;
						else continue;
					}
					int U=mi,V=lst;
					for(long long i=23;i>=0;i--){
						if((Hash[mi]-Hash[fa[U][i]])==(Hash[lst]-Hash[fa[V][i]])){
							U=fa[U][i];
							V=fa[V][i];
						}
					}
					if(lst_E[U]>lst_E[V]){
						mi=lst;
					}
				}
				fa[v][0]=mi;
				for(int i=1;i<=23;i++){
					fa[v][i]=fa[fa[v][i-1]][i-1];
				}
				Hash[v]=(Hash[mi]+w[mi][v]*_pow[d[v]]);
				val[v]=val[mi]+w[mi][v];
				lst_E[v]=w[mi][v];
				q.push(v);
			}
		}
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	_pow[0]=1;
	for(int i=1;i<=m;i++) _pow[i]=_pow[i-1]*base;
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v>>w[u][v];
		w[v][u]=w[u][v];
		Out[u]++;
		edge[u].push_back(v);
		fedge[v].push_back(u);
	}
	topo();
	for(int i=1;i<=n;i++) cout<<d[i]<<' '<<val[i]<<'\n';
	return 0;
}

```
