# Solution

这种可达性问题肯定要考虑缩点求强联通分量。

一个很重要的观察：由于本题的图是**竞赛图**，如果强联通分量 $U$ 能到达强联通分量 $V$，那么 $\forall u\in U,v\in V$，边 $(u,v)$ 的方向都是 $u \to v$。

因此我们只需要关注**强联通分量内部的最长路径**即可，因为**强联通分量内部路径的终点不影响答案**，只需要其路径最长即可。

我们声称必存在一条路径包含了强联通分量内的所有点。

考虑增量构造，假设我们找了路径 $u \to x_1 \to x_2 \cdots \to x_t$。考虑所有未在路径中但是在同一强联通分量中的点的集合 $S$。

如果 $\exists v \in S$ 使得 $(x_t,v)$ 的方向为 $x_t \to v$，直接将其接到末尾；否则，如果 $\exists v \in S$ 使得 $(x_{t-1},v)$ 的方向为 $x_{t-1} \to v$，将 $x_{t-1} \to x_t$ 替换为 $x_{t-1} \to v \to x_t$；否则，再考虑 $x_{t-2}$，替换为 $x_{t-2} \to v \to x_{t-1} \to x_t$……

因为它们是强联通的，所以必定能找到这样的 $x_i$ 和 $v$，将 $x_i$ 之后的路径替换为 $x_i \to v \to x_{i+1} \to x_{i+2} \to \cdots \to x^t$ 即可。

但是很遗憾，这样会使你的复杂度起飞，应该只能做到 $O(\dfrac{n^4}{w})$。但是如果你能找到一条哈密顿回路，那就完美了——所有点都可以用上。

我们依旧通过构造的方式找到哈密顿回路。显然我们可以找到第一个路径上的点 $x_i$ 满足 $x_i \to u$ 的边存在，这样我们找到了一个环 $C_1$。

考虑 $x_{i+1}$、$x_{i+2}$、$\cdots$，必然有一个点向 $C$ 有连边，找到第一个，不妨设这条边是 $x_t \to c_0$。考虑 $c_0$ 在环上的上一个点为 $c_1$，则容易知道对于 $\forall i+1 \le j < t$，都存在 $c_1 \to x_j$ 的边。那么在环中 $c_1 \to c_0$ 的中间插入 $c_1 \to x_{i+1} \to \cdots \to x_t \to c_0$ 即可。

考虑这个过程中每条边最多被检查一次，所以复杂度为 $O(m)=O(n^2)$。

感觉自己能做出来纯粹是因为提前被透露了“本题是构造题”这个基本原则，实际上很容易让人陷入“本题是最优化题”的陷阱。

代码（感觉还是有一点细节的）

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2000+10;
int n,tot,cs,col[MAXN],low[MAXN],dfn[MAXN],in[MAXN],to[MAXN][MAXN];
vector<int> occ[MAXN],ans[MAXN],G[MAXN];
stack<int> st[MAXN],tmp;
void tarjan(int u) {
	low[u]=dfn[u]=++tot,in[u]=1,tmp.push(u);
	for(auto v:G[u]) {
		if(!dfn[v]) tarjan(v),low[u]=min(low[u],low[v]);
		else if(in[v]) low[u]=min(low[u],dfn[v]);	
	}
	if(low[u]==dfn[u]) {
		++cs;
		while(tmp.top()!=u) col[tmp.top()]=cs,in[tmp.top()]=0,tmp.pop();
		col[tmp.top()]=cs,in[tmp.top()]=0,tmp.pop();
	}
	return ;
}
vector<int> hcir[MAXN];
int vis[MAXN];
void solve(int c) {
	vector<int> chain;
	for(auto id:occ[c]) for(auto v:G[id]) if(col[v]==c) st[id].push(v);
	chain.push_back(occ[c][0]),vis[occ[c][0]]=1;
	ffor(i,1,occ[c].size()-1) {
		roff(j,chain.size()-1,0) {
			int id=chain[j],psl=-1;
			while(!st[id].empty()) {
				int v=st[id].top();
				st[id].pop();
				if(col[v]==c&&!vis[v]) {
					vis[v]=1,psl=v;
					break ;
				}
			}
			if(psl!=-1) {
				chain.insert(chain.begin()+j+1,psl);
				break ;	
			}
		}
	}
	int st=-1;
	ffor(i,0,chain.size()-1) if(to[chain[i]][chain[0]]) st=i;
	if(st==-1) return hcir[c]=chain,void();
	for(auto id:chain) vis[id]=0;
	ffor(i,0,st) hcir[c].push_back(chain[i]),vis[chain[i]]=1;
	ffor(i,st+1,chain.size()-1) {
		int id=chain[i],flg=0;
		for(auto v:G[id]) if(col[v]==c&&vis[v]) flg=v;
		if(flg) {
			int pos=0;
			ffor(j,0,hcir[c].size()-1) if(hcir[c][j]==flg) pos=j;
			if(st+1==i) {
				ffor(j,0,hcir[c].size()-1) {
					int id1=hcir[c][j],id2=hcir[c][(j+1)%hcir[c].size()];
					if(to[id1][id]&&to[id][id2]) {
						hcir[c].insert(hcir[c].begin()+j+1,id);
						break ;	
					}
				}
				vis[id]=1,st=i;
			}
			else {
				roff(j,i,st+1) hcir[c].insert(hcir[c].begin()+pos,chain[j]),vis[chain[j]]=1;
				st=i;
			}
		}
	}
	return ;
}
void get(int u) {
	int tpos=0;
	ffor(i,0,hcir[col[u]].size()-1) if(hcir[col[u]][i]==u) tpos=i;
	ffor(i,0,hcir[col[u]].size()-1) ans[u].push_back(hcir[col[u]][tpos]),tpos=(tpos+1)%hcir[col[u]].size();
	int lst=ans[u][ans[u].size()-1];
	pair<int,int> mx={0,0};
	for(auto v:G[u]) if(col[v]!=col[u]) {
		if(!ans[v].size()) get(v);
		mx=max(mx,{ans[v].size(),v});
	}
	for(auto id:ans[mx.second]) ans[u].push_back(id);
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) {
		ffor(j,1,i-1) {
			int flg;
			cin>>flg;
			to[j][i]=flg,to[i][j]=flg^1;
			if(flg) G[j].push_back(i);
			else G[i].push_back(j);
		}
	}
	ffor(i,1,n) if(!dfn[i]) tarjan(i);
	ffor(i,1,n) occ[col[i]].push_back(i);
	ffor(i,1,cs) solve(i);
	ffor(i,1,n) if(!ans[i].size()) get(i);
	ffor(i,1,n) {
		cout<<ans[i].size()<<' ';
		for(auto j:ans[i]) cout<<j<<' ';
		cout<<'\n';	
	}
	return 0;
}
```
