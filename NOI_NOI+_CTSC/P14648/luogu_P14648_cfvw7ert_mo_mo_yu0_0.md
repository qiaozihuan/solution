建立字典树，显然是 dfs 序，那么我们 Tab 操作只会在根节点使用。先判断掉非叶子点，我们发现遍历整个树是一定会遍历到，遇到的时候加一个 `ET` 即可。

考虑树形 dp，我们发现维护二元组 $(ans,dep)$，表示当前的距离和最后一步的深度。每次合并时，我们贪心的使用 $dep$ 小的，把最大 $dep$ 留在最后一步。

这样就可以知道 dfs 序的顺序，我们直接模拟即可。

```c++
#include<bits/stdc++.h>
#define int long long
#define pll pair<int,int>
using namespace std;

namespace Firefly{
	
	int m,n=1;
	const int N=1e6+10;
	struct node{
		map<char,int>ch;
		bool iEnd;
		int dep;
	}e[N];
	int fa[N][21];
	int ans;
	list<int>P[N];
	string str[N];
	
	void ins(string s){
		int u=1;
		for(char c:s){
			if(!e[u].ch.count(c)){
				e[u].ch[c]=++n;
				fa[n][0]=u;
				for(int i=1;i<=19;i++)fa[n][i]=fa[fa[n][i-1]][i-1];
			}
			e[e[u].ch[c]].dep=e[u].dep+1;
			u=e[u].ch[c];
		}
		e[u].iEnd=1;
		str[u]=s;
	}
	pll dfs(int u){
		int sum=0;
		vector<pll>vec;
		if(e[u].ch.empty()){
			P[u].push_back(u);
			return {e[u].dep,e[u].dep};
		}
		for(auto i:e[u].ch){
			int v=i.second;
			pll tmp=dfs(v);
			sum+=tmp.first;
			vec.push_back({tmp.second,v}); 
		}
		sort(vec.begin(),vec.end());
		for(int i=0;i<(int)vec.size()-1;i++){
			int x=vec[i].first;
			sum-=max(0ll,e[u].dep-(x-e[u].dep)-1);
		}
		int x=vec.back().first;
		for(auto vec_:vec){
			int v=vec_.second;
			if((int)P[u].size()>=(int)P[v].size()){
				while(!P[v].empty()){
					int i=P[v].front();
					P[v].pop_front();
					P[u].push_back(i);
				}
			}		
			else{
				while(!P[u].empty()){
					int i=P[u].back();
					P[u].pop_back();
					P[v].push_front(i);
				}
				swap(P[u],P[v]);
			}
		}
		return {sum,x};
	}
	
	int lca(int x,int y){
		if(e[x].dep<e[y].dep)swap(x,y);
		for(int i=19;i>=0;i--)if(e[fa[x][i]].dep>=e[y].dep)x=fa[x][i];
		if(x==y)return x;
		for(int i=19;i>=0;i--)if(fa[x][i]!=fa[y][i])x=fa[x][i],y=fa[y][i];
		return fa[x][0];
	}
	
	int dis(int x,int y){
		return e[x].dep+e[y].dep-2*e[lca(x,y)].dep;
	}
	
	void main(){
		cin>>m;
		for(int i=1;i<=m;i++){
			string s;
			cin>>s;
			ins(s);
		}
		ans=m;
		for(int i=1;i<=n;i++){
			if(!e[i].iEnd)continue;
			if(e[i].ch.empty()){
				e[i].iEnd=0;
				continue;
			}
			++ans;
		}
		auto ret=dfs(1);
		cout<<ret.first+ans<<'\n';
		int pre=1;
		for(int x:P[1]){
			if(1+dis(pre,x)>=e[x].dep){
				int u=1;
				for(char c:str[x]){
					cout<<c;
					u=e[u].ch[c];
					if(e[u].iEnd){
						e[u].iEnd=0;
						cout<<"ET";
					}
				}
				cout<<'E';
				pre=x;
			}
			else{
				cout<<'T';
				int l=lca(pre,x);
				while(pre!=l){
					cout<<'B';
					pre=fa[pre][0];
					if(e[pre].iEnd){
						e[pre].iEnd=0;
						cout<<"ET";
					}
				}
				for(int i=e[pre].dep;i<(int)str[x].size();i++){
					char c=str[x][i];
					cout<<c;
					pre=e[pre].ch[c];
					if(e[pre].iEnd){
						e[pre].iEnd=0;
						cout<<"ET";
					}
				}
				cout<<"E";
			}
		}
	}
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	
	Firefly::main();
	return 0;
}
```
