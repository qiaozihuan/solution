[题目传送门](https://www.luogu.com.cn/problem/P8657)
### 前置知识点
- [图上随机游走](https://oi-wiki.org/graph/graph-random-walk/)
- 高斯消元
### 形式化题意

有一个 $n$ 个点，$m$ 个点的无向图，从每个点出发沿着边走，对于每个点等概率走向除去来的边之外所有的连边，求对于每个点回到原点最长期望经过多少条边。

**注意：一条边可以被经过多次，且经过多次后依旧可以被计数。**

### 思路
令 $x_{u\to v}$ 表示经过从 $u$ 到 $v$ 的一条有向边最长过多少条边可以回到 $u$。

令 $node(u)$，表示 $u$ 所有邻接点的集合，$out(u)$ 表示 $u$ 所有出边的数量。

根据图上游走问题的对应公式，我们尝试建立关于 $x_{u\to v}$ 的方程。

- 若 $u=v$，则 $x_{u\to v}=0$。
- 若 $u\ne v$，则 $x_{u\to v}=1+\sum\limits_{w\in node(v),w\ne u} \frac{1}{out(v)-1}\times x_{v \to w}$

将上述方程变为高斯消元的一般形式：
$x_{u\to v}-\sum\limits_{w\in node(v),w\ne u} \frac{1}{out(v)-1}\times x_{v \to w}=1$

然后高斯消元求解即可。

**注意：对于每个点，我们要加上其每个出边的方程，然后取平均数输出。**
### 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
const int M= 450; 
const double EPS = 1e-12;
int n, m;
vector<int> e[25]; 
int deg[25];
int idx[25][25]; 
int cnt = 0;
double a[M][M];
vector<pair<int, int>> edges;
void gs(int xian) 
{
    for (int r = 0, i = 0; r < xian && i < xian; r++,i++) 
    {
        int max_i = i;
        for (int k = i + 1; k < xian; ++k )
        {
            if (fabs(a[k][r]) > fabs(a[max_i][r])) 
            {
                max_i = k;
            }
        }
        if (max_i != i)
        {
        	swap(a[i],a[max_i]);
        }
        double div = a[i][r];
        for (int j = r; j <= xian; j++) 
        {
            a[i][j] /= div;
        }
        for (int k = 0; k < xian; k++) 
        {
            if (k != i && fabs(a[k][r]) > EPS) 
            {
                double factor = a[k][r];
                for (int j = r; j <= xian; j++)
                {
                    a[k][j] -= factor * a[i][j];
                }
            }
        }
    }
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    for (int i = 0; i < m; i++) 
    {
        int u, v;
        cin >> u >> v;
        e[u].push_back(v);
        e[v].push_back(u);
        deg[u]++;
        deg[v]++;
        edges.push_back({u, v});//加边
    }
    cnt = 0;
    for (int u = 1; u <= n; u++)
    {
        for (int v : e[u]) 
		{
            idx[u][v] = cnt++;//编号
        }
    }
    for(int i=1;i<=400;i++)
    {
		for(int j=1;j<=400;j++)
		{
			a[i][j]=0.0;//初始化
		}
	}
    for (int S = 1; S <= n; S++) 
    {
        for (int u = 1; u <= n; u++)
        {
            for (int v : e[u]) 
            {
                int b = idx[u][v];
                if (v == S) 
                {
                    a[b][b] = 1.0;
                    a[b][cnt] = 0.0; 
                } 
                else 
                {
                    a[b][b] = 1.0; 
                    a[b][cnt] = 1.0; 
                    double prob = 1.0 / (deg[v] - 1);//期望
                    for (int w : e[v]) 
                    {
                        if (w == u) 
                        {
                            continue; 
                        }
                        int next_idx = idx[v][w];
                        a[b][next_idx] -= prob;//方程建立
                    }
                }
            }
        }
        gs(cnt);
        double ans = 0.0;
        for (int v : e[S]) 
        {
            ans += (1.0 + a[idx[S][v]][cnt]);
        }
        ans /= deg[S];//处理结果
        printf("%.12f\n",ans);
    }
    return 0;
}

```
