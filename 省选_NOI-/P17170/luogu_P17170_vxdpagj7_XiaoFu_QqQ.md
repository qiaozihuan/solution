模拟赛现场想的神秘做法。

下文称 `unordered_map` 及其他哈希表为 `map`。

首先，我们对矩阵拆位。

对于每一位的矩阵，我们每行每列有不操作和操作两种情况。而我们如果钦定第一行不操作，那么发现每行每列操不操作都是确定的。而我们将每个操作反转也依然合法。此时出现矛盾则无解。

所以我们每一位就只有不操作和操作两种选择。

考虑对每一行（列）的限制 $R_i$，则我们最高能异或的值是 $2^{\lfloor\log_2R_i\rfloor+1}-1$。若要异或的值大于 $R_i$ 需要 $2$ 次，而剩下的情况除不操作的情况都需要 $1$ 次。

而对于更高的位，如果行无法异或到，就需要列，那么就确定了特定的列是否操作，进而确定整个位是否反转。此时出现矛盾则无解。

我们考虑大多数情况下行列都会操作 $1$ 次。那么我们可以对 $0$ 和 $2$ 次进行统计。

对于 $0$ 次，确定一个行操作 $0$ 次也就确定了所有位是否翻转。我们将翻转情况压成二进制串，打进 `map` 中。

对于 $2$ 次，我们枚举从哪位开始需要异或的值大于 $R_i$，那么在这位之前的值全部被确定，后面的随便取。我们改为开 $30$ 个 `map`，每个对应一个位。我们将前面已经确定的值打进对应位的 `map` 里面。

考虑如何统计答案。

我们答案就是 $n+m-\text{无操作数量}+\text{两次操作数量}$。

那么我们就可以将操作 $0$ 次打上减 $1$，$2$ 次打上加 $1$。

我们对最低位的 `map` 枚举每个元素，加上其前缀对应的值，就能得出答案。

但是这样会算漏。我们需要将只有高位确定对应的区间端点也加入考虑。

细节不少，详见代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
int n, m;
int R[50004], C[50004];
int xr[50004], xc[50004];
int hpr[50004], hpc[50004];
int lok[35] = { -1 };

void solve() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++)cin >> R[i], xr[i] = 0, hpr[i] = -1;
    for (int i = 1; i <= m; i++)cin >> C[i], xc[i] = 0, hpc[i] = -1;

    vector<vector<int>>a(n + 1, vector<int>(m + 1, 0));
    for (int i = 1; i <= n; i++)for (int j = 1; j <= m; j++)cin >> a[i][j];
    memset(lok, -1, sizeof lok);

    for (int i = 0; i <= 30; i++) {
        for (int j = 2; j <= n; j++) {
            int c = ((a[j][1] ^ a[1][1]) >> i) & 1;
            for (int k = 2; k <= m; k++) {
                if ((((a[j][k] ^ a[1][k]) >> i) & 1) != c) {
                    cout << -1 << endl;
                    return;
                }
            }
            xr[j] |= (c << i);
        }
    }

    for (int i = 1; i <= m; i++)xc[i] = a[1][i];
    for (int i = 1; i <= n; i++) {
        for (int j = 0; j <= 30; j++)if (R[i] >> j)hpr[i] = j;
    }
    for (int i = 1; i <= m; i++) {
        for (int j = 0; j <= 30; j++)if (C[i] >> j)hpc[i] = j;
    }

    for (int i = 0; i <= 30; i++) {
        int cnt0 = 0, cnt1 = 0;
        for (int j = 1; j <= n; j++)if (i > hpr[j]) {
            if ((xr[j] >> i) & 1)cnt1++;
            else cnt0++;
        }
        for (int j = 1; j <= m; j++)if (i > hpc[j]) {
            if ((xc[j] >> i) & 1)cnt1++;
            else cnt0++;
        }
        if (cnt0 && cnt1) {
            cout << -1 << endl;
            return;
        }
        if (cnt0)lok[i] = 0;
        else if (cnt1)lok[i] = 1;
    }

    unordered_map<int, int>num[35];
    int w = 0;
    for (int j = 0; j <= 30; j++)if (lok[j] == 1)w |= (1LL << j);
    num[0][w] = 0;

    for (int i = 1; i <= n; i++) {
        bool f = 1;
        for (int j = 0; j <= 30; j++)if (lok[j] != -1 && lok[j] != ((xr[i] >> j) & 1))f = 0;
        if (!f)continue;
        num[0][xr[i]]++;
    }
    for (int i = 1; i <= m; i++) {
        bool f = 1;
        for (int j = 0; j <= 30; j++)if (lok[j] != -1 && lok[j] != ((xc[i] >> j) & 1))f = 0;
        if (!f)continue;
        num[0][xc[i]]++;
    }

    for (int i = 1; i <= n; i++) {
        int x = 0, c = R[i] ^ xr[i];
        for (int j = 30; j >= 0; j--) {
            if (((R[i] >> j) & 1) == 0) {
                bool f = 1;
                for (int k = j; k <= 30; k++)if (lok[k] != -1 && lok[k] != (((((c >> j) << j) ^ (1 << j)) >> k) & 1))f = 0;
                if (!f)continue;
                num[j][((c >> j) << j) ^ (1 << j)]--;
                num[0][((c >> j) << j) ^ (1 << j)]--;
                num[0][((c >> j) << j) ^ (1 << j)]++;
                num[0][(((c >> j) << j) ^ (1LL << j)) + (1LL << j)] += 0;
            }
        }
    }

    for (int i = 1; i <= m; i++) {
        int x = 0, c = C[i] ^ xc[i];
        for (int j = 30; j >= 0; j--) {
            if (((C[i] >> j) & 1) == 0) {
                bool f = 1;
                for (int k = j; k <= 30; k++)if (lok[k] != -1 && lok[k] != (((((c >> j) << j) ^ (1 << j)) >> k) & 1))f = 0;
                if (!f)continue;
                num[j][((c >> j) << j) ^ (1 << j)]--;
                num[0][((c >> j) << j) ^ (1 << j)]--;
                num[0][((c >> j) << j) ^ (1 << j)]++;
                num[0][(((c >> j) << j) ^ (1LL << j)) + (1LL << j)] += 0;
            }
        }
    }

    int mx = -1e18;
    for (auto [x, c] : num[0]) {
        bool f = 1;
        for (int j = 0; j <= 30; j++)if (lok[j] != -1 && lok[j] != ((x >> j) & 1))f = 0;
        if (!f)continue;
        for (int j = 1; j <= 30; j++) {
            auto it = num[j].find((x >> j) << j);
            if (it != num[j].end())c += it->second;
        }
        mx = max(mx, c);
    }
    cout << n + m - mx << endl;
}

signed main() {
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    int T;
    cin >> T;
    while (T--)solve();
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/303197928)。
