## 简要题意
定义字符集 `J O I` 内两个字符的运算 $c_{1}\otimes c_{2}$。如果 $c_{1}=c_{2}$，那么这个运算的结果为 $c_{1}$，否则结果为字符集 `J O I` 中未出现在集合 $\{c_{1},c_{2}\}$ 中的字符。

定义两个字符集为 `J O I` 的字符串之间的运算 $s_{1}\oplus s_{2}=t$，有 $t_{i}=s_{1,i}\otimes s_{2,i}$。

现在给定 $3$ 个长为 $n$ 且只由 `J O I` 三个字母构成的字符串 $S_{A},S_{B},S_{C}$。和一个长为 $n$ 的字符串 $T$。回答是否能通过 $S_{A},S_{B},S_{C}$ 运算得到 $T$。$q$ 次操作。每次操作将 $T$ 的一个区间推平成 `J O I` 中的一个字母。每次操作结束后回答是否能通过 $S_{A},S_{B},S_{C}$ 运算得到 $T$。

$$
1\le n,q\le 2\times 10^{5}
$$

## 题解
一个比较无脑的做法。

手玩可以发现，题目定义的运算具有一个和异或类似的性质：重复的相同运算可以相消。所以对于每个 $S$ 只需要考虑是否使用过，而不需要考虑用过多少次。

先枚举用过的 $S$ 的集合，考虑到题目定义的运算不具有结合律，所以还要枚举运算顺序。这样就可以预处理出所有 $S$ 之间运算的可能结果，总共不超过 $15$ 个（其实这个运算满足交换律，可以减去多算的 $6$ 个只有两个串参与的运算结果，得到更准确的上界 $9$）。处理出这些结果的字符串哈希，然后再用线段树维护 $T$ 的哈希值，每次修改之后暴力判断即可。

时间复杂度为 $O(n\log{n})$。写起来可能相对冗长。

```cpp
#include <iostream>
#include <algorithm>

using namespace std;

#define ls (u << 1)
#define rs (u << 1 | 1)
#define mid ((l + r) >> 1)
#define PII pair<int, int>
#define MP make_pair

const int N = 2e5 + 5, mod1 = 111181663, mod2 = 838222877, BASE1 = 131, BASE2 = 1181;

int pw[N][2];

struct HASH {
    PII pr;
    int len;

    HASH() {
        len = 0;
    }

    bool operator == (const HASH &b) const {
        return pr == b.pr;
    }

    HASH operator + (const HASH &b) {
        HASH res;

        res.len = len + b.len;
        res.pr.first = (pr.first + 1ll * b.pr.first * pw[len][0] % mod1) % mod1;
        res.pr.second = (pr.second + 1ll * b.pr.second * pw[len][1] % mod2) % mod2;

        return res;
    }

    void init(char *s, int l) {
        len = l;

        for(int i = l; i; i--) {
            pr.first = (1ll * pr.first * BASE1 % mod1 + s[i] - 'A') % mod1;
            pr.second = (1ll * pr.second * BASE2 % mod2 + s[i] - 'A') % mod2;
        }
    }

    void insert(char c) {
        len++;
        pr.first = (pr.first + 1ll * (c - 'A') * pw[len - 1][0] % mod1) % mod1;
        pr.second = (pr.second + 1ll * (c - 'A') * pw[len - 1][1] % mod2) % mod2;
    }
};

struct NODE {
    HASH str;
    int tag;
};

int n, q, tot;
char s[3][N], t[N];
HASH mp[100], pre[3][N];
NODE tr[N << 2];

char oper(char x, char y) {
    if(x == 0 || y == 0) {
        return x + y;
    }
    if(x == y) {
        return x;
    }
    if(x != 'J' && y != 'J') {
        return 'J';
    }
    if(x != 'O' && y != 'O') {
        return 'O';
    }
    return 'I';
}

void build(int u, int l, int r) {
    tr[u].tag = -1;

    if(l == r) {
        tr[u].str.insert(t[l]);
        return ;
    }

    build(ls, l, mid);
    build(rs, mid + 1, r);

    tr[u].str = tr[ls].str + tr[rs].str;
}

void pushdown(int u, int l, int r) {
    if(tr[u].tag != -1) {
        tr[ls].str = pre[tr[u].tag][mid - l + 1];
        tr[ls].tag = tr[u].tag;

        tr[rs].str = pre[tr[u].tag][r - mid];
        tr[rs].tag = tr[u].tag;

        tr[u].tag = -1;
    }
}

void change(int u, int l, int r, int L, int R, int type) {
    if(L <= l && r <= R) {
        tr[u].str = pre[type][r - l + 1];
        tr[u].tag = type;

        return ;
    }

    pushdown(u, l, r);

    if(L <= mid) change(ls, l, mid, L, R, type);
    if(R > mid) change(rs, mid + 1, r, L, R, type);

    tr[u].str = tr[ls].str + tr[rs].str;
}

void check() {
    for(int i = 1; i <= tot; i++) {
        if(mp[i] == tr[1].str) {
            cout << "Yes\n";
            return ;
        }
    }
    cout << "No\n";
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);

    cin >> n;
    cin >> (s[0] + 1);
    cin >> (s[1] + 1);
    cin >> (s[2] + 1);

    pw[0][0] = pw[0][1] = 1;
    for(int i = 1; i <= n; i++) {
        pw[i][0] = 1ll * pw[i - 1][0] * BASE1 % mod1;
        pw[i][1] = 1ll * pw[i - 1][1] * BASE2 % mod2;
    }
    for(int i = 1; i < 8; i++) {
        int pos[5], cnt = 0;

        for(int j = 0; j < 3; j++) {
            if((i >> j) & 1) {
                pos[++cnt] = j;
            }
        }

        do {
            for(int i = 1; i <= n; i++) {
                t[i] = 0;
            }
            for(int i = 1; i <= cnt; i++) {
                for(int j = 1; j <= n; j++) {
                    t[j] = oper(t[j], s[pos[i]][j]);
                }
            }

            mp[++tot].init(t, n);
            // cout << (t + 1) << '\n';
        }while(next_permutation(pos + 1, pos + cnt + 1));
    }
    for(int i = 1; i <= n; i++) {
        pre[0][i] = pre[0][i - 1];
        pre[0][i].insert('J');
        pre[1][i] = pre[1][i - 1];
        pre[1][i].insert('O');
        pre[2][i] = pre[2][i - 1];
        pre[2][i].insert('I');
    }

    cin >> q;
    cin >> (t + 1);

    build(1, 1, n);
    check();

    while(q--) {
        int l, r;
        char c;

        cin >> l >> r >> c;
        change(1, 1, n, l, r, ((c == 'J') ? 0 : ((c == 'O') ? 1 : 2)));
        check();
    }
}
```
