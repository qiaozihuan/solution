本题解偏向乱搞。看看就好。

### 思考

先考虑查询。

直接算好像很困难，我们考虑正难则反。用区间中有序对的总数减去**不自由的**有序对个数即可。

总数应该很好算，就是 $\frac{(r - l + 1)(r - l)}{2} + r - l + 1$。  
即 $i$ 不等于 $j$ 的再加上 $i = j$ 的。

根据定义，如果 $\gcd(a_i, a_j)$ 不自由，那它必然有一个大于 $1$ 的平方因子。所以，$a_i$ 与 $a_j$ 也都有一个大于 $1$ 的平方因子。

反过来，只要 $a_i$ 与 $a_j$ 有一个大于 $1$ 的共同平方因子，$(i,j)$ 就不自由。

观察到值域 $V$ 只有 $10^4$ 级别，而且我们考虑平方根，开根后就是 $100$ 的级别。

值域很小，我们考虑维护平方因子的**平方根**。

然后对于每次询问，我们分别考虑这个平方根是什么就可以了。

可以枚举 $2$ 到 $100$ 中的质数，假设是 $r$，然后区间查询有平方因子 $r^2$ 的数的个数，接着算有序对数。

修改的时候类似，枚举 $2$ 到 $100$ 看 $r^2$ 是不是 $x$ 的因数就可以了。

其实就是开 $99$ 个权值树状数组（因为还要修改）。

但是这样会有新的问题，$x$ 可能会重复。

举例：$36,72$。它们都有平方因子 $4$ 和 $9$，会被统计两次。

再比如 $900,1800$。它们都有平方因子 $4$，$9$，$25$，会出现更多的情况。

不过由于 $r \le 100$，所以最多也就只会共用 $3$ 个平方因子（$2 \times 3\times5\times7=210>100$）。我们简单容斥一下就行了。

具体地，共用 $1$ 个平方因子的是加，共用 $2$ 个的是减，共用 $3$ 个的再加回去。理解不了可以画韦恩图。

代码大概是下面这样的。

::::info[代码]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 3e5 + 55;
int P[30] = {0, 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97};
int t[103][N], a[N], n, m, x, y; char op;
int lb(int o) { return o & (-o); }
void U(int o, int p, int k) {
    for (;p <= n;p += lb(p)) t[o][p] += k;
}
int Q(int o, int l, int r) {
    int s1 = 0, s2 = 0, c = l - 1, d = r;
    for (;c;c -= lb(c)) s1 += t[o][c];
    for (;d;d -= lb(d)) s2 += t[o][d];
    return s2 - s1;
}
int cal(int u) { return u * (u - 1) / 2 + u; }
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    for (int i = 1;i <= n;i++) {
        cin >> a[i];
        for (int j = 1;j <= 100;j++)
            if (a[i] % (j * j) == 0) U(j, i, 1);
    }
    while (m--) {
        cin >> op >> x >> y;
        if (op == 'U') {
            for (int i = 1;i <= 100;i++) U(i, x, -Q(i, x, x));
            for (int i = 1;i <= 100;i++)
                if (y % (i * i) == 0) U(i, x, 1);
        } else {
            int ans = 0;
            for (int i = 1;i <= 25;i++)
                ans += cal(Q(P[i], x, y));
            for (int i = 1;i <= 25;i++)
                for (int j = i + 1;j <= 25 && P[i] * P[j] <= 100;j++)
                    ans -= cal(Q(P[i] * P[j], x, y));
            ans += cal(Q(30, x, y)) + cal(Q(42, x, y)) + cal(Q(66, x, y)) + cal(Q(78, x, y)) + cal(Q(70, x, y));
            cout << cal(y - x + 1) - ans << "\n";
        }
    }
    return 0;
}
```
::::

### 人类智慧
上面的代码是 80pts。算一下复杂度是 $O(m\sqrt{V}\log n)$，过不去是正常的。

但是刚才的思考消耗了你太多脑细胞，你只能思考人类智慧，卡常还是乱搞？

你几乎没有学过卡常，简单卡了卡，没有用。

只能乱搞了。

你充分发扬人类智慧：

> 每次询问中枚举的 $r$ 是**固定的**。
>
> 有什么用呢？
>
> 你刚刚为了省事，直接维护了 $1$ 到 $100$。显然多余了。
>
> 你打表发现：真正有用的只有 $60$ 个位置。
>
> 也就是说你白开了 $39$ 个权值树状数组。

你决定手搓出来这 $60$ 个位置。

::::info[代码]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 3e5 + 5;
int P[] = {0, 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 6, 10, 14, 22, 26, 34, 38, 46, 58, 62, 74, 82, 86, 94, 15, 21, 33, 39, 51, 57, 69, 87, 93, 35, 55, 65, 85, 95, 77, 91, 30, 42, 66, 78, 70}, S[103];
int t[103][N]; int n, m, x, y, a; char op;
#define lb(o) (o & (-o))
void U(int o, int p, int k) {
    if (k == 0) return;
    for (;p <= n;p += lb(p)) t[o][p] += k;
}
int Q(int o, int l, int r) {
    int s1 = 0, s2 = 0, c = l - 1, d = r;
    for (;c;c -= lb(c)) s1 += t[o][c];
    for (;d;d -= lb(d)) s2 += t[o][d];
    return s2 - s1;
}
int cal(int u) { return (u * (u - 1) >> 1) + u; }
void write(int x) {
    if (x < 10) putchar_unlocked(x + '0');
    else write(x / 10), putchar_unlocked(x % 10 + '0');
}
signed main() {
    cin >> n >> m;
    for (int i = 1;i <= n;i++) {
        cin >> a;
        for (int j = 1;j <= 60;j++)
            if (a % (P[j] * P[j]) == 0) U(P[j], i, 1);
    }
    while (m--) {
        cin >> op >> x >> y;
        if (op == 'U') {
            for (int i = 1;i <= 60;i++)
                U(P[i], x, (int)(bool)(y % (P[i] * P[i]) == 0) - Q(P[i], x, x));
        } else {
            for (int i = 1;i <= 60;i++)
                S[P[i]] = cal(Q(P[i], x, y));
            int ans = S[2] + S[3] + S[5] + S[7] + S[11] + S[13] + S[17] + S[19] + S[23] + S[29] + S[31] + S[37] + S[41] + S[43] + S[47] + S[53] + S[59] + S[61] + S[67] + S[71] + S[73] + S[79] + S[83] + S[89] + S[97] - S[6] - S[10] - S[14] - S[22] - S[26] - S[34] - S[38] - S[46] - S[58] - S[62] - S[74] - S[82] - S[86] - S[94] - S[15] - S[21] - S[33] - S[39] - S[51] - S[57] - S[69] - S[87] - S[93] - S[35] - S[55] - S[65] - S[85] - S[95] - S[77] - S[91] + S[30] + S[42] + S[66] + S[78] + S[70];
            write(cal(y - x + 1) - ans), putchar_unlocked('\n');
        }
    }
    return 0;
}
```
::::

很丑的代码，但是效率还真的快了不少。

然后你交了[很多次](https://www.luogu.com.cn/record/list?pid=P15251&user=ztd___&orderBy=0&page=1)，趁评测机不注意就 AC 了。
