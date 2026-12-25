这个转化很巧妙啊。

发现问题可以转化成给树划分成 $k$ 个连通块，每个关键点都要单独处在一个连通块内。考虑单个连通块怎么使人的移动距离最短，显然是要最后去遍历块内离关键点最远的点，总长度即为连通块大小的二倍减去块内最远点距离。 $k$ 个连通块的大小的总和是确定的，只要求出每个块内的最远点距离即可。自己做的时候就卡在这里了。

进一步的想，这个问题又等价于给每个关键点分配一条链使得链的总长度最大，这一步的正确性是很显然的。

那我们就可以对这个问题去进行 dp 了。考虑一个点会在一条链中充当什么角色，发现不外乎 $4$ 种：不在链上；在一条不存在关键点的链上；在一条已经存在关键点且这一头可以延长的链上；在一条已经成形的链上。

那么就设 $f_{u,0/1/2/3}$ 为这四种状态的子树内的答案，按照定义转移即可。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5e5 + 7, inf = 0x3f3f3f3f;
int n, k;
bool flg[N];
int f[N][4], tmp[4];
struct Edge{
	int head[N], tot;
	struct edge{
		int to, pre;
	}e[N << 1];
	void add(int x, int y){
		e[++tot] = {y, head[x]};
		head[x] = tot;
	}
	void dfs(int u, int fat){
		if(flg[u]) f[u][2] = f[u][3] = 0;
		else f[u][0] = f[u][1] = 0;
		for(int i = head[u]; i; i = e[i].pre){
			int v = e[i].to;
			if(v == fat) continue;
			dfs(v, u);
			int mx = max(f[v][0], f[v][3]);
			if(!flg[u]){
				tmp[0] = f[u][0] + mx;
				tmp[1] = max(f[u][1] + mx, f[u][0] + f[v][1] + 1);
				tmp[2] = max(f[u][2] + mx, f[u][0] + f[v][2] + 1);
				tmp[3] = max({f[u][3] + mx, f[u][1] + f[v][2] + 1, f[u][2] + f[v][1] + 1, f[u][0] + f[v][2] + 1});
			}
			else{
				tmp[0] = tmp[1] = -inf;
				tmp[2] = f[u][2] + mx;
				tmp[3] = max(f[u][2] + f[v][1] + 1, f[u][3] + mx);
			}
			f[u][0] = tmp[0], f[u][1] = tmp[1], f[u][2] = tmp[2], f[u][3] = tmp[3];
		}
	}
}E;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> k;
    for(int i = 1, x; i <= k; i++){
    	cin >> x;
    	flg[x] = 1;
	}
	for(int i = 1, x, y; i < n; i++){
		cin >> x >> y;
		E.add(x, y);
		E.add(y, x);
	}
	memset(f, -0x3f, sizeof(f));
	E.dfs(1, 0);
	printf("%d\n", 2 * (n - k) - max({f[1][0], f[1][2], f[1][3]}));
    return 0;
}
```
