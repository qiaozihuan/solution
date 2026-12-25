# 解法

01Trie 板板，具体可以先看[这里](https://oi-wiki.org/string/trie/#%E7%BB%B4%E6%8A%A4%E5%BC%82%E6%88%96%E5%92%8C)（~~真没什么好说的~~）。

主要说一下更改数值这一块。改变值可以看作先删除在插入。但是删哪个数捏？我们知道经过操作以后 $a_i$ 的值是会变化的呀！但是我们观察到操作永远只会将 $[1,n]$ 中的数增加一，所以，我们可以用一个懒标记 $tag$ 来记录增加的值（~~像不像万恶的线段树~~）和一个数组 $v$，表示 $v_i$ 已经使用了多少次加一操作，那么，很容易能得出，当前 $a_i$ 的值就是 $a_i + tag - v_i$，然后，维护一下 $a_i$ 与 $v_i$ 就可以了。

# 代码

```
#include <bits/stdc++.h>

using namespace std;

const int N = 1e5 + 10, H = 19;

struct Bit_Tire {
    int idx = 0, rt = 0;
    int ne[N * H][2], cnt[N * H], xorv[N * H];
    int make() {
        idx++;
        ne[idx][0] = ne[idx][1] = cnt[idx] = xorv[idx] = 0;
        return idx;
    }
    void update(int u) {
        cnt[u] = xorv[u] = 0;
        if (ne[u][0]) {
            cnt[u] += cnt[ne[u][0]];
            xorv[u] ^= xorv[ne[u][0]] << 1;
        }
        if (ne[u][1]) {
            cnt[u] += cnt[ne[u][1]];
            xorv[u] ^= (xorv[ne[u][1]] << 1) | (cnt[ne[u][1]] & 1);
        }
        cnt[u] &= 1;
    }
    void insert(int &u, int x, int dep) {
        if (!u) u = make();
        if (dep == H) return cnt[u]++, void();
        insert(ne[u][x & 1], x >> 1, dep + 1);
        update(u);
    }
    void erase(int &u, int x, int dep) {
        if (dep == H) return cnt[u]--, void();
        erase(ne[u][x & 1], x >> 1, dep + 1);
        update(u);
    }
    void addall(int u) {
        swap(ne[u][0], ne[u][1]);
        if (ne[u][0]) addall(ne[u][0]);
        update(u);
    }
} t;

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);

    int n, q, tag = 0;
    cin >> n >> q;
    vector<int> a(n + 10), v(n + 10);
    for (int i = 1, x; i <= n; i++)
        cin >> a[i], t.insert(t.rt, a[i], 1);
    while (q--) {
        int op, x, p;
        cin >> op;
        if (op == 0) {
            cin >> x >> p;
            t.erase(t.rt, a[x] + tag - v[x], 1);
            t.insert(t.rt, p, 1);
            a[x] = p, v[x] = tag; // 维护
        } else if (op == 1) tag++, t.addall(t.rt); // 增加操作，tag++
        else cout << t.xorv[t.rt] << '\n'; // 直接输出根节点的异或和即可
    }
    return 0;
}
```
