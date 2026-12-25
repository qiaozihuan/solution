注意到任意两个限制要么包含要么不交。

也就是说，我们可以整理出若干形如 $v_1,v_2,\dots,v_k$ 中必须选择一个的限制使得 $\sum k\leq n$。

考虑树上启发式合并做到这一点。

然后从右往左扫，跑一个先把所有限制最大的塞进去，每次从右往左枚举右端点，使用可删堆维护左端点最右在哪里。

总复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
#define lowbit(i) (i&(-i))
using namespace std;
struct deletable_heap{
	priority_queue<int> add,del;
	void push(int x){
		add.push(x);
	}
	void pull(int x){
		del.push(x);
	}
	int top(){
		while(!del.empty()&&add.top()==del.top()) add.pop(),del.pop();
		return add.top(); 
	}
}pq;
vector<int> vc[500005];
vector<int> qq[500005];
vector<int> rem[500005];
vector<int> nd[500005];
int cntn,siz[500005],hson[500005],vis[500005],dep[500005],ddep[500005],ok[500005];
int cntt,nxt[500005];
void dfs0(int now){
	siz[now]=1; ddep[now]=1;
	for(auto v:vc[now]){
		dep[v]=dep[now]+1;
		dfs0(v);
		ddep[now]=max(ddep[now],ddep[v]+1);
		if(siz[v]>siz[hson[now]]) hson[now]=v;
		siz[now]+=siz[v];
	}
}
void dfs2(int now){
	if(!vis[now]) rem[dep[now]].push_back(now);
	else ok[dep[now]]=1;
	for(auto v:vc[now]){
		dfs2(v);
	}
}
void dfs1(int now,int tp){
	for(auto v:vc[now]) if(v!=hson[now]) dfs1(v,0);
	if(hson[now]) dfs1(hson[now],1);
	for(auto v:vc[now]) if(v!=hson[now]) dfs2(v);
	rem[dep[now]].push_back(now);
	for(auto v:qq[now]){
		if(!ok[dep[now]+v]){
			cntn++;
			ok[dep[now]+v]=1;
			for(auto u:rem[dep[now]+v]){
				vis[u]=cntn;
				nd[cntn].push_back(u);
			}
		}
	}
	if(!tp){
		for(int i=dep[now];i<=dep[now]+ddep[now]-1;i++){
			rem[i].clear();
			ok[i]=0;
		}
	}
}
signed main(){
	int n; cin>>n;
	for(int i=2;i<=n;i++){
		int p; cin>>p;
		vc[p].push_back(i);
	}
	int m; cin>>m;
	for(int i=1;i<=m;i++){
		int u,k; cin>>u>>k;
		qq[u].push_back(k);
	}
	dep[1]=1;
	dfs0(1);
	dfs1(1,0);
	for(int i=1;i<=cntn;i++){
		sort(nd[i].begin(),nd[i].end());
		int lst=-1;
		for(int j=nd[i].size()-1;j>=0;j--){
			nxt[nd[i][j]]=lst;
			lst=nd[i][j];
		}
//		for(auto v:nd[i]) cout<<v<<" "; cout<<"\n";
	}
	int minlen=1e18,minl=0;
	for(int i=n;i>=1;i--){
		if(nxt[i]!=0){
			if(nxt[i]==-1){
				pq.push(i);
				cntt++;
			}
			else{
				pq.pull(nxt[i]);
				pq.push(i);
			}
		}
		if(cntt==cntn){
			if(pq.top()-i+1<=minlen){
				minlen=pq.top()-i+1;
				minl=i;
			}
		}
	}
	cout<<minl<<" "<<minl+minlen-1;
	return 0;
}
```
