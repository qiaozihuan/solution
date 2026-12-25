网络流好题。

首先发现这个问题是最小割，考虑如何建图。

我们首先把 $(x,y,z)$ 换成 $(x-z,y-z)$，来保证坐标的唯一性，由于节点的点权这一信息不好刻画，所以我们考虑拆点，把节点 $i$ 拆成入点 $2i-1$ 和出点 $2i$，中间建一条容量为点权的边。

如图，我们把不能有 $0/1/2$ 相邻这一条件转化为一条链：

![](https://cdn.luogu.com.cn/upload/image_hosting/919ba2t5.png)

这么建图的原因是限制 $a$ 对顺序无要求，限制 $b$ 要求 $0$ 在中间。

找点用 map 或 unordered_map 即可，我用了 unordered_map 来减小常数，不过要写一个 pair 的哈希函数。

因为一个点的度最多为 $6$，所以一共有 $O(n)$ 条边，又因为这么建图的深度很小，所以在很少的轮数内就能跑完。

时间复杂度：$O(\text{能过})$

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
			const long long inf=1e18;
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
#define MAXN 50005
struct PairHash {
    size_t operator()(const pair<int,int>&p) const noexcept {
        return (uint64_t)(uint32_t)p.first * 1315423911u ^ (uint32_t)p.second;
    }
};
int n;
unordered_map<pair<int,int>,long long,PairHash> w,id;
int col(pair<int,int> p){
	return ((p.first+p.second)%3+3)%3;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	long long sum=0;
	For(i,1,n){
		int x,y,z,c;
		cin>>x>>y>>z>>c;
		int u=x-z,v=y-z;
		int s=col({u,v});
		long long val=1ll*c*(s==0?11:10);
		w[{u,v}]+=val;
		sum+=val;
	}
	vector<pair<int,int>> pos;
	pos.reserve(w.size());
	int cnt=0;
	for(auto &p:w){
		id[p.first]=++cnt;
		pos.push_back(p.first);
	}
	int S=cnt*2+1,T=cnt*2+2;
	Dinic dinic(cnt*2+2);
	const long long inf=1e18;
	For(i,1,cnt){
		auto [u,v]=pos[i-1];
		long long val=w[{u,v}];
		int c=col({u,v});
		dinic.add(i*2-1,i*2,val);
		if(c==1) dinic.add(S,i*2-1,inf);
		if(c==2) dinic.add(i*2,T,inf);
	}
	const int fx[6]={1,0,-1,0,-1,1};
	const int fy[6]={0,-1,0,1,-1,1};
	For(i,1,cnt){
		auto [u,v]=pos[i-1];
		int ci=col({u,v});
		For(k,0,5){
			pair<int,int> p={u+fx[k],v+fy[k]};
			auto it=id.find(p);
			if(it==id.end()) continue;
			int j=it->second;
			int cj=col(p);
			if((ci==1&&cj==0)||(ci==0&&cj==2)){
				dinic.add(i*2,j*2-1,inf);
			}
		}
	}
	cout<<fixed<<setprecision(1);
	cout<<(sum-dinic.maxflow(S,T))/10.0<<'\n';
	return 0;
}
```
:::
