# 思路
为了选一个节点，可以删子树内权值最小节点，不破坏子树内对条件的满足性。因此，用一个小根堆维护当前选的点，用于快速确定要放弃选择的点。轻重儿子优化即可。
# 代码
```cpp
//21 22
#include<bits/stdc++.h>
#define int long long
using namespace std;
using pi=priority_queue<int,vector<int>,greater<int>>;
const int N=5e5+5;
int n,w[N],siz[N],son[N];
vector<int> nbr[N];
void pre(int cur,int fa){
	siz[cur]=1;
	for(int nxt:nbr[cur]){
		if(nxt==fa){
			continue;
		}
		pre(nxt,cur);
		siz[cur]+=siz[nxt];
		if(siz[nxt]>siz[son[cur]]){
			son[cur]=nxt;
		}
	}
	return;
}
pi dfs(int cur,int fa){
	pi t;
	if(!son[cur]){
		return t;
	}
	t=dfs(son[cur],cur);
	for(int nxt:nbr[cur]){
		if(nxt==fa||nxt==son[cur]){
			continue;
		}
		pi nt=dfs(nxt,cur);
		while(!nt.empty()){
			t.push(nt.top());
			nt.pop();
		}
		while(t.size()>siz[cur]/2){
			t.pop();
		}
	}
	t.push(w[cur]);
	if(t.size()>siz[cur]/2){
		t.pop();
	}
	return t;
}
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>w[i];
	}
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		nbr[u].push_back(v);
		nbr[v].push_back(u);
	}
	pre(1,0);
	pi t=dfs(1,0);
	int ans=0;
//	cerr<<"!"<<t.size()<<endl;
	while(!t.empty()){
		ans+=t.top();
		t.pop();
	}
	cout<<ans;
	return 0;
}
```
