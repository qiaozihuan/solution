考虑每次分解物质时，选其中一种用于继续分解（称作“目标物质”），而另一种用于换取尽量多的铅（称作“额外物质”）。在这个方法下，我们发现可分解出无限铅的情况，一定为某种物质能不断生成自己，且在此过程中的额外物质可以生成出铅。即我们可以重复无限次生成自己的操作，并能够在这一过程中得到铅。如此重复无数次以后就能得到无限的铅了。当然，这还要求我们一开始有或者能生成出至少一个这种物质才行。这里我们可以做一遍可达性 bfs ，判断从已有的物质出发能获取到哪些元素。（这里只需要求出每个点可达或不可达即可，所以每个点只会被遍历一次，所以时间复杂度为为线性的）

排除了无限的情况后情况后，剩下的物质分成两类：
-	可以生成自己，但无法在此过程中生成额外铅。
-	其他。

考虑转化成图论问题。不妨将 $N$ 种物质视作 $N$ 个点，把刚刚的生成过程当做边，边的起点是当前物质，终点是上面提到的目标物质，额外物质能生成多少铅为边权。此时，对于第一种情况的物质对应的点，它们形成了环，却在这个环上并不能产生贡献，虽然不能为我们提供无限的铅，但是却有一个性质：**这个环上的点**一定都能相互到达（即它们对应的物质可以互相转换）！所以我们就可以将它们缩成一个点，之后这个图就变成了一个 DAG。

考虑在这个 DAG 上求出每个点（即其对应的元素）能生成多少铅。这个简单，直接建立反图，一层层计算最大能生成的铅量即可。这里我的方法是遍历当前层，然后用前面层的点来更新自己。

为什么一定能一层层遍历完？我不是还有一个额外物质的边权吗？这里是一个理解的**重难点**！这里详细展开叙述：对于一个点 $a$ ，它能生成的物质是 $b$，和 $c$。那么此时，$a$ 就会有 **$2$** 条出边：
-	一条指向 $a$，边权为 $b$ 能生成的铅量。
-	一条指向 $b$，边权为 $a$ 能生成的铅量。

现在，如果我计算到 $a$ 的时候，$b$ 和 $c$ 中，如果有任何一个还没有被计算完成的话，那么就说明 $b$ 和 $c$ 应当是与 $a$ 同一层或者在 $a$ 的后面的。但是这就变成了 $a$ 的更新会依赖于层数比它后的点。但是这种情况不可能，也就是说在拓扑图中如果出现了这种情况，要么我的图的形态会变，要么我会把 $a$ 和 $b$ 缩成一个点！所以就说明了此时一定能一层层往后推了。

最后用**每个物质的个数**乘上**单个这种物质能生成的铅的数量**，再累加起来即可。

另外一个点，就是在累加的过程中会爆 long long，所以需要手写大数运算。

可能写得不太好，因为调过好几个 bug，请见谅。

```cpp
#include <bits/stdc++.h>
using namespace std ;
namespace LIXUEAN{
	typedef long long ll ;
	typedef pair<ll,ll> PIR ;
	#define For(i,s,t)  for(ll i = s;i <= t;++ i)
	#define RFor(i,s,t) for(ll i = s;i >= t;-- i)
	const ll T = 5 + 5,N = 1e5 + 5,G = 1e9 + 5,mod = 1e9 + 7,MAX_BIT = 1e5 / 3 / 17 + 5 ;
	const ll base = 1e18 ;
	ll t,n,g[N],r1[N],r2[N],maxx[N] ;
	vector<ll> reach[N],tmp_nxt[N],topo_nxt[N],pnt[N] ;
	vector<PIR> nxt[N] ;
	bool can[N] ;
	ll dfn[N],low[N],cnt,id[N],scc,siz[N] ;
	bool in_stack[N],forever[N],can_get[N] ;
	stack<ll> st ;
	void tarjan(ll p,bool first_step){
		dfn[p] = low[p] = ++ cnt,st.push(p),in_stack[p] = true ;
		if(first_step)for(auto it : nxt[p]){
				ll to = it.first ;
				if(!dfn[to])tarjan(to,first_step),low[p] = min(low[p],low[to]) ;
				else if(in_stack[to])low[p] = min(low[p],dfn[to]) ;
			}
		else for(auto it : tmp_nxt[p])
			if(!dfn[it])tarjan(it,first_step),low[p] = min(low[p],low[it]) ;
			else if(in_stack[it])low[p] = min(low[p],dfn[it]) ;
		if(dfn[p] == low[p]){
			++ scc ;
			while(st.top() != p){
				ll tmp = st.top() ; st.pop() ;
				id[tmp] = scc,++ siz[scc],pnt[scc].push_back(tmp),in_stack[tmp] = false ;
			}
			st.pop(),id[p] = scc,++ siz[scc],pnt[scc].push_back(p),in_stack[p] = false ;
		}
		return ;
	}
	void bfs_reach_or_get(){
		memset(can,0,sizeof(can)) ;
		queue<ll> q ;
		q.push(1),can[1] = true ;
		while(!q.empty()){
			ll p = q.front() ; q.pop() ;
			for(auto it : reach[p])
				if(!can[it])q.push(it),can[it] = true ;
		}
		
		memset(can_get,0,sizeof(can_get)) ;
		For(i,1,n)if(g[i] > 0)
			can_get[i] = true,q.push(i) ;
		while(!q.empty()){
			ll p = q.front() ; q.pop() ;
			for(auto it : nxt[p])
				if(!can_get[it.first])q.push(it.first),can_get[it.first] = true ;
		}
		return ;
	}
	ll du[N],tsum[MAX_BIT],tmax[N] ;
	vector<ll> exat[N] ;
	void topo(){
		memset(maxx,0,sizeof(maxx)) ;
		memset(du,0,sizeof(du)) ;
		For(i,1,n)vector<ll>().swap(exat[i]) ;
		For(i,1,n)for(auto it : topo_nxt[i])
			++ du[it] ;
		queue<ll> q ;
		q.push(id[1]),maxx[id[1]] = 1 ;
		exat[id[1]].push_back(1) ;
		while(!q.empty()){
			ll p = q.front() ; q.pop() ;
			for(auto it : topo_nxt[p])
				if((-- du[it]) == 0){
					memset(tmax,0,sizeof(tmax)) ;
					ll tsiz = 0 ;
					for(auto it2 : pnt[it]){
						ll aid = id[r1[it2]],bid = id[r2[it2]] ;
						ll siz = max(exat[aid].size(),exat[bid].size()) ;
						ll more = 0 ;
						For(i,0,siz - 1){
							tsum[i] = (i < exat[aid].size() ? exat[aid][i] : 0) + 
									  (i < exat[bid].size() ? exat[bid][i] : 0) +
									  more ;
							if(tsum[i] >= base)more = 1,tsum[i] -= base ;
							else more = 0 ;
						}
						if(more)tsum[siz ++] = 1 ;
						bool bigger = bool(siz > tsiz) ;
						if(siz == tsiz){
							RFor(i,siz - 1,0)
								if(tsum[i] > tmax[i])
									{ bigger = true ; break ; }
						}
						if(bigger)tsiz = siz,memcpy(tmax,tsum,siz * sizeof(ll)) ;
					}
					//这个爆longlong的问题也要考虑一下 
					maxx[it] = 0 ;
					RFor(i,tsiz - 1,0)
						maxx[it] = (maxx[it] * (base % mod) % mod + tmax[i]) % mod ;
					exat[it].resize(tsiz) ;
					memcpy(&exat[it][0],tmax,sizeof(ll) * tsiz) ;
					q.push(it) ;
				}
		}
		return ;
	}
	int Main(){
		ios::sync_with_stdio(0),cin.tie(0),cout.tie(0) ;
		cin >> t ;
		For(group,1,t){
			cin >> n ;
			For(i,1,n)vector<PIR>().swap(nxt[i]),vector<ll>().swap(reach[i]) ;
			For(i,1,n){
				cin >> r1[i] >> r2[i] ;
				reach[r1[i]].push_back(i) ;
				reach[r2[i]].push_back(i) ;
				nxt[i].push_back({r1[i],r2[i]}) ;
				nxt[i].push_back({r2[i],r1[i]}) ;
			}
			For(i,1,n)cin >> g[i] ;
			bfs_reach_or_get() ;
			
			cnt = scc = 0,memset(dfn,0,sizeof(dfn)) ;
			memset(low,0,sizeof(low)),memset(id,0,sizeof(id)) ;
			memset(in_stack,0,sizeof(in_stack)),memset(siz,0,sizeof(siz)) ;
			For(i,1,n)vector<ll>().swap(pnt[i]) ;
			For(i,1,n)if(!dfn[i])
				tarjan(i,true) ;
			memset(forever,0,sizeof(forever)) ;
			For(i,1,n)for(auto it : nxt[i])
				if(can[it.second] && id[it.first] == id[i])
					forever[id[i]] = true ;
			bool pd = false ;
			For(i,1,scc)if(forever[i]){
				for(auto it : pnt[i])
					if(can_get[it]){ pd = true ; break ; }
				if(pd)break ;
			} 
			if(pd){ cout << "Case #" << group <<  ": UNBOUNDED\n" ; continue ; }
			For(i,1,n)vector<ll>().swap(tmp_nxt[i]) ;
			For(i,1,n)for(auto it : nxt[i]){
				ll to1 = it.first,to2 = it.second ;
				if(can[i] && can[to1])
					tmp_nxt[to1].push_back(i) ;
				if(can[i] && can[to2])
					tmp_nxt[to2].push_back(i) ;
			}
			cnt = scc = 0,memset(dfn,0,sizeof(dfn)) ;
			memset(low,0,sizeof(low)),memset(id,0,sizeof(id)) ;
			memset(in_stack,0,sizeof(in_stack)),memset(siz,0,sizeof(siz)) ;
			For(i,1,n)vector<ll>().swap(pnt[i]) ;
			For(i,1,n)if(can[i] && !dfn[i])
				tarjan(i,false) ;
			For(i,1,n)vector<ll>().swap(topo_nxt[i]) ;
			For(i,1,n)if(can[i])
				for(auto it : tmp_nxt[i])
					if(id[i] != id[it])
						topo_nxt[id[i]].push_back(id[it]) ;
			topo() ;
			ll ans = 0 ;
			For(i,1,scc)for(auto it : pnt[i])
				ans = (ans + maxx[i] * g[it]) % mod ;
			cout << "Case #" << group <<  ": " << ans << "\n" ;
		}
		return 0 ;
	}
} ;
int main(){
	LIXUEAN::Main() ;
	return 0 ;
}

```
