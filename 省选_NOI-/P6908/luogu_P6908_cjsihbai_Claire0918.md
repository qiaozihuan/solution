我们首先知道判断一个串是否是另一个串的子序列容易做到线性，并且好像不好更快了，于是我们想尽量只做 $\mathcal{O}(n)$ 次判断。

我们惊奇地注意到一个串的子序列长度一定不超过它，于是考虑从大到小依次考虑每个串，维护两个组最短的串 $ed_a$ 和 $ed_b$，判断当前串是否是它的子序列。如果当前考虑的串 $s_i$ 只能加入其中一个组，那直接加入即可；但是如果其两个组都可以加入，我们就尚不能确定加入哪个组，否则可能后面某个串 $s_j$ 只能加入 A 组，但我们这次在 A 组后面插入了 $s_i$，而 $s_j$ 并不是 $s_i$ 的子序列，这就坏了。于是我们把这些不能确定的先存起来，最后加入某一个组。如果考虑到 $i$ 时没有被存起来的串，那么能直接加入就加入，不能直接加入就存起来；如果有存起来的串，先判断 $s_i$ 能不能加入存起来的串，能的话就存起来，否则 $s_i$ 与存起来的串一定分属两个不同的组，分别加入并清空即可。

我们容易发现这样一定是最优的，并且每个 $i$ 只会进行 $\mathcal{O}(1)$ 次判断，所以复杂度是 $\mathcal{O}(n|s_i|)$ 的。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a))

using namespace std;

const int maxn = 4000 + 1, maxm = 4000 + 2;

short n, m, cnt1 = 1, cnt2 = 0, tot = 0;
char s[maxn][maxm], res[maxn];
pair<short, short> len[maxn];
short nxt[maxn][maxm][3], tmp[maxn];

inline bool check(short x, short y){
    for (short i = 1, p = 1; s[x][i]; i++){
        const char now = s[x][i] == 'A' ? 0 : s[x][i] == 'C' ? 1 : 2;
        if (!nxt[y][p][now]){
            return false;
        }
        p = nxt[y][p][now] + 1;
    }
    return true;
}

int main(){
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    cin >> n;
    for (short i = 0; i <= n; i++){
        cin >> s[i] + 1, len[i].first = strlen(s[i] + 1), len[i].second = i;
        for (short j = len[i].first; j; j--){
            const char now = s[i][j] == 'A' ? 0 : s[i][j] == 'C' ? 1 : 2;
            nxt[i][j][0] = nxt[i][j + 1][0], nxt[i][j][1] = nxt[i][j + 1][1], nxt[i][j][2] = nxt[i][j + 1][2], nxt[i][j][now] = j;
        }
    }
    sort(len + 1, len + n + 1, greater<>()), res[len[1].second] = 1;
    for (short i = 2, tot1 = len[1].second, tot2 = 0; i <= n; i++){
        const short now = len[i].second;
        const bool o1 = check(now, tot1), o2 = check(now, tot2);
        if (!o1 && !o2){
            res[0] = 1;
        }
        if (!tot){
            if (o1 && o2){
                tmp[++tot] = now;
            }else{
                res[now] = o1 ? cnt1++, tot1 = now, 1 : (cnt2++, tot2 = now, 2);
            }
        }else{
            const bool o3 = check(now, tmp[tot]);
            if (o3){
                tmp[++tot] = now;
            }else{
                res[now] = o1 ? cnt1++, tot1 = now, 1 : (cnt2++, tot2 = now, 2);
                for (int j = 1; j <= tot; j++){
                    res[tmp[j]] = o1 ? cnt2++, tot2 = tmp[j], 2 : (cnt1++, tot1 = tmp[j], 1);
                }
                tot = 0;
            }
        }
    }
    for (int i = 1; i <= tot; i++){
        res[tmp[i]] = 1, cnt1++;
    }
    for (short i = 1; i <= n; i++){
        res[0] |= !check(i, 0);
    }
    if (res[0]){
        return printf("impossible"), 0;
    }
    cout << cnt1 << ' ' << cnt2 << '\n';
    for (short o = 1; o <= 2; o++){
        for (short i = n; i; i--){
            res[len[i].second] == o && cout << s[len[i].second] + 1 << '\n';
        }
    }

return 0;
}
```
