展示一下区的做法。

记 $l_u$ 表示 $u$ 能跳到的最左的点，$r_u$ 表示 $u$ 能跳到的最右的点。

固定 $u$，我们记 $f_v$ 表示 $u \to v$ 最短路径的条数。依次按照 $(u, r_u], (r_u, r_{r_u}], \dots$ 的下标转移，称这些区间为 $u$ 的转移区间。

考虑判定 $(u, v)$ 是否合法，首先，记 $(p, q]$ 表示 $u$ 的一个转移区间，且 $l_v \in (p, q]$，那么合法对必须要满足 $\sum_{i = l_v}^q f_i = 2$。

那么对某个转移区间 $(p, q]$，$f_q > 2$ 肯定没用了，所以对某个转移区间 $(p, q]$，先要有 $q - p \le 2 \lor r_{q - 2} < r_q$，否则下一个转移区间没有贡献。

然后你发现我们只关心 $f_{q - 1}, f_q$ 的值，因为 $f_{q - 1}$ 只需关心其是否等于 $1$（产生影响的唯一条件是 $r_{q - 1} = r_{q}$，这个时候大于 $1$ 的 $f_{q - 1}$ 无论如何都要令 $f_{r_q} > 2$），$f_q$ 只关心其是 $1$ 还是 $2$。而 $f_{q - 2}$ 的唯一作用便是让 $f_{r_q - 1}$ 变成大于 $1$ 的值，那就是 $r_{q - 2} = r_q - 1$，此时 $f_{q - 1}, f_q$ 已经贡献到 $f_{r_q - 1}$ 了，就不用管 $f_{q - 2}$ 了。

记录 $g_{u, 0/1, 0/1}$ 表示当前考虑到 $(u, r_u]$，满足 $f_{r_u - 1}$ 是 $1$（或大于 $1$），$f_{r_u}$ 是 $1$（或 $2$）的左端点个数即可，统计答案是容易的，复杂度 $O(n)$。

```cpp
// Think TWICE, code ONCE
#include <bits/stdc++.h>
#define ll long long
using namespace std;
inline ll Read() {
    int sig = 1; ll num = 0; char c = getchar();
    while(!isdigit(c)) { if(c == '-') sig = -1; c = getchar(); }
    while(isdigit(c)) num = (num << 3) + (num << 1) + (c ^ 48), c = getchar();
    return num * sig;
}
void Write(ll x) {
    if(x < 0) putchar('-'), x = -x;
    if(x > 9) Write(x / 10);
    putchar((x % 10) ^ 48);
}
const int N = 2000005;
int n, l[N], r[N], cnt[N], f[2][2][N];
ll d, x[N];
void Solve() {
    int i, j, k; ll ans = 0; n = Read(), d = Read();
    for(i = 1; i <= n; i++) {
        x[i] = Read(), cnt[i] = 0;
        for(j = 0; j < 2; j++) for(k = 0; k < 2; k++) f[j][k][i] = 0;
    }
    for(i = j = 1; i <= n; i++) {
        while(x[i] - x[j] > d) j++;
        l[i] = j, cnt[j] += j < i;
    }
    for(i = j = n; i; i--) {
        while(x[j] - x[i] > d) j--;
        r[i] = j;
    }
    for(i = 1; i <= n; i++) {
        if(r[i] == i) continue;
        int t = r[i]; f[0][0][i]++, ans += 1ll * cnt[t] * (f[0][1][i] + f[1][1][i]);
        if(t > i + 1) ans += 1ll * cnt[t - 1] * f[0][0][i];
        if(r[t] == t || (t > i + 2 && r[t - 2] == r[t])) continue;
        if(r[t] == t + 1) {
            if(r[i] == i + 1) f[0][0][t] += f[0][0][i], f[0][1][t] += f[0][1][i];
            else if(r[t - 1] == r[t]) f[0][1][t] += f[0][0][i];
            else f[0][0][t] += f[0][0][i] + f[1][0][i], f[0][1][t] += f[0][1][i] + f[1][1][i];
        }
        else {
            if(r[i] == i + 1) f[0][0][t] += f[0][0][i], f[1][1][t] += f[0][1][i];
            else if(r[t - 1] == r[t]) f[1][1][t] += f[0][0][i];
            else if(r[t - 1] == r[t] - 1) f[1][0][t] += f[0][0][i] + f[1][0][i], f[1][1][t] += f[0][1][i] + f[1][1][i];
            else f[0][0][t] += f[0][0][i] + f[1][0][i], f[1][1][t] += f[0][1][i] + f[1][1][i];
        }
    }
    Write(ans), putchar('\n');
}
int main() {
    int c = Read(), T = Read();
    while(T--) Solve();
}
```
