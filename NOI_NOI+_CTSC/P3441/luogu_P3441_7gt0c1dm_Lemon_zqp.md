### 概括题面
给定一棵树，问你选择 $L$ 条路径覆盖最多的点的个数是多少。路径可以重叠，点重叠只算一个

### 思路
与其去找路径覆盖点，不如看哪些点可以加入这 $L$ 条路径中。首先能得到一个结论：要使一条链的长度最大，起点和终点都是叶子节点。这个很好证明，因为如果起点或者终点不是叶子节点，那么这条路径一定可以向叶子节点拓展。如下图：如果路径选了绿色的，那么一定可以往黄色的边拓展

![](https://cdn.luogu.com.cn/upload/image_hosting/65quzbxg.png)

接着可以发现，将树按深度排好后，每一排的节点对答案的贡献就是该排节点的个数与 $2 \times L$ 取最小值。因为一条路径可以从一排中选出两个点，$L$ 条路径最多就可以经过 $2 \times L$ 个点。最后答案只要加总和就可以了。下图是样例的一种取法，观察图片很容易看出来。

![](https://cdn.luogu.com.cn/upload/image_hosting/4tx2zub6.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/2v4g58w0.png)

### 代码
将树按排排好可以参考拓扑排序，极为相似。
```cpp
#include<bits/stdc++.h>
const int N = 1e6 + 5;
using namespace std;

vector<int> g[N];
int n, l, dep[N], deg[N];//dep[i]:深度为i的节点个数
bool vis[N];
struct node{
	int id, d;
};
queue<node> q;

void bfs(){
	for(int i = 1; i <= n; i++) if(deg[i] == 1) q.push({i, 1});
	while(!q.empty()){
		node tp = q.front();
		q.pop();
		int u = tp.id;
		int dg = tp.d;
		dep[dg]++;
		for(auto v: g[u]){
			if(--deg[v] == 1) q.push({v, dg + 1});
		}
	}
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> l;
	for(int i = 1; i <= n - 1; i++){
		int a, b;
		cin >> a >> b;
		g[a].push_back(b);
		g[b].push_back(a);
		deg[a]++;
		deg[b]++;
	}
	bfs();
	int sum = 0;
	for(int i = 1; i <= n; i++){
		if(dep[i] == 0) break;
		sum += min(2 * l, dep[i]);
	}
	cout << sum;
	return 0;
}

```
