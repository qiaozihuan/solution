### 题意

求无向图中任意一条路径上边权的异或和最小值。

### 分析

看到异或最小，很容易想到线性基。注意到题目给的 $N \le 500$，这么小的数据直接枚举起点和终点，$O(n^2)$ 可以接受。考虑怎么统计固定起点到固定终点所有路径上的异或和。

不妨先找到从起点 $S$ 到终点 $T$ 的任意一条路径。可以用这条链去绕过一个环构成一个新的从 $S$ 到 $T$ 的路径。

先看图感性理解一下

![图1](https://cdn.luogu.com.cn/upload/image_hosting/8lk09s60.png) ![图2](https://cdn.luogu.com.cn/upload/image_hosting/cnoal0s8.png)

如左图，这是较为一般的情况。可以在 $p_2$ 处过边 $(p_2, q_1)$ 到环 $Q$ 上绕一圈再回来。其中 $(p_2, q_1)$ 一去一回经过两次，它的贡献异或两次正好为零。所以只需考虑链和环的异或和。

看完图就容易想到证明了。如右图，若 $S$ 到 $T$ 有两条路径，则够成一个环。路径 $P$ 再绕一圈得到路径 $Q$，得证。

统计时用 DFS 遍历一下容易求得可达的所有环的异或和，扔进线性基。然后随便找一条路径，算一下异或和最小即可。整体思路~~一摸一样~~类似于[P4151 [WC2011] 最大 XOR 和路径](https://www.luogu.com.cn/problem/P4151)。

码量很少，也很好写。

```cpp
#include <iostream>
#include <algorithm>
#include <string.h>
using namespace std;
const int N = 505, M=10005, W=32, Inf=2e9;
struct Edge {int v, w, nxt;} E[M*2];
int H[N], Vis[N], Dis[N], Base[W], Cnt;

void EdgeInsert(int u, int v, int w) {
	E[++Cnt] = {v, w, H[u]}, H[u] = Cnt;
	E[++Cnt] = {u, w, H[v]}, H[v] = Cnt;
}

void BaseInsert(int x) {
	for(int i=W-1;~i;i--)
		if(x>>i) {
			if(!Base[i]) {Base[i]=x;break;}
			x^=Base[i];
		}
}

void Dfs(int u, int Sum) {
	Vis[u]=true, Dis[u]=Sum;
	for(int i=H[u];i;i=E[i].nxt)
		Vis[E[i].v]? BaseInsert(Sum^E[i].w^Dis[E[i].v]):Dfs(E[i].v, Sum^E[i].w);
}

int main() {
	int n, m, Ans=Inf;	cin>>n>>m;
	for(int i=1, u, v, w;i<=m;i++)	cin>>u>>v>>w, EdgeInsert(u, v, w);
	
	for(int i=1;i<=n;i++) {
		memset(Vis, 0, sizeof(Vis));
		memset(Dis, 0, sizeof(Dis));
		memset(Base, 0, sizeof(Base));
		
		Dfs(i, 0);
		
		for(int j=1;j<=n;j++) {
			if(i==j || !Vis[j])	continue;
			int Sum=Dis[j];
			for(int k=W-1;~k;k--) if(Sum^Base[k]<Sum)	Sum^=Base[k];
			Ans=min(Ans, Sum);
		}
	}
	
	cout<<(Ans==Inf? -1:Ans)<<endl;
	return 0;
}
```
