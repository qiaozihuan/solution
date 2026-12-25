感觉比较像构造。

容易发现匹配数的上界就是树的最大匹配，虽然有每个点最多交换一次的限制，但直觉上这个上界应该是可以取到的。

考虑构造。

将原来一对的之间连一条蓝边，目标一对的连一条红边，可以发现的是沿着一个点走，恰好会蓝边红边依次走，并且最后会回到这个点，形成一个交替环，发现交替环互相独立，所以考虑对每个环处理。

发现其实就是让形如 $(a_1,a_2),(a_3,a_4)$ 这样的东西变成 $(a_2,a_3),(a_4,a_1)$ 。

稍稍手模一下就可以发现，保持 $a_1$ 不变，其他倒过来即可，因为这样可以将 $a_k$ 跟 $a_1$ 配对，且其他倒过来并且前面多了一个，所以刚好配上，建议自己手模一下。

实现的话，将 $a_i$ 和 $a_{1en-i}$ 依次交换即可。 

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
struct Edge{
	int to,next;
}e[N*2];
int head[N],cnt,a[N],n,fi[N],ys[N],pp[N];
vector<pair<int,int>> ans;
bool vis[N];
void add(int u,int v){
	e[++cnt]={v,head[u]};
	head[u]=cnt;
}
void dfs(int u,int fa){
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].to;
		if(v==fa) continue;
		dfs(v,u);
		if(!pp[v]&&!pp[u]) pp[v]=u,pp[u]=v;	
	}
}
void work(){
	cin>>n,n*=2,cnt=0;
	for(int i=1;i<=n;i++){
		cin>>a[i],pp[i]=0,head[i]=0,vis[i]=0;
		if(!fi[a[i]]) fi[a[i]]=i;
		else  ys[i]=fi[a[i]],ys[fi[a[i]]]=i,fi[a[i]]=0;
	}
	for(int i=1,u,v;i<n;i++) cin>>u>>v,add(u,v),add(v,u);
	dfs(1,0);
	int qq=0;
	for(int i=1;i<=n;i++){
		if(pp[i]) continue;
		if(!qq) qq=i;
		else pp[qq]=i,pp[i]=qq,qq=0;
	}ans.clear();
	for(int i=1;i<=n;i++){
		if(vis[i]) continue;
		vector<int> h;
		int u=i;
		while(!vis[u]){
			int v=ys[u];
			h.push_back(u),h.push_back(v);
			vis[u]=vis[v]=true;
			u=pp[v];
		}int l=h.size();
		for(int i=1;i<l/2;i++) ans.push_back({h[i],h[l-i]});
	}
	cout<<ans.size()<<"\n";
	for(pair<int,int> t: ans) cout<<t.first<<" "<<t.second<<"\n";
}
signed main(){
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	int T;cin>>T;
	while(T--) work();
}
```
