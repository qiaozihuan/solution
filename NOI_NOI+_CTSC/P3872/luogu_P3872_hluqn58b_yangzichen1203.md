最大权闭合子图。

对于每一个收益，从源点向它连容量为收益的边；对于每一个损失，从它向汇点连容量为损失的边。

对于一个选 $x$ 不选 $y$ 的损失，刻画成初始损失，如果同时选 $x,y$ 或不选 $x$ 获得收益。即从源点向 $x$ 连容量为损失的边，从源点向表示同时选 $x,y$ 的虚点连容量为损失的边，虚点向 $x,y$ 连容量无穷大的边。

最后跑最小割即可。


:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;i++)
#define dFor(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
class Dinic{
	private:
		struct Edge{
			int to,rev;
			long long cap;
		};
		int n;
		vector<vector<Edge>> g;
		vector<int> dis,it;
		bool bfs(int s,int t){
			fill(dis.begin(),dis.end(),0);
			queue<int> q;
			dis[s]=1;
			q.push(s);
			while(!q.empty()){
				int u=q.front();
				q.pop();
				for(auto &e:g[u]){
					if(!dis[e.to]&&e.cap>0){
						dis[e.to]=dis[u]+1;
						q.push(e.to);
					}
				}
			}
			return dis[t]!=0;
		}
		long long dfs(int u,int t,long long f){
			if(u==t) return f;
			for(int &i=it[u];i<(int)g[u].size();i++){
				Edge &e=g[u][i];
				if(e.cap<=0) continue;
				if(dis[e.to]!=dis[u]+1) continue;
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
			dis.assign(n+1,{});
			it.assign(n+1,{});
		}
		void add(int u,int v,long long w){
			int szu=g[u].size(),szv=g[v].size();
			g[u].push_back({v,szv,w});
			g[v].push_back({u,szu,0});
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
#define MAXN 105
int n,m,t[MAXN];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	Dinic dinic(n+m+2);
	int S=n+m+1,T=n+m+2;
	int sum=0;
	For(i,1,n){
		int v;
		cin>>v;
		if(v>=0){
			sum+=v;
			dinic.add(S,i,v);
		}else{
			dinic.add(i,T,-v);
		}
	}
	const int inf=(1<<30);
	For(i,1,m){
		int x,y,v;
		cin>>x>>y>>v;
		t[x]+=v;
		dinic.add(S,i+n,v);
		dinic.add(i+n,x,inf);
		dinic.add(i+n,y,inf);
	}
	For(i,1,n){
		dinic.add(i,T,t[i]);
		sum+=t[i];
	}
	cout<<sum-dinic.maxflow(S,T)<<endl;
	return 0;
}
```
:::
