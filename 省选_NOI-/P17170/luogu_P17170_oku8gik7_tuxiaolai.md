首先，我们简单转化一下题意。我们要给找 $n+m$ 个值，即 $yr_i$ 和 $yc_j$，使得 $yr_i \times yc_j = a_{i,j}$。

对于一个解 $y$ 和限制 $r$，有以下四种情况：
- $y=0$，此时显然不用操作。
- 二进制下 $y$ 的最高位比 $r$ 更高，此时无论如何都不可能由 $\le r$ 的数异或出 $y$。
- $y \le r$，此时显然只要一次操作即可。
- $y>r$，此时只要两次操作，即一次最高位，一次后面的几位。

没有大小限制的情况下找出一组解应该是 trivial 的，我们只要先让 $yr_1 = 0$，则 $yc_j = a_{1,j}$，$yr_i=a_{i,1} \oplus yc_1 = a_{i,2} \oplus yc_2 = ... = a_{i,m} \oplus yc_m$，其中一旦出现矛盾就是无解了。

当我们反转 $yr_1$ 的某一位数，则 $yc_i$ 都要跟着反转，于是 $yr_i$ 也都要跟着反转。说白了就是这 $n+m$ 个数必须同时反转某一位。

于是我们可以从高位开始一位位考虑是否要反转，且预定答案为 $n+m$，即每个数都是 1 次操作。

不难发现，如果一个数考虑到这一位之前，解已经和限制不同了，那么后面无论是否反转，这个数的操作次数都不会再变了。当前面几位解和限制都相同时，如果这一位选择是否反转后解和限制不同，则有以下情况：
- 解是 1，限制是 0，且限制的前面几位都是 0。这对应着解的最高位比限制的最高位更高，无解。
- 解是 1，限制是 0，但限制的前面几位有是 1。这对应着解 $>$ 限制，则答案 +1。
- 解是 0，限制是 1，这对应着解 $\le$ 限制，答案不变。

这一位反转后解和限制是否相同可以转化成当前解和限制异或后是否为 1。

于是，我们将这个前面找到的 $y \oplus r$ 插入到字典树中。这样我们在字典树上从根开始找一天路径就相当于选择每一位是否反转。

按照前面的三种情况，给每个节点一个值 $f$，插入时若 $r$ 的这一位为 0，则根据 $r$ 的前几位是否有 1 让兄弟节点的 $f$ 值 +1，或设为 $inf$，分别对应解 $>$ 限制和无解的情况。

由于值只会在反转情况与异或值不同的第一位变化，就可以完美解决后面不再需要考虑的问题。

另外，为了解决解为 0 则不用操作，我们只要插入 $y$ 并在结尾节点的 $f$ 值 -1，即反转情况和原来的解相同，使得解变成 0。

最后只要从根节点出发找到一条 $f$ 值和最小的完整路径即可

附上代码：
```cpp
// ^_~ Accepted  
// All-Kill Automaton   RP++  
// [AC] WA CE RE TLE MLE...  
  
#include <bits/stdc++.h>  
using namespace std;  
using ll = long long;  
  
const int N = 5e4 + 10, B = 35;  
  
bool b(int x, int hb) {  
    return x & (1 << hb);  
}  
  
struct Trie {  
    int tr[(N << 2) * 31][2];  
    int cnt;  
    int dp[(N << 2) * 31];  
    int ans;  
  
    void init() {  
        cnt = 0;  
        tr[0][0] = tr[0][1] = 0;  
        dp[0] = 0;  
        ans = 1e9;  
    }  
  
    int ch(int p, bool c) {  
        if (!tr[p][c]) {  
            tr[p][c] = ++cnt;  
            tr[cnt][0] = tr[cnt][1] = 0;  
            dp[cnt] = 0;  
        }  
        return tr[p][c];  
    }  
  
    void insert(int r, int y) {  
        int h = r ^ y;  
        int p = 0;  
        bool flag = false;  
        for (int i = 30; i >= 0; i--) {  
            int u = b(h, i);  
            if (b(r, i)) {  
                flag = true;  
            }  
            if (!b(r, i)) {  
                if (dp[ch(p, u ^ 1)] != 1e9) {  
                    if (flag) {  
                        dp[ch(p, u ^ 1)]++;  
                    } else {  
                        dp[ch(p, u ^ 1)] = 1e9;  
                    }  
                }  
            }  
            p = ch(p, u);  
        }  
        p = 0;  
        for (int i = 30; i >= 0; i--) {  
            int u = b(y, i);  
            p = ch(p, u);  
        }  
        if (dp[p] != 1e9) {  
            dp[p]--;  
        }  
    }  
  
    void dfs(int p, int res) {  
        if (!tr[p][0] || !tr[p][1]) {  
            ans = min(ans, res);  
        }  
        if (tr[p][0] && dp[tr[p][0]] != 1e9) {  
            dfs(tr[p][0], res + dp[tr[p][0]]);  
        }  
        if (tr[p][1] && dp[tr[p][1]] != 1e9) {  
            dfs(tr[p][1], res + dp[tr[p][1]]);  
        }  
    }  
} trie;  
  
int T;  
  
int n, m;  
int r[N], c[N];  
  
int a[N];  
  
int yr[N], yc[N];  
  
int solve() {  
    cin >> n >> m;  
    for (int i = 1; i <= n; i++) {  
        cin >> r[i];  
    }  
    for (int i = 1; i <= m; i++) {  
        cin >> c[i];  
    }  
    yr[1] = 0;  
    bool flag = false;  
    for (int i = 1; i <= n; i++) {  
        for (int j = 1; j <= m; j++) {  
            cin >> a[j];  
            if (i == 1) {  
                yc[j] = a[j];  
            } else {  
                if (j == 1) {  
                    yr[i] = a[j] ^ yc[j];  
                } else {  
                    if ((yr[i] ^ yc[j]) != a[j]) {  
                        flag = true;  
                    }  
                }  
            }  
        }  
    }  
    if (flag) {  
        return -1;  
    }  
    trie.init();  
    for (int i = 1; i <= n; i++) {  
        trie.insert(r[i], yr[i]);  
    }  
    for (int i = 1; i <= m; i++) {  
        trie.insert(c[i], yc[i]);  
    }  
    trie.dfs(0, 0);  
    if (trie.ans == 1e9) {  
        return -1;  
    }  
    return n + m + trie.ans;  
}  
  
int main() {  
    ios_base::sync_with_stdio(false);  
    cin.tie(nullptr);  
    cout.tie(nullptr);  
  
    cin >> T;  
    while (T--) {  
        cout << solve() << '\n';  
    }  
  
    return 0;  
}
```
