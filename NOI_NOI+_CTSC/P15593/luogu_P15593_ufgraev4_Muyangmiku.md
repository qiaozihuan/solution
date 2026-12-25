这题真的有紫吗……为什么 2020 年的题你谷没标签没题解。

中译中一下题面。有一张禁止的牌 $x$。每个人有两张牌，每人依次可以打出前面没人打过的，并且不是被禁止的牌，如果两张都行优先打第一张。当有人打不出牌时游戏结束。求有多少个 $x$ 能使得游戏在第 $i$ 个人结束。

首先，这个游戏显然最多 $2$ 轮。让我们忘记 $x$，再进行游戏，把每次打出的牌写下来，成为一个序列。这个序列是没有重复数字的。

再来考虑 $x$。假设在上述的序列中，$id$ 这个人打出了 $x$ 这张牌，那他现在不能打了，假设除了 $x$ 他还有另一张牌 $y$，他现在只能打 $y$ 了。接下来讨论 $y$。

- 如果 $y$ 在整个序列都没出现过，那么对游戏没有影响。
- 如果 $y$ 在前面的序列中出现过，那么游戏到此结束。
- 如果 $y$ 在后面的序列中出现过，那么相当于把后面这人的一张牌 ban 了。

前两个情况非常简单，但第三个呢？我们把问题抛给了后面那个人，这不就是 DP 吗。

令 $dp_i$ 表示在序列中，第 $i$ 张牌被 ban 了时游戏在谁那里结束。把上面的分类讨论改成 DP：

- 如果 $y$ 在整个序列都没出现过，$dp_i=ed$
- 如果 $y$ 在前面的序列中出现过，$dp_i=id$
- 如果 $y$ 在后面的序列中出现过，$dp_i=dp_j$

其中 $ed$ 表示原序列结束的人，$id$ 表示当前这张牌的打出者，$j$ 表示原本打出 $y$ 的人。

我们再开个数组 $pos_x$ 表示打出 $x$ 这张牌的人。就做完了。时间复杂度 $O(n)$

#### Code
```cpp
#include<bits/stdc++.h>
#define pb push_back
using namespace std;
const int N=1e6+5;
int n,m,a[N],b[N],pos[N],dp[N],ans[N];
bool vis[N];
vector<pair<int,int>> v;
int main(){
	ios::sync_with_stdio(0);cin.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i]>>b[i];
	memset(pos,-1,sizeof(pos));
	int ed=1;
	while(1){//模拟一下没有禁止的情况
		if(!vis[a[ed]]) v.pb({ed,a[ed]}),vis[a[ed]]=1;
		else if(!vis[b[ed]]) v.pb({ed,b[ed]}),vis[b[ed]]=1;
		else break;
		ed=ed%n+1; 
	}
	for(int i=0;i<v.size();i++) pos[v[i].second]=i;
	for(int i=v.size()-1;i>=0;i--){
		int id=v[i].first;
		int x=v[i].second,y=(x==a[id]?b[id]:a[id]);
		if(pos[y]==-1) dp[i]=ed;
		else if(pos[y]<id) dp[i]=id;
		else dp[i]=dp[pos[y]];
	}
	for(int i=0;i<v.size();i++) ans[dp[i]]++;
	ans[ed]+=m-v.size();//剩下的数删了没影响，还是在ed结束
	for(int i=1;i<=n;i++) cout<<ans[i]<<'\n';
	return 0;
}
