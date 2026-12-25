差分约束好题。
### Solution
首先题目给出了若干不等式（等式）关系，希望求出满足的不同名次的最大数量。考虑某两个参赛者 $i$ 和  $j$ 的成绩最大差值为 $x$，则名次先后的可能取值有 $$ x + 1 $$ 种（$$ i =j $$也算一种）。不难想到差分约束。
#### 建边
先考虑 $$ u + 1 = v $$ 此种情况，可以用不等式夹逼建边，即是 $$ u \le v - 1$$ 和 $$ v \le u + 1$$。可以类比为最短路松弛中的 $$ dis[u] \le dis[v] - 1 $$ 和 $$ dis[v] \le dis[u] + 1 $$。再考虑 $$ u \le v $$，如法炮制，即为 $$ dis[u] \le dis[v] $$。
#### tarjan
考虑在所有彼此相互约束的点中（就是在同一个 scc 中），所有节点名次两两差的取值是有限的，可以先用最短路求出两两间的合法取值（最小距离），只需取最大值就是答案。不同 scc 之间，距离没有上或下界，彼此取值互不相关，所有 scc 的最大取值相加就是答案。这里记得特判无解，即自己到自己的距离为负（没有一种取值）。

#### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N =1e3;
int dis[N][N],n,m1,m2;
int dfn[N],low[N],tim,q[N],vis[N],top,bel[N],cnt,pan,ans[N];
void tar(int u){
	dfn[u]=low[u]=++tim;
	q[++top]=u;
	vis[u]=1;
	for(int i=1;i<=n;i++){
		if(dis[u][i]>1||i==u)continue;
		if(!dfn[i]){
			tar(i);
			low[u]=min(low[u],low[i]);
		}
		else if(vis[i]){
			low[u]=min(low[u],dfn[i]);
		}
	}
	if(dfn[u]==low[u]){
		++cnt;
		while(q[top+1]!=u){
			int v=q[top--];
			bel[v]=cnt;
			vis[v]=0;
		}
	}
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	memset(dis,0x3f,sizeof(dis));
	cin>>n>>m1>>m2;
	for(int i=1;i<=n;i++){
		dis[i][i]=0;
	}
	for(int i=1;i<=m1;i++){
		int a,b;
		cin>>a>>b;
		dis[a][b]=min(1,dis[a][b]);
		dis[b][a]=min(-1,dis[b][a]);
	}
	for(int i=1;i<=m2;i++){
		int a,b;
		cin>>a>>b;
		dis[b][a]=min(0,dis[b][a]);
	}
	for(int i=1;i<=n;i++){
		if(!dfn[i])tar(i);
	}
	for(int k=1;k<=n;k++){
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++){
				if(bel[i]==bel[j]&&bel[j]==bel[k]){
					dis[i][j]=min(dis[i][j],dis[i][k]+dis[k][j]);
				}
			}
		}
	}//floyd
	for(int i=1;i<=n;i++){
		if(dis[i][i]<0){
			pan=1;//特判不合法
			break;
		}
		for(int j=1;j<=n;j++){
			if(bel[i]==bel[j]){
				ans[bel[i]]=max(ans[bel[j]],dis[i][j]+1);
			}
		}
	}
	if(pan)cout<<"NIE";
	else {
		int as=0;
		for(int i=1;i<=cnt;i++){
			as+=ans[i];
		}
		cout<<as;
	}
	return 0;
}
```
