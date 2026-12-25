不难的题。

注意到把这张图按边双缩点后，会形成若干个点。

这些点中，会有一个为原基环树中，环缩成的的点。剩下的为原树中点的点。

如何区分上述两类点是简单的。判断点对应的连通块内点数是否等于边数即可。

至于如何将原树中的环还原，这是简单的。维护一个并查集并一直合并二度点旁边的两个点，并查集最终的集合对应的就是一个点。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=1e6+6;
int n,m;
vector<int> e[N],E[N];
stack<int> st;
int dfn[N],low[N],tot,d[N];
int bel[N],cnt,du[N],id,duu[N];
vector<int> qwq[N],dw[N];

int find(int x){
	if(x==d[x]) return x;
	return d[x]=find(d[x]);
}

void dfs(int x,int fa){
	st.push(x);
	dfn[x]=low[x]=++tot;
	for(int i:e[x]){
		if(i==fa) continue;
		if(dfn[i]){
			low[x]=min(low[x],dfn[i]);
			continue;
		}
		dfs(i,x);
		low[x]=min(low[x],low[i]);
	}
	if(dfn[x]==low[x]){
		cnt++;
		while(st.top()!=x){
			qwq[cnt].push_back(st.top());
			st.pop();
		}
		qwq[cnt].push_back(x);
		st.pop();
	}
}

void solve(){
	cin>>n>>m;tot=cnt=id=0;
	for(int i=1;i<=n;i++) e[i].clear(),qwq[i].clear(),E[i].clear(),dw[i].clear(),d[i]=i,dfn[i]=low[i]=bel[i]=0;
	for(int i=1,u,v;i<=m;i++){
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs(1,0);
	int nailoong;
	for(int i=1;i<=cnt;i++){
		int eg=0;
		for(int j:qwq[i]) bel[j]=i;
		for(int j:qwq[i]){
			for(int k:e[j]){
				if(bel[k]==i){
					eg++;
				}
			}
		}
		eg/=2;
		if(eg!=qwq[i].size()) nailoong=i;
		else du[i]=++id;
	}
	for(int i=1;i<=cnt;i++){
		if(i==nailoong) continue;
		for(int j:qwq[i]){
			for(int k:e[j]){
				if(bel[k]!=i){
					if(bel[k]==nailoong) dw[k].push_back(du[i]);
					else E[du[i]].push_back(du[bel[k]]);
				}
			}
		}
	}
	for(int i:qwq[nailoong]){
		int cnt=0;
		for(int j:e[i]){
			if(bel[j]==nailoong) cnt++;
		}
		if(cnt==2){
			for(int j:e[i]){
				if(bel[j]==nailoong) d[find(j)]=find(i);
			}
		}
	}
	for(int i:qwq[nailoong]) if(find(i)==i) duu[i]=++id;
	for(int i:qwq[nailoong]){
		int cnt=0;
		for(int j:e[i]){
			if(bel[j]==nailoong) cnt++;
		}
		if(cnt!=2){
			for(int j:e[i]){
				if(bel[j]==nailoong&&find(i)!=find(j)) E[duu[find(i)]].push_back(duu[find(j)]);
			}
		}
		for(int j:dw[i]){
			E[j].push_back(duu[find(i)]);
		}
	}
	map<pair<int,int>,int> mp;
	cout<<id<<endl;
	for(int i=1;i<=id;i++){
		for(int j:E[i]){
			if(mp[{i,j}]||mp[{j,i}]) continue;
			mp[{i,j}]=1;
			cout<<i<<' '<<j<<endl;
		}
	}
}

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	int T;cin>>T;while(T--) solve();
	return 0;
}
```
