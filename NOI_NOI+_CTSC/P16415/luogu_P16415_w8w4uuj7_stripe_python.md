赛时会判定了，但是机房里出了一些大事，导致没心情计数了。

> 给出一个长为 $n$ 的 01 串 $S$。你可以执行任意次操作，将邻项做 $\text{NOR}$ 运算合并，求最终可以得到的 01 串数目，对 $998244353$ 取模。
>
> 多测，$\sum n \le 10^6$，2 秒，512 MB。

考虑我们怎么做 $O(2^n \times \text{poly}(n))$，也就是枚举最终的串 $T$ 然后判定 $S \to T$ 是否合法。

如果我们能找到一种划分方式，将 $S$ 划分为 $|T|$ 个非空子串，使得子串内经过 $\text{NOR}$ 合并以后可以变成 $0$ 或 $1$，$T$ 就是合法的。$\text{NOR}$ 运算没啥性质，考虑打表观察结构。

::::info[打表代码]
```cpp line-numbers
int n;
set<int> st;
int nor(int a, int b) {return a == 0 && b == 0;}
void dfs(vector<int> a) {
    if (a.size() == 1) return st.emplace(a[0]), void();
    for (int i = 1; i < (int)a.size(); i++) {
        vector<int> b(a.begin(), a.end());
        b[i - 1] = nor(a[i], a[i - 1]);
        b.erase(b.begin() + i);
        dfs(b); 
    }
}

void _main() {
    cin >> n;
    vector<int> a(n);
    for (int s = 0; s < (1 << n); s++) {
        for (int i = 0; i < n; i++) a[i] = s >> i & 1;
        st.clear(), dfs(a);
        for (int i = 0; i < n; i++) cerr << a[i];
        cerr << ": ";
        for (int i : st) cerr << i << ' ';
        cerr << endl;
    }
} 
```
::::

根据打表的结果，在 $n \ge 4$ 时所有串都能变成 $0$ 和 $1$，而无法变换的子串只有如下 $10$ 个：

- 不能变成 $0$：`1`、`00`、`010`；
- 不能变成 $1$：`0`、`01`、`10`、`11`、`000`、`101`、`111`。

所以判定就随便做了，比如做可行性 DP，转移由上面提到的 $10$ 种情况分别判掉，可以获得一个多项式复杂度的判定方法。

计数其实也不难，考虑从右到左匹配 $S$，那么我们需要维护一个合法分隔点的集合 $A$，每个 $i \in A$ 都表示 $T$ 的当前后缀可以变换为 $S_{[i+1,n]}$。

当我们添加字符 $c$ 时，新的集合 $A'$ 由 $A$ 转移而来，此时 $i \in A'$ 当且仅当 $\exists j \in A, S_{[i+1,j]}$ 可以变换为 $c$。此时将 $f_A$ 转移到 $f_{A'}$。

当 $0 \in A$ 时，说明 $T$ 可以匹配整个串，我们就将 $f_A$ 计入答案。初值 $f_{\varnothing}=1$。

上面提到的观察允许我们用 $O(n)$ 的复杂度维护 $A$。可以将 $A$ 的信息一个二元组 $(m,X)$ 唯一表示：

- $m=\max A$，表示最右分隔点；
- $X=A \cap [m-3,m]$，因为 $\le m-4$ 的分隔点必然合法，所以只需维护长度 $\le 3$ 的子串，直接状压存下，状态数为 $2^4=16$。

因此，用二元组 $(m,X)$ 即可表示一个集合 $A$，并且转移到的 $(m',X')$ 必然有 $m'<m$，故 dp 无后效性。$X \to X'$ 的过程需要把 $10$ 种情况都编码进去计算，代码有点难写。

复杂度 $O(n)$，状态数带 $16$ 倍常数，转移带 $10$ 倍常数，实现不好可能会被卡常。

```cpp line-numbers
const int N = 2e5 + 5;
int n;
char s[N];
mint f[16][N];  // f[X][m]

bool chk(int c, int l, int r) {
    if (l > r || l < 1 || r > n) return false;
    int len = r - l + 1;
    if (c == 0) {
        if (len == 1) return s[l] != '1';
        if (len == 2) return s[l] != '0' || s[l + 1] != '0';
        if (len == 3) return s[l] != '0' || s[l + 1] != '1' || s[l + 2] != '0';
    } else {
        if (len == 1) return s[l] != '0';
        if (len == 2) {
            if (s[l] == '0' && s[l + 1] == '1') return false;
            if (s[l] == '1' && s[l + 1] == '0') return false;
            if (s[l] == '1' && s[l + 1] == '1') return false;
        }
        if (len == 3) {
            if (s[l] == '0' && s[l + 1] == '0' && s[l + 2] == '0') return false;
            if (s[l] == '1' && s[l + 1] == '0' && s[l + 2] == '1') return false;
            if (s[l] == '1' && s[l + 1] == '1' && s[l + 2] == '1') return false;
        }
    }
    return true;
}
pair<int, int> nxt(int m, int x, int c) {
    bitset<10> b;
    for (int k = 0; k < 4; k++) {
        if (!(x >> k & 1)) continue;
        int i = m - k;
        if (i < 0) continue;
        if (chk(c, i, i)) b[k] = 1;
        if (chk(c, i - 1, i)) b[k + 1] = 1;
        if (chk(c, i - 2, i)) b[k + 2] = 1;
    }
    int m0 = -1, x0 = 0;
    for (int i = m - 1; i >= m - 4; i--) {
        if (i < 0) continue;
        if (i <= m - 4 || b[m - 1 - i]) {
            m0 = i; break;
        }
    }
    if (m0 == -1) return make_pair(-1, -1);
    for (int k = 0; k < 4; k++) {
        int i = m0 - k;
        if (i < 0) continue;
        if (i <= m - 4 || b[m - 1 - i]) x0 |= (1 << k);
    }
    return make_pair(m0, x0);
}

void _main() {
    cin >> n >> (s + 1);
    for (int x = 0; x < 16; x++) fill(f[x], f[x] + n + 1, 0);
    f[1][n] = 1; mint res = 0;
    for (int m = n; m >= 1; m--) 
        for (int x = 0; x < 16; x++) 
            for (int c : {0, 1}) {
                auto [m0, x0] = nxt(m, x, c);
                if (m0 == -1) continue;
                f[x0][m0] += f[x][m];
                if (m0 >= 4 || (x0 >> m0 & 1)) res += f[x][m];
            }
    cout << res << '\n';
} 
```
