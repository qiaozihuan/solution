最大权闭合子图。

建图方式：对于一个花费 $A_i$，从源点 $S$ 向点 $i$ 连一条容量为 $A_i$ 的边；对于一个价值 $E_{i,j}$，从点 $i$ 向汇点 $T$ 连一条容量为 $E_{i,j}$ 的边，从点 $i$ 向点 $j$ 连一条容量为 $2E_{i,j}$ 的边。答案为 $\sum_{i=1}^n\sum_{j=1}^n E_{i,j}-maxflow$。

意义：割掉一条表示花费的边表示花费增多，割掉一条表示收益的边表示收益减少，求最大收益就是求最小割。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;i++)
#define dFor(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
class Dinic{
	private:
		struct Edge{
			int to;
			long long cap;
			int rev;
		};
		int n;
		vector<vector<Edge>> g;
		vector<int> level;
		vector<int> it;
		bool bfs(int s,int t){
			fill(level.begin(),level.end(),0);
			queue<int> q;
			level[s]=1;
			q.push(s);
			while(!q.empty()){
				int u=q.front();
				q.pop();
				for(auto &e:g[u]){
					if(!level[e.to]&&e.cap>0){
						level[e.to]=level[u]+1;
						q.push(e.to);
					}
				}
			}
			return level[t]!=0;
		}
		long long dfs(int u,int t,long long f){
			if(u==t) return f;
			for(int &i=it[u];i<(int)g[u].size();i++){
				Edge &e=g[u][i];
				if(e.cap<=0) continue;
				if(level[e.to]!=level[u]+1) continue;
				long long push=dfs(e.to,t,min(f,e.cap));
				if(push>0){
					e.cap-=push;
					g[e.to][e.rev].cap+=push;
					return push;
				}
			}
			return 0;
		}
	public:
		Dinic(int n=0):n(n){
			g.assign(n+1,{});
			level.assign(n+1,0);
			it.assign(n+1,0);
		}
		void add(int u,int v,long long w){
			int szu=g[u].size(),szv=g[v].size();
			g[u].push_back(Edge{v,w,szv});
			g[v].push_back(Edge{u,0,szu});
		}
		long long maxflow(int s,int t){
			const long long inf=(1ll<<60);
			long long flow=0;
			while(bfs(s,t)){
				fill(it.begin(),it.end(),0);
				while(1){
					long long push=dfs(s,t,inf);
					if(!push) break;
					flow+=push;
				}
			}
			return flow;
		}
};
#define MAXN 1005
int n;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	Dinic dinic(n+2);
	int S=n+1,T=n+2;
	For(i,1,n){
		long long w;
		cin>>w;
		dinic.add(S,i,w);
	}
	long long sum=0;
	For(i,1,n){
		For(j,1,n){
			long long v;
			cin>>v;
			sum+=v;
			dinic.add(i,T,v);
			dinic.add(i,j,v*2);
		}
	}
	cout<<sum-dinic.maxflow(S,T)<<'\n';
	return 0;
}
```
:::
