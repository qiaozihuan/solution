如果忽视步数限制，局面并不多，设计 $dp_{u,0/1}$ 表示位于点 $u$ 时谁先手最后结果如何，转移虽然有环，但是仍然可以倒过来转移，类似过河卒一题，指向某一个失败状态的是胜利状态，指向的状态全部是胜利状态的状态是失败状态，最后仍然处于队列中的点会无穷无尽地操作不会结束。

考虑步数限制怎么处理，注意到 $1 \leq a_i \leq 2$ 的部分分，暗示我们可以二分一个答案 $mid$，将 $a_i \geq mid$ 的 $a_i \gets 1$ 其余 $a_i \gets 0$，看答案是否会为 $1$ 来 check，正确性是显然的，因为在最优策略下进行这个只有 $0,1$ 的问题也是可以达成最优目标的。

不妨认为取到 $0,1$ 对应了双方的失败与胜利，注意到由于可以立即结束游戏，所以跑第一段的做法后，队列中剩余的所有点都会满足如果在这个局面因为步数用完就会导致失败，所以如果初始状态处于队列中，双方就必须一直在队列中的点移动，而由于 $10^{100}$ 是 $2$ 的倍数，所以结局一定是先手失败，至此我们就可以对一个 $mid$ 完成 check，这个题就在 $O((n+m) \log V)$ 的复杂度内解决。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 6e5+114;
int dp[maxn][2];//1-max 0-min 1-win 0-lose
vector<int> rE[maxn];
int vis[maxn][2];
int d[maxn][2],n,m;
int a[maxn];
bool check(int x){//>=x ->1:<x ->0
	for(int i=1;i<=n;i++) dp[i][0]=dp[i][1]=vis[i][0]=vis[i][1]=d[i][0]=d[i][1]=0;
	for(int u=1;u<=n;u++){
		for(int v:rE[u]) d[v][0]++,d[v][1]++;
	}
	queue< pair<int,int> > q;
	for(int u=1;u<=n;u++){
		if(a[u]>=x) dp[u][1]=1,q.push(make_pair(u,1)),vis[u][1]=1;
		else if(d[u][1]==0){
			dp[u][1]=0,q.push(make_pair(u,1)),vis[u][1]=1;
		}
		if(a[u]<x) dp[u][0]=1,q.push(make_pair(u,0)),vis[u][0]=1;
		else if(d[u][0]==0){
			dp[u][0]=0,q.push(make_pair(u,0)),vis[u][0]=1;
		}
	}
	while(q.size()>0){
		int u=q.front().first,ty=q.front().second;
		q.pop();
		if(dp[u][ty]==1){
			for(int v:rE[u]){
				if(vis[v][ty^1]==1) continue;
				d[v][ty^1]--;
				if(d[v][ty^1]==0){
					dp[v][ty^1]=0;
					vis[v][ty^1]=1;
					q.push(make_pair(v,ty^1));
				}
			}
		}else{
			for(int v:rE[u]){
				if(vis[v][ty^1]==1) continue;
				dp[v][ty^1]=1;
				vis[v][ty^1]=1;
				q.push(make_pair(v,ty^1));
			}
		}
	}
	return dp[1][1];
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		rE[v].push_back(u);		
	}
	int l=1,r=1e9+1;
	while(l+1<r){
		int mid=(l+r)>>1;
		if(check(mid)==true) l=mid;
		else r=mid;
	}
	cout<<l<<"\n";
	return 0;
}
```
