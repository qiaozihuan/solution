## 题意

可以选任意点为根，非根点连一条花费为 $(x_i - x_j)^2$ 的边，形成一个内向树。对每个 $h$，求生成树的高度不高于 $h$ 时的最小花费。$n \le \color{red}{500}$

### 题解

套路化地，猜想每个子树是一个区间，这是因为如果有两个点交叉，交换一定更优。那么形成的树是二叉树，即根把子树分为左右两部分，我们可以把贡献拆开，强制要求一个区间的最左点或最右点为根，答案就是两个部分合起来。考虑定义状态 $f_{h, i, j}$ 和 $g_{h, i, j}$ 分别表示限制高度 $h$、左/右为根、只保留区间 $[i, j]$ 的最小花费，转移考虑 $f$ 的，另一部分对称。直接枚举 $k, l$ 分别表示根 $i$ 最右的孩子所代表的的区间 $[k, j]$ 和这个孩子 $l$，容易写出转移，如下：

$$
f_{h,i,j}=\min_{\;i<k\le l\le j\;}\left\{f_{h,i,k-1}+g_{h-1,k,l}+f_{h-1,l,j}+w(l,i)\right\}.
$$

容易发现先枚举 $l$，跟 $k$ 有关的部分是 $f_{h, i, k - 1} + g_{h - 1, k, l}$，可以转移是同时处理 $ft_{h, i, l} = \min f_{h, i, k - 1} + g_{h - 1, k, l}$。固定 $i$，$j$ 从小到大，先算 $ft/gt$，再算 $f/g$，就不用枚举 $k$ 了。

根据经验，总共有四个 $\text{dp}$ 数组，对四个数组分别打表发现决策点满足单调性，即对四个数组中任意一个，都有 $opt_{i, j - 1} \le opt_{i, j} \le opt_{i + 1, j}$，$opt_{i, j}$ 为 $\text{dp}$ 值转移而来的点，所以只需要枚举前后两个决策点中间的点。按区间长度 $d=j-i$ 分组，令 $A_i=opt[i][i+d-1]$，则 $opt[i+1][i+d]=A_{i+1}$。所以这一层长度 $d$ 的总枚举次数为 $\sum_i (A_{i+1}-A_i+1)=A_{n-d+1}-A_1+(n-d)=O(n)$。总时间复杂度 $O(n^3)$，滚掉 $h$ 这维，$O(n^2)$ 空间复杂度。

### 代码实现

```cpp
#include <vector>
void stations(std::vector<int> X);
void answer(std::vector<long long> Ans);
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 130;
const ll INF = 4e18;
ll x[N], f[2][N][N], g[2][N][N], gt[N][N], ft[N][N], w[N][N]; 
int optf[N][N], optg[N][N], optft[N][N], optgt[N][N];
int n;
void stations(std::vector<int> X) {
    n = (int)X.size();
    for (int i = 1; i <= n; i++) x[i] = X[i - 1];
    int nw = 0;
    for (int i = 1; i <= n; i++) {
    	f[nw][i][i] = g[nw][i][i] = 0;
    	for (int j = i + 1; j <= n; j++) f[nw][i][j] = g[nw][i][j] = INF;
    	for (int j = 1; j <= n; j++) {
    		w[i][j] = 1ll * (x[i] - x[j]) * (x[i] - x[j]);
    	}
    }
    vector<long long> Ans(n - 1);
    ll lans = 0, h = 1; 
    for (; h <= n / 2; h++) {
    	nw ^= 1;
    	for (int i = n; i >= 1; i--) {
    		for (int j = i; j <= n; j++) {
    			optf[i][j] = optg[i][j] = optgt[i][j] = optft[i][j] = i;
    			if (i == j) {
    				f[nw][i][j] = g[nw][i][j] = 0;
    				continue;
    			}
    			f[nw][i][j] = g[nw][i][j] = gt[i][j] = ft[i][j] = INF;
    			for (int l = optgt[i][j - 1]; l < j && l <= optgt[i + 1][j]; l++) {
    				if (f[nw ^ 1][i][l] + g[nw][l + 1][j] < gt[i][j]) {
    					gt[i][j] = f[nw ^ 1][i][l] + g[nw][l + 1][j];
    					optgt[i][j] = l;
    				}
    			}
    			for (int l = optft[i][j - 1]; l < j && l <= optft[i + 1][j]; l++) {
    				if (f[nw][i][l] + g[nw ^ 1][l + 1][j] < ft[i][j]) {
    					ft[i][j] = f[nw][i][l] + g[nw ^ 1][l + 1][j];
    					optft[i][j] = l;
    				}
    			}
    			for (int l = max(i + 1, optf[i][j - 1]); l <= optf[i + 1][j]; l++) {
    				if (ft[i][l] + f[nw ^ 1][l][j] + w[i][l] < f[nw][i][j]) {
    					f[nw][i][j] = ft[i][l] + f[nw ^ 1][l][j] + w[i][l];
    					optf[i][j] = l;
					}
    			}
    			for (int l = optg[i][j - 1]; l < j && l <= optg[i + 1][j]; l++) {
    				if (gt[l][j] + g[nw ^ 1][i][l] + w[j][l] < g[nw][i][j]) {
    					g[nw][i][j] = gt[l][j] + g[nw ^ 1][i][l] + w[j][l];	
    					optg[i][j] = l; 
    				}
    			}
    		}
    	}
    	ll ans = INF;
    	for (int i = 1; i <= n; i++) ans = min(ans, f[nw][i][n] + g[nw][1][i]);
    	lans = ans;
    	Ans[h - 1] = ans;
    }
    for (; h < n; h++) Ans[h - 1] = lans;
    answer(Ans);
}
```

写题解时最优解，估计很快就不是了
