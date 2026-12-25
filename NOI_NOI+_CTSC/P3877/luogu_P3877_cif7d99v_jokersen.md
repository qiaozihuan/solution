考虑将所有空位黑白染色，由于每一次移动都会变色，因此若黑白格数不一样一定无解。

将一个格子走到另一个格子或从它走来看作连边。

可以发现，除去上面的情况外有解的情况等价于存在每个空位的度数都为 $2$ 的连边方案：

必要性：

>由于要形成环路且每个点只能经过一次，因此每个点只能一进一出。

充分性：

>由于每个点都有度数说明被走过，不满足条件只能是不在环中。
>
>假设点 $x$ 不满足条件，那么考察它相连的一个点 $p$。由于它们相连且 $x$ 不满足条件，因此 $p$ 也不满足条件。
>
>继续考察与 $p$ 相连且不为 $x$ 的点 $q$，由于度数为 $2$ 这一定能做到。与上面同理可知 $q$ 也不满足条件。
>
>考察 $q$ 的相邻点，若相邻的点和没有和前面的点不同的了则构成环，产生了矛盾。若还有则可以继续考虑，由于总点数有限故总会产生矛盾。

考虑网络流。

源点向所有黑点连流量为 $2$ 的边，所有白点向汇点连流量为 $2$ 的边，表示度数为 $2$ 的限制。

所有黑点向相邻的白点连流量为 $1$ 的边，表示它们连边。跑最大流判断是否为白点数的两倍即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace Network{
	constexpr int N=905;
	struct edge{int x,w,id;};
	int n,S,T,gap[N],dep[N];
	int maxflow;vector<edge>s[N];
	vector<edge>::iterator cur[N];
    void clear(){
		for(int i=1;i<=n;i++)
			s[i].clear();n=0;
	}
	void add(int u,int v,int w){
		n=max({n,u,v});
		int id1=s[u].size();
		int id2=s[v].size();
		s[u].push_back({v,w,id2});
		s[v].push_back({u,0,id1});
	}
	void bfs(){
		queue<int>q;q.emplace(T);
		memset(gap,0,sizeof gap);
		memset(dep,-1,sizeof dep);
		for(gap[dep[T]=0]=1;!q.empty();){
			int x=q.front();q.pop();
			for(auto p:s[x]) if(!~dep[p.x])
				q.push(p.x),gap[dep[p.x]=dep[x]+1]++;
		}
	}
	int dfs(int x,int flow){
		if(x==T) return
			maxflow+=flow,flow;
		int res=0;
		for(auto &it=cur[x];it!=s[x].end();it++){
			auto &p=*it;if(p.w&&dep[p.x]+1==dep[x]){
				int t=dfs(p.x,min(flow-res,p.w));
				p.w-=t,s[p.x][p.id].w+=t,res+=t;
				if(res==flow) return res;
			}
		}gap[dep[x]]--,gap[++dep[x]]++;
		if(!gap[dep[x]-1]) dep[S]=n;
		return res;
	}
	int ISAP(int st,int ed){
		for(S=st,T=ed,maxflow=0,bfs();dep[S]<n;dfs(S,INT_MAX))
			for(int i=1;i<=n;i++) cur[i]=s[i].begin();
		return maxflow;
	}
};using Network::add;
constexpr int N=35;
constexpr pair<int,int>d[]=
{{0,1},{0,-1},{1,0},{-1,0}};
int n,m,id[N][N];char a[N][N];
bool solve(){
	int idx,cnt[2];cnt[0]=cnt[1]=idx=0;
	Network::clear(),scanf("%d%d",&n,&m);
	auto check=[&](int x,int y){
		return x&&y&&x<=n&&y<=m&&a[x][y]^'#';
	};int S=++idx,T=++idx;
	for(int i=1;i<=n;i++){
		scanf("%s",a[i]+1);for(int j=1;j<=m;j++)
			if(a[i][j]^'#') id[i][j]=++idx,cnt[i+j&1]++;
	}if(cnt[0]^cnt[1]) return false;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++){
			if(a[i][j]^'.') continue;
			if(i+j&1){add(id[i][j],T,2);}
			else{
				add(S,id[i][j],2);
				for(auto [p,q]:d) if(check(i+p,j+q))
					add(id[i][j],id[i+p][j+q],1);
			}
		}
	return Network::ISAP(S,T)==cnt[0]+cnt[1];
}
int main(){
	int T;scanf("%d",&T);
	while(T--) puts(solve()?"YES":"NO");
	return 0;
}
```
