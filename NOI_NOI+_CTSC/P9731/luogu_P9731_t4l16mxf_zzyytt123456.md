### 1. 题意   

给定一个 $N \times S$ 的矩阵，可以重排行，要求最终最终矩阵满足：任意两列相同数字出现次数之差不大于 $1$。  

### 2. 分析题意   

将数字视为颜色。  

限制：任意两列相同颜色出现次数之差不大于 $1$。  
性质：$S$ 是 $2$ 的整数次幂。  

考虑弱化找做法：   
当 $S = 2$ 时，题意即为分配所有颜色到两个多重集，使得两多重集中相同颜色的出现次数之差不大于 $1$。  

拆解这个问题：  
限制：  
1. 将编号和颜色关联，并将同一颜色的编号分为两组。  
2. 只能重排行。     

如果直接根据颜色收集编号，会发现分组时无法得知本行的分配情况。因此需要通过某中方法将行间关系表示。  

考虑图论建模：我们将同行的两颜色连有向边，则边代表行间关系，钦定该边指向某颜色则该行此颜色在右，反之在左。

现在我们的问题变成了，给定一个图，使得其上每个点的出入度之差不大于 $1$。  

考虑欧拉回路重定向。   
我们发现合法欧拉回路定向后的图具有良好的性质，即任意一点入度等于出度，这个限制明显是更强的。但与此同时有一个问题，转化的图不一定存在欧拉回路，即满足所有点的度数均为偶数。    

那么既然限制更强，我们就适当放宽限制来补全图。具体而言就是建立超级源点，对所有度数为奇数的点连边，这样就满足条件了。   

每个点最多多连一条边，刚好满足题目的限制。

考虑拓展：根据题目的性质发现，似乎在提示分治，于是我们每次将矩阵一份为二进行定向。   

此时连边只要保证两端位于划分出的不同区域一一匹配即可，因为是分治，所以最终可以包含所有情况。  

### 3. Code  

::::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 7e5 + 100;
int read() {
	int x = 0;
	char c = getchar();
	for (; c < '0' || c > '9'; c = getchar());
	for (; c >= '0' && c <= '9'; x = (x << 3) + (x << 1) + (c ^ 48), c = getchar());
	return x;
}
int n,S,T;
vector<vector<int> > a;
struct edge {
	int to,nxt;
} e[N];
int head[N],cnt = 1;
void add(int u,int v) {
	e[++cnt] = {v,head[u]};
	head[u] = cnt;
}
bool vis[N];
int dir[N],du[N];
void dfs(int u){
	for(int &i = head[u];i;i = e[i].nxt){
		int id = i >> 1,v = e[i].to;
		if(vis[id]) continue;
		vis[id] = 1;
		dir[id] = (i & 1);
		dfs(v);
	}
}
void solve(int l,int r){
	if(l == r) return;
	int mid = (l + r) >> 1,dif = mid - l + 1;
	vector<pair<int,int> > exc(n * dif + 10,{0,0});
	for(int i = 1;i <= cnt;i ++) vis[i] = 0,dir[i] = 0,e[i] = {0,0};
	for(int i = 0;i <= T;i ++) du[i] = 0,head[i] = 0;
	cnt = 1;
	for(int i = 1;i <= n;i ++) for(int j = l;j <= mid;j ++) add(a[i][j],a[i][j + dif]),add(a[i][j + dif],a[i][j]),exc[cnt >> 1] = make_pair(i,j),du[a[i][j]] ++,du[a[i][j + dif]] ++;
	for(int i = 1;i <= T;i ++) if(du[i] & 1) add(0,i),add(i,0);
	for(int i = 0;i <= T;i ++) dfs(i); 
	for(int id = 1;id <= n * dif;id ++){
		int u = exc[id].first,cur = exc[id].second;
		if(dir[id]) swap(a[u][cur],a[u][cur + dif]);
	}
	solve(l,mid),solve(mid + 1,r);
}
signed main() {
	n = read(),S = read(),T = read();
	a.assign(n + 5,vector<int> (S + 5,0));
	for(int i = 1;i <= n;i ++) for(int j = 1;j <= S;j ++) a[i][j] = read();
	solve(1,S);
	for(int i = 1;i <= n;i ++) for(int j = 1;j <= S;j ++) cout << a[i][j] << " \n"[j == S];
	return 0;
}
```
::::
