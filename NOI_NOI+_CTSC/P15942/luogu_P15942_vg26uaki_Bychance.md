[Starrykiller](https://www.luogu.com.cn/user/235125) 大神犇犇里说这题能测了，于是来做一下。

考察一下这个染色方式，一个经典性质是每条从左下到右上的对角线上有且仅有只会有一个点被改动，并且这个改动的点是所谓**连通**，即每一个对角线改动的点都相邻于上一个对角线中改动的点。

考虑利用这两个非常强力的性质来传递信息。考虑在一条对角线中钦定一个点为哨兵点，即传递那个点被覆盖的信息，这个考虑哈希完成。具体地，由于**每一个对角线改动的点都相邻于上一个对角线中改动的点**，而我们又已知了上一条对角线中受改动的点，那么这条中受改动的点只会是两个相邻点中的一个，那么可以考虑,在这个哨兵点上记录这条对角线上所以偶/奇数位点中有多少个`A`，然后校验时查看是否满足这个性质就知道是在那个点被改了。

发现我们能利用的点数刚好是 $8 \times 8 - (2 \times 8 - 3) = 51$ 个，那稳了。

好写的吧。

哦哦哦写了才知道有点烦的这个对角线。

::::info[code]
```cpp
inline int f(char c) {
    if (c == 'A') return 0;
    return 1;
}
inline char g(int x) {
    if (x == 0) return 'A';
    return 'B';
}
std::vector<std::vector<int>> Azzurro(int N, int L, std::string S) {
    S.resize(51, 'A');
    int n = N;
    vector<vector<int>> ret(n, vector<int>(n, 0));
    int cur = 0; ret[0][0] = f(S[0]);
    rep(i, 1, n - 1) {
        int s = 0;
        rep(j, 0, i - 1) {
            ret[i - j][j] = f(S[++cur]);
            if ((j & 1) == (i & 1))
                s += ret[i - j][j];
        }
        ret[0][i] = s & 1;
    } 
    rep(j, 1, n - 2) {
        int s = 0;
        per(i, n - 1, j + 1) {
            ret[i][j + n - i - 1] = f(S[++cur]);
            if ((j & 1) == (i & 1))
                s += ret[i][j + n - i - 1];
        }
        ret[j][n - 1] = s & 1;
    }
    ret[n - 1][n - 1] = f(S[++cur]);
    return ret;
}
std::string Bordeaux(int N, int L, std::vector<std::vector<int>> T) {
    int n = N;
    string ret;
    ret += g(T[0][0] ^ 1);
    int ii = 0, jj = 0;
    rep(i, 1, n - 1) {
        int s = 0;
        rep(j, 0, i - 1) if ((j & 1) == (i & 1)) s += T[i - j][j];
        s &= 1;
        if (s != T[0][i]) {
            if ((jj & 1) == (i & 1)) ++ii;
            else ++jj;
        } else {
            if ((jj & 1) == (i & 1)) ++jj;
            else ++ii;
        }
        rep(j, 0, i - 1) {
            int pi = i - j, pj = j;
            if (pi == ii && pj == jj) ret += g(T[pi][pj] ^ 1);
            else ret += g(T[pi][pj]);
        }
    } 
    rep(j, 1, n - 2) {
        int s = 0;
        per(i, n - 1, j + 1) if ((j & 1) == (i & 1)) s += T[i][j + n - i - 1];
        s &= 1;
        if (s != T[j][n - 1]) {
            if ((jj & 1) == ((n - 1) & 1)) ++ii;
            else ++jj;
        } else {
            if ((jj & 1) == ((n - 1) & 1)) ++jj;
            else ++ii;
        }
        per(i, n - 1, j + 1) {
            int pi = i, pj = j + n - i - 1;
            if (pi == ii && pj == jj) ret += g(T[pi][pj] ^ 1);
            else ret += g(T[pi][pj]);
        }
    }

    ret += g(T[n - 1][n - 1] ^ 1);
    ret.resize(L);
    return ret;
}
```
::::
