完全不懂这个为啥要二分为啥要 dp 啊，我们考虑直接维护答案串的前 $k$ 位和**能使得做到这个事情**的结尾的点集，那么扩展到 $k + 1$ 位就是你对于刚刚的点集尝试扩展，能扩展到的最小字符，这东西用二分找是不是太搞笑了？相当于二分查找集合最小值吗。

是目前最优解 25ms，注意到直接暴力存字符串的 dp 是没被卡的。

```cpp
#include <bits/stdc++.h>
#define rep(i, a, b) for(int i = (a); i <= (b); i ++ )
#define repf(i, a, b) for(int i = (a); i >= (b); i -- )
using namespace std;
typedef long long ll;
const int N = 4001;
int n, k;
string s[N]; int suf[N]; string ans;
inline bool check(int i, int j, int c)
{
    int rem = k - c;
    if(rem < n - i) return false;
    int mx = s[i].size() - 1 - j + suf[i + 1];
    if(mx < rem) return false;
    return true;
}
int main()
{
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    cin >> n >> k;
    rep(i, 1, n) cin >> s[i], s[i] = '*' + s[i];
    repf(i, n, 1) suf[i] = suf[i + 1] + s[i].size() - 1;
    vector< pair<int,int> > S; char x = '{';
    rep(i, 1, s[1].size() - 1) if(check(1, i, 1)) x = min(x, s[1][i]);
    rep(i, 1, s[1].size() - 1) if(check(1, i, 1) && s[1][i] == x) S.push_back({1, i});
    ans += x;
    rep(c, 2, k)
    {
        char mi = '{'; vector< pair<int, int> > nxt;
        vector<bool> vis(n + 1, false);
        for(auto[i, j] : S)
        {
            if(j + 1 <= s[i].size() - 1)
            {
                if(check(i, j + 1, c)) 
                {
                    if(s[i][j+1] < mi) nxt.clear(), mi = s[i][j+1], nxt.push_back({i, j + 1});
                    else if(s[i][j+1] == mi) nxt.push_back({i, j + 1});
                }
            }
            if(i + 1 <= n && vis[i + 1] == 0)
            {
                vis[i + 1] = 1;
                rep(q, 1, s[i+1].size()-1) if(check(i+1, q, c))
                {
                    if(s[i+1][q] < mi) nxt.clear(), mi = s[i+1][q], nxt.push_back({i+1, q});
                    else if(s[i+1][q] == mi) nxt.push_back({i+1, q});
                }
            }
        } ans += mi;
        sort(nxt.begin(), nxt.end()); nxt.erase(unique(nxt.begin(), nxt.end()), nxt.end());
        S = nxt;
    } cout << ans;
    return 0;
}
```
