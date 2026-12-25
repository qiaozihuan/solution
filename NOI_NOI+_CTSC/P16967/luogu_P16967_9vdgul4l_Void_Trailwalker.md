称因为变异而产生的环（对应原图上的节点）为小环，原基环树上的环为大环。  
首先你现对新图边双缩点，对于一个边双，若其内部的边数等于点数，说明这是一个小环，对应原图上的一个节点。  
否则不满足这个条件的边双只有一个，且它一定是一个大环套多个小环的情况，我们把这张子图单独拿出来考虑。  
首先，我们称度数 $\ge3$ 的节点为关键点。  
当我们把非关键点全部删掉之后，显然会留一个环，这个环上每两个相邻节点属于原图上的一个点。  
判断也很简单，如果两个点有两种路径（不经过重复的边）可以互相到达，且不经过其它关键点（不算起点和终点），那么它们属于一个小环。  
这个可以通过 DFS 来实现。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e6 + 5;
int n , m , ans;
namespace SCC{
	int low[N] , dfn[N] , idx , s[N] , tp , sc;
	int cl[N] , siz[N] , cntdots[N];
    bool in_stack[N];
	vector<pair<int,int> > vec[N];
	vector<pair<int,int> > ed;
	void clear(){
		for(int i=1;i<=n;i++)low[i] = dfn[i] = cl[i] = in_stack[i] = 0 , vec[i].clear();
		for(int i=1;i<=sc;i++)siz[i] = cntdots[i] = 0;
		ed.clear();
		idx = tp = sc = 0;
	}
	void tarjan(int u , int lst){
        low[u] = dfn[u] = ++idx , s[++tp] = u , in_stack[u] = 1;
        for(auto v:vec[u]){
            if(v.second!=(lst^1)&&!dfn[v.first]){
                tarjan(v.first,v.second);
                low[u] = min(low[u],low[v.first]);
            }else if(v.second!=(lst^1)){
                low[u] = min(low[u],dfn[v.first]);
            }
        }
        if(dfn[u]==low[u]){
            ++sc;
            do{
                cl[s[tp]] = sc , in_stack[s[tp]] = 0;
            }while(s[tp--]!=u);
        }
    }
	int circleid;
	void init(){
		tarjan(1,0);
		for(auto edge:ed){
			int u = edge.first , v = edge.second;
			if(cl[u]==cl[v])siz[cl[u]]++;
        }
		for(int i=1;i<=n;i++)cntdots[cl[i]]++;
        circleid = 0;
		for(int i=1;i<=sc;i++)if(siz[i]!=cntdots[i])circleid = i;
	}
};
namespace circle{
	vector<int> vec[N];
	int d[N] , cntsc;
	bool in_circle[N];
	void clear(){
		for(int i=1;i<=n;i++)vec[i].clear() , d[i] = in_circle[i] = 0;
		cntsc = 0;
	}
	void init(){
		for(auto edge:SCC::ed){
			int u = edge.first , v = edge.second;
			if(SCC::cl[u]==SCC::cl[v]&&SCC::cl[u]==SCC::circleid)vec[u].push_back(v) , vec[v].push_back(u) , d[u]++ , d[v]++;
		}
		for(int i=1;i<=n;i++){
			if(SCC::cl[i]==SCC::circleid)in_circle[i] = 1 , SCC::cl[i] = 0;
            else if(SCC::cl[i]>SCC::circleid)SCC::cl[i]--;
		}
		cntsc = --SCC::sc;
	}
	void dfs(int u){
		SCC::cl[u] = cntsc;
		for(int v:vec[u]){
			if(SCC::cl[v]||(d[u]>2&&d[v]>2))continue;
			dfs(v);
		}
	}
	void solve(){
		init();
		for(int i=1;i<=n;i++){
			if(in_circle[i]&&!SCC::cl[i]){
				cntsc++ , dfs(i);
			}
		}
		ans = cntsc , SCC::sc = cntsc;
	}
};
vector<pair<int,int> > ansedge;
void solve(){
	cin >> n >> m;
	SCC::clear() , circle::clear();
	for(int i=1;i<=m;i++){
		int u , v;cin >> u >> v;
		SCC::vec[u].push_back({v,i<<1}) , SCC::vec[v].push_back({u,i<<1|1});
		SCC::ed.push_back({u,v});
	}
	SCC::init() , circle::solve();
	ansedge.clear();
	cout << ans << "\n";
	for(auto edge:SCC::ed){
		int u = edge.first , v = edge.second;
		if(SCC::cl[u]!=SCC::cl[v])ansedge.push_back({SCC::cl[u],SCC::cl[v]});
	}
	for(auto ed:ansedge)cout << ed.first << " " << ed.second << "\n";
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
	int T;cin >> T;
	while(T--)solve();
	return 0;
}
```
