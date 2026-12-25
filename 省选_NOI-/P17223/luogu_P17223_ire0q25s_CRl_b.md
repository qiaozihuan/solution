一看到 $n \le 100$ 和不可达节点集，就能十分容易的想到：传递闭包 + 二分图最大匹配（匈牙利算法），我们只需要先跑一遍 Floyd，来求哪两个点连通，然后再把每两个可以间接或直接到达的点用一个 vector 数组存储下来，用来跑二分图最大匹配，接着就是套一个匈牙利算法的模版，最后输出 $n$ 减去二分图最大匹配数就可以了 ~~（所以当我看到是道蓝的时候还是比较惊讶的）~~。

这里提一嘴匈牙利算法，它的核心思想是通过不断寻找增广路径来不断增加匹配数量，直到找不到增广路径为止。

那么为什么答案是 $n$ 减去二分图最大匹配数呢，我这里~~废话~~解释一下：

定理（最小路径覆盖定理）: 在有向无环图中，最小路径覆盖数 = 顶点数 $-$ 最大匹配数。

## 证明思路如下：

上界证明：构造一个大小为 $n - k$ 的路径覆盖根据最大匹配，我们选择了 $k$ 条边。

这些边连接了 $2 × k$ 个顶点，形成若干条链，剩余的 $n - 2 × k$ 个顶点加上 $k$ 条链，总共 $n - k$ 条路径。

下界证明：任意路径覆盖都能构造一个匹配，从路径覆盖中取所有路径边，每个顶点出度 $\le$ 1、入度 $\le$ 1，所以这些边构成一个匹配。

路径数即为 $n$ 减去边数。

且路径数 $\ge n$ 减去最大匹配数，所以最小路径覆盖 $\ge n$ 减去最大匹配数。

结合上下界，得到 $path = n - k$。

下面附上代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 105;
int t , n , m , f[N][N] , op[N];
bool vis[N];
vector<int> g[N];
bool dfs(int u) {
    for (int v : g[u]) {
        if (!vis[v]) {
            vis[v] = 1;
            if (op[v] == -1 || dfs(op[v])) {
                op[v] = u;
                return 1;
            }
        }
    }
    return 0;
}
int fun() {
    memset(op , -1 , sizeof(op));
    for (int i = 1; i <= n; i ++) {
        memset(vis , 0 , sizeof vis);
        dfs(i);
    }
    int sum = 0;
    for (int i = 1; i <= n; i++) {
        if (op[i] != -1 ) sum ++ ;
    }
    return sum ;
}
int main() {
	ios::sync_with_stdio(0) , cin.tie(0) , cout.tie(0);
	cin >> t;
    while (t --) {
        cin >> n >> m ;
        memset(f , 0 , sizeof f );
        memset(g , 0 , sizeof g);
        for (int i = 1 ; i <= n ; i ++) f[i][i] = 1;
        for ( int i = 1 ; i <= m ; i ++ ) {
        	int u , v ;
        	cin >> u >> v;
        	f[u][v] = 1;
		}
		for ( int k = 1; k <= n ; k ++) {
			for ( int i = 1; i <= n ; i ++ ) {
				for ( int j = 1 ; j <= n ; j ++ ) {
					if ( f[i][k] && f[k][j] ) f[i][j] = 1;
				}
			}
		}
		for (int i = 1; i <= n; i ++) {
            for (int j = 1; j <= n; j ++) {
                if (i != j && f[i][j]) g[i].push_back(j);
            }
        }
        cout << n - fun() << "\n";
    }
    return 0;
}
```

如果题解哪里有错，欢迎在讨论区留言或私信我。

如果听懂了，大家也不要吝啬自己的赞哦。
