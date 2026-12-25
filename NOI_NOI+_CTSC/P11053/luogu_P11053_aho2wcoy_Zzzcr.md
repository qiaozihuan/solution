先给出结论：$\forall i,j\ge4,a_{i-1,j-1}=a_{i,j}$。

先忽略一些边界情况。假设 $a_{i,j}=1$，容易发现 $a_{i+1,j}=a_{i,j+1}=0$，即 $a_{i+1,j+1}=1$。换句话说：在大部分情况下，$1$ 的分布是若干条斜线。而 $0$ 的位置是 $1$ 的位置的补集，同样是若干条斜线。

我们可以先暴力求出前三行三列，并用第三行和第三列求出剩余 $O(n)$ 条斜线的值，再进行一些分类讨论即可，时空复杂度 $O(N+Q)$。

给出部分核心代码：

```cpp
vector<long long> mosaic(vector<int> X, vector<int> Y, vector<int> T, vector<int> B, vector<int> L, vector<int> R) {
    n = X.size(), Q = T.size();
    vector<ll> C(Q, 0);

    // Write n = 1, 2 case here.

    for(int v : X) mp[0].emplace_back(v);
    _f(i, 1, n - 1) mp[i].emplace_back(Y[i]);
    _f(i, 1, 2) _f(j, 1, n - 1) mp[i].emplace_back(vl(mp[i][j - 1], mp[i - 1][j]));
    _f(i, 3, n - 1) _f(j, 1, 2) mp[i].emplace_back(vl(mp[i][j - 1], mp[i - 1][j]));

    // the value of the diagonal $j-i=k$ is $is_{n+k}$ (0 or 1)
    // pre : the prefix suf of $is_i$
    // prei : the prefix sum of $i\cdot is_i$
    _f(i, 0, n - 3) is[n - i] = mp[2][i + 2];
    _f(i, 1, n - 3) is[n + i] = mp[2 + i][2];
    _f(i, 3 - n, n - 3) pre[i + n] = pre[i + n - 1] + is[i + n], prei[i + n] = prei[i + n - 1] + is[i + n] * i;

    // Calculate the prefix sum of the square boundary
    _f(i, 1, n - 1) mp[0][i] += mp[0][i - 1];
    mp[1][0] += mp[0][0];
    _f(i, 1, n - 1) mp[1][i] = mp[1][i] + mp[0][i] + mp[1][i - 1] - mp[0][i - 1];
    _f(i, 2, n - 1) mp[i][0] += mp[i - 1][0], mp[i][1] = mp[i][1] + mp[i - 1][1] + mp[i][0] - mp[i - 1][0];

    auto getval = [&](int x, int y) -> ll {
        if(x < 0 || y < 0) return 0;
        return mp[x][y];
    } ;
    auto corner_query = [&](int a, int b, int c, int d) -> ll {
        assert(a <= c && b <= d && (c <= 1 || d <= 1));
        return getval(c, d) + getval(a - 1, b - 1) - getval(a - 1, d) - getval(c, b - 1);
    } ;

    auto calc = [&](int x, int y) -> ll {
        if(x >= n || y >= n) return 0;
        ll ret = 0;
        if(x <= 1 && y > 1) ret += corner_query(x, y, 1, n - 1), x = 2;
        else if(y <= 1 && x > 1) ret += corner_query(x, y, n - 1, 1), y = 2;
        else if(x <= 1 && y <= 1) ret += corner_query(x, 2, 1, n - 1) + corner_query(2, y, n - 1, 1) + corner_query(x, y, 1, 1), x = y = 2;
        if(x >= n || y >= n) return ret;

        // Case 1: (i >= 0)

        int mx = 2 * n - max(y + 1, 3);
        ret += 1ll * n * (pre[mx] - pre[n - 1]);
        if(y >= x) {
            ret -= 1ll * y * (pre[mx] - pre[n - 1]);
            ret -= prei[mx] - prei[n - 1];
        } else if(y + n - 3 <= x) {
            ret -= 1ll * x * (pre[mx] - pre[n - 1]);
        } else {
            ret -= 1ll * x * (pre[x - y + n] - pre[n - 1]);
            ret -= prei[mx] - prei[x - y + n];
            ret -= 1ll * y * (pre[mx] - pre[x - y + n]);
        }

        // Case 2: (i < 0)

        if(x >= y - 1) ret += 1ll * (pre[n - 1] - pre[x]) * (n - x) + (prei[n - 1] - prei[x]);
        else if(y + 3 - n >= x) ret += 1ll * pre[n - 1] * (n - y);
        else {
            ret += 1ll * (pre[n - 1] - pre[x - y - 1 + n]) * (n - y);
            ret += 1ll * (pre[x - y - 1 + n] - pre[x]) * (n - x) + (prei[x - y - 1 + n] - prei[x]);
        }
        
        return ret;
    } ;
    _f(i, 0, Q - 1) {
        int t = T[i], b = B[i], l = L[i], r = R[i];
        C[i] = calc(t, l) + calc(b + 1, r + 1) - calc(t, r + 1) - calc(b + 1, l);
    }
    return C;
}
```
