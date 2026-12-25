非常经典的题目，来点 $O(n^3)$ 做法。

注意到这种题目相当于在一个 $n\times m$ 的网格图上寻找完美匹配方案数，而二分图的完美匹配方案数计数是 #P-complete 的（比 NP-complete 还难）。但是由于它是平面图，所以可以用 FKT 算法做到 $O(V^3)$（注意这里的 $V$ 是总点数，所以应该是 $O(n^6)$ 的，但是这里的瓶颈是最后一步的求行列式，所以其实可以使用主元法优化到 $O(n^3)$，但是这么做太复杂了，这里不展开叙述）。

上面的话旨在表述，$n\times m$ 的网格图上求完美匹配方案数存在多项式时间做法，而下面将会介绍一种不需要使用 FKT 算法的做法，时间复杂度 $O(n^3)$。

如果 $n$ 和 $m$ 均为奇数，答案为 $0$；否则不妨设 $m$ 为偶数。

我们将其黑白染色，容易发现一条边连接的一定是一个黑点和一个白点（这是因为网格图是二分图）。将白点放在左部点，黑点放在右部点，左右两边均有 $\frac{n\times m}{2}$ 个点。

二分图完美匹配计数可以通过转换为积和式来计算，相当于计算一个长宽均为 $\frac{n\times m}{2}$ 的矩阵 $A$ 的积和式。

下面是一些帮助理解的例子：

![](https://cdn.luogu.com.cn/upload/image_hosting/2j6gk0uh.png)

积和式难以计算，但是实际上，我们有一个结论：将上下连接的点（例如 $A_{1,3}$、$A_{3,5}$、$A_{4,2}$……）的权值从 $1$ 改为虚数 $i$，这么计算的行列式就是积和式了。

例如，将上面的矩阵改为：
$$
A=\begin{pmatrix}
1&0&i&0&0&0\\
1&1&0&i&0&0\\
i&0&1&1&i&0\\
0&i&0&1&0&i\\
0&0&i&0&1&0\\
0&0&0&i&1&1\\
\end{pmatrix}
$$
这样计算行列式就可以计算出原矩阵的积和式了。

看起来有一些抽象，我们来证明一下：

首先，考虑原矩阵积和式的意义，假设积和式目前算到的是排列 $p$，我们将同一个编号的黑点连向白点，然后再将每一个 $i$ 连向对应的 $p_i$，原图就变成了若干个环。

以上图最后一个例子为例：

![](https://cdn.luogu.com.cn/upload/image_hosting/berjgvj6.png)

注意到：

1. 对于 $p_i$ 形成的置换环，要么是一个自环，要么是一个偶环；
2. 每个环竖直边个数要么是 $0$（这种情况下明显是一个自环），要么除以 $2$ 后是一个奇数；

考虑算行列式时什么时候会算错。因为行列式有一个逆序对个数，有一个经典结论是「长度为偶数的置换环逆序对数量为奇数」，那么注意到这里对于每个非自环的置换环，都会对答案产生 $-1$ 的贡献，那么我们把这个贡献乘回来不就行了？如果是一个自环，那么是没有竖直边的，自然不会算上 $i$ 的贡献，这里是正常贡献；而如果不是自环，那么就会产生 $i^{\text{竖直边数量}}$ 的贡献，而竖直边数量除以 $2$ 之后是一个奇数，那么自然就是产生 $-1$ 的贡献，所以计算行列式就等于算原矩阵的积和式了。

可以给定一个大模数 $P$，那么 $i$ 可以是 $P$ 的二次剩余。

现在我们做到了 $O(V^3)$，即 $O(n^6)$。

接下来我们发现这个矩阵非常的稀疏，每行最多 $4$ 个元素。我们使用主元法来计算这个矩阵的行列式。

我们发现第 $(i,j)$ 行（你应该知道行的编号是一个二元组）连向了 $(i-1,j)$、$(i+1,j)$、$(i,j)$、（$(i,j-1)$ 或 $(i,j+1)$，这个要取决 $i$ 的奇偶性），那么我们从上到小将这个矩阵消元，假设当前这一行的 $(i-1,j)$、$(i,j)$、（$(i,j-1)$ 或 $(i,j+1)$） 已经被消完了，只剩下了 $(i+1,j)$（为什么前面三个被消完了详见后文），那么就将 $(i+1,j)$ 拿去消这一列有值的行（例如 $(i+2,j)$ 之类的），那么你应当理解为什么前文说前三个元素都被消完了。

但是你消元的时候会将列 $(1,1)\sim(1,m/2)$ 也加上去，此时我们只储存这些位置的值。然后我们发现这么消元完后行 $(1,1)\sim (n-1,m/2)$ 都只有前 $(1,1)\sim (1,m/2)$ 列和后面唯一一列有值，最后 $(n,1)\sim(n,m/2)$ 行只有前面 $(1,1)\sim(1,m/2)$ 列有值。我们发现因为 $(2,1)\sim (n,m/2)$ 这些列都只有 $(1,1)\sim (n-1,m/2)$ 这些行中的一个行有值，所以前 $(1,1)\sim (n-1,m/2)$ 行的取值其实已经确定了，最后只剩下最后 $(m/2)\times (m/2)$ 的矩阵，暴力计算行列式即可，别忘了最后需要乘上前面已经确定位置的逆序对。

现在我们做到了 $O(n^3)$。

代码实现中，取 $P=10\,000\,000\,000\,037,i=1\,460\,662\,301\,060$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
constexpr ll P = 10000000000037ll, I = 1460662301060ll;
constexpr int N = 310;
inline ll add(ll x, ll y) { if (x + y >= P) return x + y - P; return x + y; }
inline ll sub(ll x, ll y) { if (x - y < 0) return x - y + P; return x - y; }
inline ll mul(ll x, ll y) { return (__int128)1 * x * y % P; }
inline void Add(ll& x, ll y) { x = add(x, y); }
inline void Sub(ll& x, ll y) { x = sub(x, y); }
inline void Mul(ll& x, ll y) { x = mul(x, y); }
inline ll qpow(ll x, ll y = P - 2) {
    ll z = 1;
    while (y) {
        if (y & 1) z = mul(z, x);
        x = mul(x, x);
        y >>= 1;
    }
    return z;
}

int n, m, mm, O[N][N], c[N], d[N];
ll a[N * N][N];                    // n * m / 2 行，每行的前 m / 2 列
vector<pair<ll, ll>> b[N * N];    // 每行剩下的值
__int128 A[N][N];
ll ans;

// 对第 x 行第 y 列加上值 v
void upd(ll x, ll y, ll v) {
    if (y < mm) Add(a[x][y], v);
    else b[x].emplace_back(y, v);
}

// 计算逆序对
int solve(int l, int r) {
    if(l >= r) return 0;
    
    int mid = (l + r) >> 1;
    int res = 0;
    (res += solve(l, mid)) &= 1;
    (res += solve(mid + 1, r)) &= 1;
    
    int pos1 = l, pos2 = mid + 1;
    for(int i = l; i <= r; i++) {
        if(pos1 > mid) {
            d[i] = c[pos2++];
        } else if(pos2 > r) {
            d[i] = c[pos1++];
        } else if(c[pos1] > c[pos2]) {
            d[i] = c[pos1++];
            (res += r - pos2 + 1) &= 1;
        } else {
            d[i] = c[pos2++];
        }
    }
    
    for(int i = l; i <= r; i++) {
        c[i] = d[i];
    }
    return res;
}

// 计算行列式
void det() {
    for (int i = 0; i < mm; i++) {
        for (int j = i + 1; j < mm; j++) {
            while (A[j][i]) {
                __int128 t = A[i][i] / A[j][i];
                for (int k = 0; k < mm; k++) {
                    A[i][k] = (A[i][k] - t * A[j][k] % P) % P;
                }
                swap(A[i], A[j]);
                ans = sub(0, ans);
            }
        }
        A[i][i] = (A[i][i] % P + P) % P;
        ans = mul(ans, A[i][i]);
    }
}

int main() {
    while (1) {
        scanf("%d %d", &n, &m);
        if (n == 0 && m == 0) return 0;
        if (n % 2 == 1 && m % 2 == 1) {
            printf("0\n");
            continue;
        }
        if (m % 2 != 0) swap(n, m);
        mm = m / 2;

        for (int i = 0; i < n * mm; i++) for (int j = 0; j < mm; j++) a[i][j] = 0;
        for (int i = 0; i < n * mm; i++) b[i].clear();
        for (int i = 0; i < mm; i++) for (int j = 0; j < mm; j++) A[i][j] = 0;
        ans = 1;

        for (int i = 0; i < n; i++) for (int j = 0; j < mm; j++) O[i][j] = i * mm + j;
        
        // 构建矩阵 A
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < mm; j++) {
                if (i) upd(O[i][j], O[i - 1][j], I);
                if (i + 1 < n) upd(O[i][j], O[i + 1][j], I);
                upd(O[i][j], O[i][j], 1);
                if (i % 2 == 0 && j) upd(O[i][j], O[i][j - 1], 1);
                if (i % 2 == 1 && j + 1 < mm) upd(O[i][j], O[i][j + 1], 1);
            }
        }
        
        // 消元操作
        for (int i = 0; i < n - 1; i++) {
            for (int j = 0; j < mm; j++) {
                auto x = b[O[i][j]];
                b[O[i][j]].clear();
                for (auto [p, v] : x) if (v) b[O[i][j]].emplace_back(p, v);
                
                // 不出意外，经过上面的消元后，后面的列只剩下 O[i+1][j] 有值
                assert(b[O[i][j]].size() == 1 && b[O[i][j]][0].first == O[i + 1][j]);
                
                // 使得 O[i+1][j] 为 1
                ans = mul(ans, b[O[i][j]][0].second);
                ll inv = qpow(b[O[i][j]][0].second);
                b[O[i][j]][0].second = 1;
                for (int k = 0; k < mm; k++) Mul(a[O[i][j]][k], inv);
                
                // 可能包含这一列的行，懒得判断奇偶性了，5种可能全部加进去
                vector<int> choose{O[i + 1][j]};
                if (j) choose.push_back(O[i + 1][j - 1]);
                if (j + 1 < mm) choose.push_back(O[i + 1][j + 1]);
                if (i + 2 < n) choose.push_back(O[i + 2][j]);
                
                for (int u : choose) {
                    ll val = 0;
                    for (auto &[p, v] : b[u]) if (p == O[i + 1][j]) val = v, v = 0;
                    for (int k = 0; k < mm; k++) Sub(a[u][k], mul(a[O[i][j]][k], val));
                }
            }
        }

        for (int i = 0; i < n - 1; i++) {
            for (int j = 0; j < mm; j++) {
                c[O[i][j]] = b[O[i][j]][0].first;
                ans = mul(ans, b[O[i][j]][0].second);
            }
        }

        if (solve(0, (n - 1) * mm - 1)) ans = sub(0, ans);
        if (mm * (n - 1) * mm % 2 == 1) ans = sub(0, ans);        // 逆序对数量还有可能是前面 (n-1)*mm 贡献到后面 mm 的

        for (int i = 0; i < mm; i++) {
            for (int j = 0; j < mm; j++) {
                A[i][j] = a[O[n - 1][i]][O[0][j]];
            }
        }
        det();

        printf("%lld\n", ans);
    }
}
```

拓展阅读：

- [Counting perfect matchings in grids and planar graphs - Algonotes](https://www.algonotes.com/en/counting-matchings/)；
- [如何在 n^3 内计算网格图完美匹配计数取模大质数 - Aleph1022](https://www.luogu.com/article/53zp2t5t)；
- [平面图完美匹配计数 - command_block](https://www.luogu.com/article/e8blsin6)。
