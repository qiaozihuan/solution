介绍一种毫无技巧纯靠搜索神力的解题方法。

模拟赛里没有保证不存在自环，所以我特判了自环的情况，是一定不能选择参加派对的（笑死我了自己恨自己这是心理障碍吗）。然后对不存在自环的点建图（当然本题没有），我们最多能删掉 $n-k$ 个人（算上自环就是 $n-cnt-k$，$cnt$ 是含有自环的点的个数）。然后为了让人数尽可能多，又观察到题目中 $n$，$k$ 大小十分接近，所以直接按禁掉的人数从少到多爆搜。

搜索的思路是每次去找一个还没有被满足的边，即两个人需要不同时被邀请但现在 $vis_u$ 和 $vis_v$ 的值都是 $0$，也就是仍在候选名单中。然后随便选一个人不让他来，禁止掉的人数加一，去跑下一层搜索。当全部满足或者超过时直接输出答案和 $vis_x=0$ 的所有 $x$ 即可。

注意到搜索的时候每次都要重复跑一遍所有边，很浪费时间，可以记录第一条不满足边的位置，这样继续搜即可，时间大幅减少。

最后献上代码，感觉不是很难理解。

::::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=3e6+5;
int n,k,m,cnt,tot;
bool vis[N];
vector<pair<int,int>> e;
vector<int> g[N];
struct node{
	int u,v;
}edge[N];
bool check(int num,int lim,int st){
	if(num>lim) return false;
	int idx=-1;
	for(int i=st;i<=tot;i++){
		int u=edge[i].u,v=edge[i].v;
		if(!vis[u]&&!vis[v]){
			idx=i;
			break;
		}
	}
	if(idx==-1) return true;
	int u=edge[idx].u,v=edge[idx].v;
	vis[u]=1;
	if(check(num+1,lim,idx+1)) return true;
	vis[u]=0;
	vis[v]=1;
	if(check(num+1,lim,idx+1)) return true;
	vis[v]=0;
	return false;
}
int main(){
//	freopen("3.in","r",stdin);
//	freopen("3.ans","w",stdout);
//	freopen("party.in","r",stdin);
//	freopen("party.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>k>>m;
	for(int i=1,u,v;i<=m;i++){
		cin>>u>>v;
		if(u>v) swap(u,v);
		if(u==v){
			if(!vis[u]){
				cnt++;
				vis[u]=1;
			}
		}
		else e.push_back({u,v});
	}
	if(cnt>n-k){
		cout<<"NIE";
		return 0;
	}
	sort(e.begin(),e.end());
	e.erase(unique(e.begin(),e.end()),e.end());
	for(auto tmp:e){
		int u=tmp.first,v=tmp.second;
		if(!vis[u]&&!vis[v]) edge[++tot]={u,v};
	}
	for(int i=0;i<=n-cnt-k;i++){
		if(check(0,i,1)){
			cout<<n-i<<'\n';
			for(int i=1;i<=n;i++) if(!vis[i]) cout<<i<<' ';
			return 0;
		}
	}
	cout<<"NIE";
	return 0;
}

```
::::
