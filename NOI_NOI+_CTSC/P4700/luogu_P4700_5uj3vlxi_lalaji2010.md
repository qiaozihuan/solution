# P4700  [CEOI2011] Traffic

2024.8.31 update：之前的图手滑删了，又重新补上的。

## 题目链接

[洛谷 P4700 [CEOI2011] Traffic](https://www.luogu.com.cn/problem/P4700)

## 分析

首先暴力做法极其容易得到，我们对于每个最西侧的点向东侧进行 BFS，统计其能到达多少个最东侧的点，时间复杂度：$O(n^2)$。

注意到本题数据范围 $1 \leq n \leq 3 \times 10^5$，暴力做法显然不足以通过此题。

那么我们需要考虑一下这道题的特殊性质。注意到题面中有一句话说，本题中的点都是二维平面上的点，点与点之间的连边互不相交。


![](https://cdn.luogu.com.cn/upload/image_hosting/au13anhl.png)

结合图片来看，我们很容易发现一个性质，即我们删去没有最西侧的点能到达的最东侧的点后，对于每一个最西侧的点，其能到达的最东侧的点是按纵坐标排序后的一段连续区间。

证明其实也很容易，我们假设某个最西侧的点到达的最东侧的点不是一段连续区间，我们设它能够到达的纵坐标最大的最东侧的点纵坐标为 $R$，能够到达的纵坐标最小的最东侧的点纵坐标为 $L$，又因为没有最西侧的点到达的最东侧的点已经删去，所以在最东侧纵坐标区间 $(L,R)$ 中一定存在一个点直接或间接地连向另外一个最西侧的点，此时必定有两条路径在平面上相交，与题意矛盾，故结论得证。同理，定义“最西侧的点”为横坐标小于 $A$ 的任意点，此结论恒成立。

所以我们的思路很清晰：设 $U_i$ 为点 $i$ 能够到达的最东侧的点的区间上端点，$D_i$ 则为下端点。首先从每个最西侧的点向东走并标记能够到达的点；然后反向建边按纵坐标由小到大依次由能够到达的最东侧的点向西走，第一次走到点 $i$ 时，令 $D_i$ 等于当前点在**删完点后**的最东边的点纵坐标排序后的位次；再同样反向建边按纵坐标由大到小依次由能够到达的最东侧的点向西走，第一次走到点 $i$ 时，令 $U_i$ 等于当前点在**删完点后**的最东侧的点纵坐标排序后的位次；如果最后两数组对于某个最西侧的点点没有被赋值，则这个最西侧的点到达不了最东侧的点，反之对于最西侧的点 $i$，输出 $U_i-D_i+1$ 即区间长度即可。

## AC CODE

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e5+7;
int n,m,A,B;
int x[N],y[N],totw,tote;
pair<int,int> we[N],ea[N];
bool book[N],vis[N];
queue<int> q;
vector<int> e[N],E[N];
int D[N],U[N],cnt;
void bfs(int s){
	book[s]=1;
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=0;i<e[u].size();i++){
			int v=e[u][i];
			if(!book[v]){
				q.push(v);
				book[v]=1;
			}
		}
	}
}
void bfs_D(int s,int id){
	D[s]=id;
	vis[s]=1;
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=0;i<E[u].size();i++){
			int v=E[u][i];
			if(!vis[v]){
				D[v]=id;
				q.push(v);
				vis[v]=1;
			}
		}
	}
}
void bfs_U(int s,int id){
	U[s]=id;
	vis[s]=1;
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=0;i<E[u].size();i++){
			int v=E[u][i];
			if(!vis[v]){
				U[v]=id;
				q.push(v);
				vis[v]=1;
			}
		}
	}
}
int main(){
	cin>>n>>m>>A>>B;
	for(int i=1;i<=n;i++){
		cin>>x[i]>>y[i];
		if(x[i]==0){
			we[++totw]=make_pair(y[i],i);
		}else if(x[i]==A){
			ea[++tote]=make_pair(y[i],i);
		}
	}
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		e[u].push_back(v);
		E[v].push_back(u);
		if(w==2){
			e[v].push_back(u);
			E[u].push_back(v);
		}
	}
	sort(we+1,we+1+totw);
	sort(ea+1,ea+1+tote);
	for(int i=1;i<=totw;i++){
		bfs(we[i].second);
	}
	int cnt=0;//未被标记的点不计入区间，所以不能直接用下标。
	for(int i=1;i<=tote;i++){
		if(!book[ea[i].second]) continue;
		cnt++;
		bfs_D(ea[i].second,cnt);
	}
	memset(vis,0,sizeof vis);
	for(int i=tote;i>=1;i--){
		if(!book[ea[i].second]) continue;
		bfs_U(ea[i].second,cnt);
		cnt--;
	}
	for(int i=totw;i>=1;i--){
		if(U[we[i].second]==0){
			cout<<0<<"\n";
			continue;
		}
		cout<<U[we[i].second]-D[we[i].second]+1<<"\n";
	}
	return 0;
}
```
