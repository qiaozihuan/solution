下文中 $n,m$ 分别表示行数和列数。  
看到博弈，可以考虑 SG 函数。  
有一个明显的暴力做法：枚举在哪一行或哪一列操作，就能分成两个小矩形，直接递归下去，最后把这些小情况合并。$n$ 和 $m$ 同阶，加上记忆化后时间复杂度为 $O(n^5)$。因为数据范围很小，所以可以直接做。  
设 $f_x$ 表示矩形 $x$ 的 sg 值。可以得到 $f_x=\operatorname{mex}\{f_{x_1}\oplus f_{x_2}\}$，$x_1,x_2$ 表示 $x$ 经过一次合法操作后分成的两个小矩形。判断是不是合法操作，可以预处理出每个点向上和向左有多少个连续的 `.`。对于求 $\operatorname{mex}$，可以开一个数组，记录下每个数有没有出现过，因为一个矩阵最多有 $n+m$ 种不同的合法操作，所以只用开到 $2\times15=30$。  
题目要求先手必胜的第一步有多少种。可以枚举在整个矩形的第一步，如果这一步合法，并且这一步分出的两个小矩形的 sg 值的异或和等于 $0$，就把这一步算到答案里。  
一定要记得加记忆化，不然会 TLE。  
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5+5;
typedef pair<int, int> pii;
namespace tianyu{
    int sg[16][16][16][16];
    bool vis[16][16][16][16];
    char mp[16][16];
    int up[16][16], left[16][16], ans;
    int n, m;
    int get(int a, int b, int c, int d){
        if (a > c || b > d) return 0;
        if (vis[a][b][c][d]) return sg[a][b][c][d];
        bool v[30] = {};
        int cnt = 0;
        for (int i = a;i <= c;i++){
            auto [x, y] = pii{i, d};
            if (left[x][y] >= d - b){
                auto [gx, gy] = pii{get(a, b, i - 1, d), get(i + 1, b, c, d)};
                if ((gx ^ gy) <= 29) v[gx ^ gy] = 1;
                if (gx == gy){
                    cnt += d - b + 1;
                }
            }
        }
        for (int i = b;i <= d;i++){
            auto [x, y] = pii{c, i};
            if (up[x][y] >= c - a){
                auto [gx, gy] = pii{get(a, b, c, i - 1), get(a, i + 1, c, d)};
                if ((gx ^ gy) <= 29) v[gx ^ gy] = 1;
                if (gx == gy){
                    cnt += c - a + 1;
                }
            }
        }
        int res = 0;
        for (int i = 0;;i++) if (!v[i]){
            res = i;
            break;
        }
        if (a == 1 && b == 1 && c == n && d == m){
            if (res) ans = cnt;
        }
        vis[a][b][c][d] = 1;
        return sg[a][b][c][d] = res;
    }
    int testcase;
	void awa(){
        memset(vis, 0, sizeof vis);
        memset(up, 0, sizeof up);
        memset(left, 0, sizeof left);
        cin >> n >> m;
        ans = 0;
        for (int i = 1;i <= n;i++){
            for (int j = 1;j <= m;j++){
                cin >> mp[i][j];
                if (mp[i][j] == '#'){
                    up[i][j] = left[i][j] = -1;
                    continue;
                }
                if (i > 1 && mp[i - 1][j] != '#') up[i][j] = up[i - 1][j] + 1;
                if (j > 1 && mp[i][j - 1] != '#') left[i][j] = left[i][j - 1] + 1;
            }
        }
        get(1, 1, n, m);
        cout << "Case #" << ++testcase << ": " << ans << '\n';
	}
}
signed main(){
	int T = 1;
    cin >> T;
	while (T--) tianyu::awa();
	return 0;
}
```
