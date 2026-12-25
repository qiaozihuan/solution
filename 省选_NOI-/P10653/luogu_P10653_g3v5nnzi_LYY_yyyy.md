可以发现，若操作后可以使得该段与 $T$ 中完全一致，那么直接操作是不劣的，因为更长的段可以更好地与其他不同的段操作。又发现操作次数是 $O(n)$ 的，于是我们只要可以快速找到可操作的段即可。有一个办法是用链表维护每个段，用队列维护待操作段。显然，每次操作只可能使两边的段变得可操作，于是待操作段个数的变化是 $O(1)$ 的，直接做就好了。实现时可以找出 $T$ 的每个极长段，注意判断边界的合法性。

代码：

```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define lowbit(x) (x&(-x))
using namespace std;
string s, t;
struct node {
    int l, r, x;
} q[1000010];
int idx, n, len;
queue<int> c;
bool vis[1000010];
inline bool ck(int x) {
    if (!x || x > idx)
        return 0;

    return 1;
}
inline void ins(int l, int r) {
    idx++;
    vis[idx] = 0;
    q[idx] = {idx - 1, idx + 1, r - l + 1};

    if (s[l] != t[l])
        c.push(idx);
}
inline void del(int p) {
    auto x = q[p];
    vis[p] = 1;

    if (ck(x.l))
        q[p].l = q[x.l].l, q[p].x += q[x.l].x, q[q[p].l].r = p, c.push(q[p].l);

    if (ck(x.r))
        q[p].r = q[x.r].r, q[p].x += q[x.r].x, q[q[p].r].l = p, c.push(q[p].r);
}
bool work(int l, int r) {
    if (l && s[l] == s[l - 1] || r != n - 1 && s[r] == s[r + 1])
        return 0;

    if (l && s[l] != t[l] || r != n - 1 && s[r] != t[r])
        return 0;

    idx = 0;
    int len = 1;

    for (int i = l + 1; i <= r; i++) {
        if (s[i] != s[i - 1])
            ins(i - len, i - 1), len = 1;
        else
            len++;
    }

    ins(r - len + 1, r);

    while (!c.empty()) {
        int now = c.front(), w = 0;
        c.pop();

        if (!ck(now) || vis[now])
            continue;

        if (ck(q[now].l))
            w = q[q[now].l].x;

        if (ck(q[now].r))
            w = max(w, q[q[now].r].x);

        auto op = q[now];

        if (w > q[now].x)
            del(now);
    }

    for (int i = 1; i <= idx; i++)
        if (!ck(q[i].l) && !ck(q[i].r))
            return 1;

    return 0;
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int T;
    cin >> T;

    while (T--) {
        cin >> s >> t;
        n = s.size(), len = 1;
        bool f = 0;

        for (int i = 0; i < n; i++)
            if (s[i] == t[i])
                f = 1;

        if (!f) {
            cout << "No\n";
            continue;
        }

        bool ans = 1;

        for (int i = 1; i < n; i++) {
            if (t[i] != t[i - 1])
                ans &= work(i - len, i - 1), len = 1;
            else
                len++;
        }

        ans &= work(n - len, n - 1);

        if (ans)
            cout << "Yes\n";
        else
            cout << "No\n";
    }

    return 0;
}
```
