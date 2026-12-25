赛时想到了一个比较好写的分类讨论做法，可惜最后一个细节写错了，导致直接爆零了。

先预处理出一个点左上和右上能延伸的最大长度，称为 $L_{i, j}, R_{i, j}$。那么 $(i, j)$ 处极大的 V 形大小即为 $L_{i, j}+R_{i, j}-1$。

考虑对两个 V 形的形态及位置进行分类：
- 相交：
    - 此时整体的形状一定是一个 W 形。我们考虑枚举 W 形中间的那个凸起，那么两侧就变成了一个 V 形，可以通过预处理左 V 的斜向前缀最大值和右 V 的斜向前缀最大值得出。注意中间的凸起 $(i, j)$ 还可以任意往两侧延伸，所以还要加上 $\max\{L_{i, j}, R_{i, j}\}$。
- 不交：
    - 若两个 V 的拐点 $(x_1, y_1), (x_2, y_2)$ 满足 $x_1+y_1\not\equiv x_2 + y_2 \pmod 2$，那么它们一定不交。于是预处理 $x+y$ 两种奇偶性对应的最大 V 即可。先把这种情况判掉。
    - 一个 V 内套了另一个 V。此时预处理 $(i, j)$ 向上延伸出的三角形内，V 大小的最大值即可。这个可以通过递推求解。
    - 两个 V 在延长线上可能相交，但是实际是不交的。此时假设左 V 的拐点为 $(i, j)$，那么 V 的右终点坐标为 $(i - R_{i, j} + 1, j + R_{i, j} + 1)$。令 $X_R =i - R_{i, j} + 1, Y_R = j + R_{i, j} + 1$。若靠右 V 的拐点是 $(x, y)$，且右 V 左端点的纵坐标不高于左 V 右端点的纵坐标，那么二者不交，当且仅当 $X_R - Y_R\ge x - y$。于是预处理桶内后缀最大值维护这种情况即可。对于纵坐标关系相反的情况，则倒着做一遍即可。

时间复杂度 $O(nm)$。

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const int N = 3e3 + 5;
const int inf = 0x3f3f3f3f;
int n, m, lv[N][N], rv[N][N], ans = 0, jimx = -inf, oumx = -inf, VL[N][N], VR[N][N], f[N][N], gsuf1[2 * N], gsuf2[2 * N], gpre1[2 * N], gpre2[2 * N], g[N][N];
bitset<N> blk[N];

void init() {
    memset(lv, -0x3f, sizeof(lv));
    memset(rv, -0x3f, sizeof(rv));    
    memset(VL, -0x3f, sizeof(VL));
    memset(VR, -0x3f, sizeof(VR));
    memset(f, -0x3f, sizeof(f));
}

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    init();
    cin >> n >> m;
    for(int i = 1; i <= n; i++) {
        for(int j = 1; j <= m; j++) {
            char c;
            cin >> c;
            blk[i][j] = (c - '0');
        }
    }
    for(int i = 1; i <= n; i++) {
        for(int j = 1; j <= m; j++) {
            if(!blk[i][j]) continue;
            lv[i][j] = max(0, lv[i - 1][j - 1]) + 1;
        }
    }
    for(int i = 1; i <= n; i++) {
        for(int j = 1; j <= m; j++) {
            if(!blk[i][j]) continue;
            rv[i][j] = max(0, rv[i - 1][j + 1]) + 1;
        }
    }

    for(int i = 1; i <= n; i++) {
        for(int j = 1; j <= m; j++) {
            if((i + j) & 1) jimx = max(jimx, lv[i][j] + rv[i][j] - 1);
            else oumx = max(oumx, lv[i][j] + rv[i][j] - 1);
            ans = max(ans, lv[i][j] + rv[i][j] - 1);
            f[i][j] = max(-inf, lv[i][j] + rv[i][j] - 1);
            int Llen = lv[i][j], Rlen = rv[i][j];
            if(Llen <= 0 || Rlen <= 0) continue;
            
            int NX = i - Rlen + 1, NY = j + Rlen - 1;
            gsuf1[NX - NY + N] = max(gsuf1[NX - NY + N], Llen + Rlen - 1);
            NX = i - Llen + 1, NY = j - Llen + 1;
            gsuf2[NX + NY] = max(gsuf2[NX + NY], Llen + Rlen - 1);
        }
    }

    for(int i = 1; i < 2 * N; i++) {
        gpre1[i] = max(gpre1[i], gpre1[i - 1]);
        gpre2[i] = max(gpre2[i], gpre2[i - 1]);
    }

    for(int i = 2 * N - 2; i >= 0; i--) {
        gsuf1[i] = max(gsuf1[i + 1], gsuf1[i]);
        gsuf2[i] = max(gsuf2[i + 1], gsuf2[i]);
    }

    ans = max(ans, jimx + oumx);
    
    for(int i = n; i >= 1; i--) {
        for(int j = 1; j <= m; j++) {
            if(!blk[i][j]) continue;
            VL[i][j] = max(VL[i][j], VL[i + 1][j - 1] + 1);
            VL[i][j] = max(VL[i][j], lv[i + 1][j - 1]);

            VR[i][j] = max(VR[i][j], VR[i + 1][j + 1] + 1);
            VR[i][j] = max(VR[i][j], rv[i + 1][j + 1]);
        }
    }

    for(int i = 1; i <= n; i++) {
        for(int j = 1; j <= m; j++) {
            if(!blk[i][j]) continue;
            ans = max(ans, VL[i][j] + VR[i][j] + max(lv[i][j], rv[i][j]));
        }
    }
    
    for(int i = 1; i <= n; i++) {
        for(int j = 1; j <= m; j++) {
            if(blk[i][j]) {
                ans = max(ans, f[i][j] + f[i - 1][j]);
                int Llen = lv[i][j], Rlen = rv[i][j];
                ans = max(ans, f[i][j] + f[i - Llen][j - Llen]);
                ans = max(ans, f[i][j] + f[i - Rlen][j + Rlen]);     
                int NX = i, NY = j;
                ans = max(ans, f[i][j] + gsuf1[NX - NY + N + 1]);
                ans = max(ans, f[i][j] + gsuf2[NX + NY + 1]);                           
            }

            f[i][j] = max(f[i][j], f[i - 1][j - 1]);
            f[i][j] = max(f[i][j], f[i - 1][j]);
            f[i][j] = max(f[i][j], f[i - 1][j + 1]);
        }
    }

    cout << ans;
    return 0;
}
```
