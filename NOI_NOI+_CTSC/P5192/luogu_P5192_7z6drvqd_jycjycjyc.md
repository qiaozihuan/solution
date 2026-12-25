板子题。

[板子题题解](https://www.luogu.com.cn/article/5yamaqi9)

然后这个题的构图思路是这样的：

我们考虑将源点和每个天连一个容量在 $[0,D]$ 之间的边，将每个天所对应的每个少女连上容量在 $[L,R]$ 之间的边，将每个少女与汇点连上一个容量在 $[G,+\infin]$ 的边，然后跑就行了。

因为考虑将汇点和天数连边，传过去的流量就是能够拍的照片数量，再将这些照片数量分给各个少女，再将少女所接收到的照片传给汇点，就可以了。

注意此时的 $m$ 并非边数，笔者因为这个东西调了 30 min。

code:
```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
using namespace std;
using namespace __gnu_cxx;
constexpr int N = 2e3+1,M = 2e5+1,inf = 0x3f3f3f3f3f3f3f3f;
int n,m,S,T,s,t,g[N],V[N],dist[N],now[N],ans = 0;
namespace Graph{
	int tot = 1,head[N],nxt[M<<1],to[M<<1],cap[M<<1];
	inline void connect_head(const int &u,const int &v,const int &w){
		nxt[++tot] = head[u];
		head[u] = tot;
		to[tot] = v;
		cap[tot] = w;
		nxt[++tot] = head[v];
		head[v] = tot;
		to[tot] = u;
		cap[tot] = 0;
	}
}using namespace Graph;
bool bfs(){
	queue<int>q;
	q.push(s);
	for(int i = 1;i<=n+m+4;++i){
		dist[i] = inf;
	}
	dist[s] = 0;
	now[s] = head[s];
	while(!q.empty()){
		int u = q.front();
		q.pop();
		for(int i = head[u];i;i = nxt[i]){
			int v = to[i];
			if(cap[i]>0&&dist[v] == inf){
				dist[v] = dist[u]+1;
				q.push(v);
				now[v] = head[v];
				if(v == t){
					return true;
				}
			}
		}
	}
	return false;
}
int dfs(const int &u,int flow){
	if(u == t){
		return flow;
	}
	int res = 0;
	for(int i = now[u];i&&flow>0;i = nxt[i]){
		int v = to[i];
		now[u] = i;
		if(cap[i]>0&&dist[v] == dist[u]+1){
			int k = dfs(v,min(flow,cap[i]));
			if(!k){
				dist[v] = inf;
			}
			cap[i]-=k;
			cap[i^1]+=k;
			res+=k;
			flow-=k;
		}
	}
	return res;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	while(cin >> n >> m){
		S = n+m+1,T = S+1;
		s = T+1,t = s+1;
		tot = 1;
		memset(head,0,sizeof(head));
		memset(nxt,0,sizeof(nxt));
		memset(to,0,sizeof(to));
		memset(cap,0,sizeof(cap));
		memset(V,0,sizeof(V));
		memset(now,0,sizeof(now));
		int cnt = 0;
		for(int i = 1;i<=m;++i){
			cin >> g[i];
			connect_head(n+i,T,inf-g[i]);
			V[T]+=g[i];
			V[n+i]-=g[i];
			++cnt;
		}
		for(int i = 1;i<=n;++i){
			int c,d;
			cin >> c >> d;
			connect_head(S,i,d);
			++cnt;
			for(int j = 1;j<=c;++j){
				int tt,l,r;
				cin >> tt >> l >> r;
				++tt;
				connect_head(i,n+tt,r-l);
				++cnt;
				V[i]-=l;
				V[n+tt]+=l;
			}
		}
		connect_head(T,S,inf);
		int sum = 0;
		for(int i = 1;i<=n+m+2;++i){
			if(V[i]>0){
				connect_head(s,i,V[i]);
				sum+=V[i];
			}else if(V[i]<0){
				connect_head(i,t,-V[i]);
			}
		}
		ans = 0;
		while(bfs()){
			ans+=dfs(s,inf);
		}
		if(ans<sum){
			cout << "-1\n\n";
			continue;
		}
		cnt = (cnt+1)<<1;
		ans = cap[cnt|1];
		s = S,t = T;
		cap[cnt] = 0,cap[cnt+1] = 0;
		int res = 0;
		while(bfs()){
			res+=dfs(s,inf);
		}
		cout << ans+res << "\n\n";
	}
	return 0;
}
```
