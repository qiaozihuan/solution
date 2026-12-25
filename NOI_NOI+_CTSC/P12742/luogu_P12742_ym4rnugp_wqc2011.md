[传送门](https://www.luogu.com.cn/problem/P12742)

### 思路
我们设有三个数组：
1. $z_{i,j,k}$：从点 $i$ 出发走到点 $j$ 恰好经过 $k$ 条边的方案数；
2. $s_{i,j,k}$：从点 $i$ 出发且期间不经过点 $i$ 和点 $j$ 最后走回点 $i$ 恰好经过 $k$ 条边的方案数；
3. $q_{i,j,k}$：从点 $i$ 出发且期间不经过点 $i$ 和点 $j$ 最后走回点 $j$ 恰好经过 $k$ 条边的方案数。

这其中，$z$ 的转移最简单，即：
$$\begin{cases} \sum^{n}_{i=1} z_{i,i,0} = 1 \\ z_{i,j,k} = \sum z_{i,f,k - 1} （\text{点} f \text{到点} j \text{有一条边}） \end{cases}$$
那么，我们的 $s$ 和 $q$ 数组又该如何如何转移呢？

正难则反，我们可以利用总方案数减去不合法的方案数得到合法的方案数，如下：
$$\begin{cases} \text{总方案数：} z_{i,i,k} （\text{在路径中可以经过} i \text{与} j）\\  \text{不合法的方案数：} \sum_{l = 1}^{k - 1} (s_{i,j,l} * z_{i,i,k - l} + q_{i,j,l} * z_{j,i,k - l}) \end{cases}$$
现在我们来解释一下为什么要这么做。

总方案数就不讲了，这容易得出。

不合法的方案数为之前走 $1$ 至 $k - 1$ 步时经过过点 $i$ 或点 $j$ 的方案数，而仔细思考一下我们的定义，这不正是我们的 $s$ 和 $q$ 数组吗？

我们可以枚举一下之前走多少步后第一次走回点 $i$ 或点 $j$。

这里的方案数就是 $s_{i,j,l}$ 和 $q_{i,j,l}$，而我们这时已经走到了点 $i$ 或点 $j$，即之后无论怎么走都不合法，所以我们还要乘上一个系数 $z_{i,i,k - l}$ 和 $z_{j,i,k - l}$ 就得到了不合法的方案数。

求 $q_{i,j,k}$ 也是同理。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 101;
const int maxm = 53;
const int inf = 1e9;
const int hs = 131;// 或 1331
//unsigned long long 
//cout << fixed << setprecision(3)
//cout << setw(5) << 
//continue
int z[maxn][maxn][maxm];//张
int s[maxn][maxn][maxm];//诗
int q[maxn][maxn][maxm];//琪
vector<int> v[maxn];
signed main(){
    //freopen("duel.in", "r", stdin);
    //freopen("duel.out", "w", stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int n, m, p;
    cin >> n >> m >> p;
    for(int i = 1;i <= m;i++){
    	int x, y;
    	cin >> x >> y;
    	v[x].push_back(y);
    }
    for(int i = 1;i <= n;i++) z[i][i][0] = 1;
    for(int f = 1;f <= 50;f++){
    	for(int i = 1;i <= n;i++){
    		for(int j = 1;j <= n;j++){
    			for(int to : v[j]){
    				z[i][to][f] += z[i][j][f - 1];
    				z[i][to][f] %= p;
                    // 求 z 数组
    			}
    			// cout << i << ' ' << j << ' ' << f << ' ' << z[i][j][f] << endl;
    		}
    	}
    }
    // cout << "fuck" << endl;
    for(int k = 1;k <= 50;k++){
	    for(int i = 1;i <= n;i++){
	    	for(int j = 1;j <= n;j++){
    			s[i][j][k] = z[i][i][k];
                // 注意初始化，s 是 z[i][i !!!!][k]，q 是 z[i][j !!!!][k]
    			q[i][j][k] = z[i][j][k];
                // 因为一个是从 i 出发走回 i，另一个是从 i 出发走到 j
    			for(int l = 1;l < k;l++){
    				s[i][j][k] = (s[i][j][k] - s[i][j][l] * z[i][i][k - l] % p + p) % p;
    				s[i][j][k] = (s[i][j][k] - q[i][j][l] * z[j][i][k - l] % p + p) % p;
    				q[i][j][k] = (q[i][j][k] - s[i][j][l] * z[i][j][k - l] % p + p) % p;
    				q[i][j][k] = (q[i][j][k] - q[i][j][l] * z[j][j][k - l] % p + p) % p;
    			}
    			// cout << i << ' ' << j << ' ' << k << ' ' << s[i][j][k] << ' ' << q[i][j][k] << endl;
    		}
    	}
    }
    int t;
    cin >> t;
    for(int i = 1;i <= t;i++){
    	int x, y, d;
    	cin >> x >> y >> d;
    	cout << q[x][y][d] << endl;
        // 答案就是 q 数组
    }
    return 0;
}
```
感谢阅读！
