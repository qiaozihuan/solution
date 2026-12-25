得到的字符串 $T$ 的每个字符都对应着 $S$ 的一个区间，于是题目变成判断有多少个合法的 $T$，可以把 $S$ 分成 $|T|$ 段，第 $i$ 段可以合并成 $T_i$。

打表或者手玩一下可以发现，长度不小于 $4$ 的串可以任意变成 $1$ 或 $0$，因此我们只需要考虑长度小于 $4$ 的串。

于是想到一种贪心：每次匹配能变成目标串的最短的前缀。

当然这是假的，但因为长度到 $4$ 就能任意变化了，所以可能比匹配到 $i$ 更优的只有 $i+1$ 和 $i+2$。

于是维护匹配到 $i+1$ 和 $i+2$ 是否合法，就可以快速知道一个串是否合法。

::::success[Code]
```cpp
#include<bits/stdc++.h>
#define int long long

using namespace std;

const int P = 998244353;
const int N = 2e5 + 10;
int n, dp[N][2][2], ans;
vector<string> no[2];
string s;

void add(int &x, int y) {
    x += y;
    if(x > P) x -= P;
}

bool check(int l, int r, int k) {
    int len = r - l + 1;
    if(l > r) return 0;
    if(len >= 4) return 1;
    string t = s.substr(l, len);
    for(string gm : no[k]) if(t == gm) return 0;
    return 1;
}

array<int, 3> get(int i, int j, int k, int c) {
    int x;
    for(int w = i + 1; w <= i + 4; w++) {
        bool flag = check(i + 1, w, c);
        flag |= check(i + 2, w, c) & j;
        flag |= check(i + 3, w, c) & k;
        if(flag) {x = w; break;}
    }
    bool y = check(i + 1, x + 1, c);
    y |= check(i + 2, x + 1, c) & j;
    y |= check(i + 3, x + 1, c) & k;
    bool z = check(i + 1, x + 2, c);
    z |= check(i + 2, x + 2, c) & j;
    z |= check(i + 3, x + 2, c) & k;
    return {x, y, z};
}

void solve() {
    cin >> n >> s;
    s = ' ' + s + "0000";
    for(int i = 0; i <= n; i++)
        for(int j = 0; j < 2; j++)
            for(int k = 0; k < 2; k++) dp[i][j][k] = 0;
    dp[0][0][0] = 1, ans = 0;
    for(int i = 0; i <= n; i++)
        for(int j = 0; j < 2; j++)
            for(int k = 0; k < 2; k++) {
                for(int c = 0; c < 2; c++) {
                    auto [x, y, z] = get(i, j, k, c);
                    add(dp[x][y][z], dp[i][j][k]);
                } bool flag = (i == n);
                flag |= (n - i + 1 >= 4);
                flag |= (i == n - 1 && j);
                flag |= (i == n - 2 && k);
                if(i && flag) add(ans, dp[i][j][k]);
            }
    cout << ans << '\n';
}

void init() {
    no[0].push_back("1");
    no[0].push_back("00");
    no[0].push_back("010");
    no[1].push_back("0");
    no[1].push_back("01");
    no[1].push_back("10");
    no[1].push_back("11");
    no[1].push_back("000");
    no[1].push_back("101");
    no[1].push_back("111");
}

signed main(void) {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    init(); int T; cin >> T;
    while(T--) solve();
}
```
::::
