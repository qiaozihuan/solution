由对称性，设右子树权值最大。考虑根节点权值为 $n$ 需要的最少节点数 $a_n$，这时候左右子树权值应该分别为 $n-2, n-1$，于是 $a_n = a_{n-1} + a_{n-2} + 1, a_0 = 0, a_1 = 1$。由左右子树推下去，叶子深度最浅为 $\lfloor\frac n2\rfloor + 1$，最深为 $n$。由于题目限制下，最慢的权值降速是每次减 $1$，最快的是每次减 $2$，而这个结构把这两个降速都取到了，所以达成的叶子深度差是最优的。

接下来要看 $(a_n, a_{n + 1})$ 之间的数怎么取。考虑这样一个构造：对节点数 $x$，找到最大的 $n$ 使得 $a_n\le x$，在根节点权值为 $n$ 的最小树中，往根的右子树加入 $x - a_n$ 个点。这是可以做到的，只需要令每次加入都往深度最小的可加入点加入就可以了。最满会让右子树变成一个满二叉树，所以应该有 $a_n\le x\le a_{n-2} + 2^{n-1}$，归纳一下可以证明对于所有 $n\ge 4$ 有 $a_{n-2} + 2^{n-1} + 1 \ge a_{n + 1}$，于是对所有 $x\ge a_4 = 7$，节点数为 $x$ 的树能达到的答案就是权值为 $n$ 的树的答案，其中 $n$ 是满足 $a_n\le x$ 的最大 $n$。

对 $x<7$，特判一下 $x=6$ 就可以了。注意空间限制不给打出所有 $a_n$，于是对所有询问排序后离线处理，用一个指针扫一下就可以了。

写高精一定要写对。

:::info[code]
```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define mp make_pair
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int maxn = 60007, ee = 1e9, p = 998244353;
struct BigInt {
    static const ull B = 1e18;
    static const int b = 18;
    vector<ull> a;
    friend istream& operator >> (istream &is, BigInt &o) {
        string s;
        o.a.clear();
        is >> s;
        if (s == "0") return is;
        reverse(s.begin(), s.end());
        ull pw = 1;
        for (auto x : s) {
            if (o.a.empty() || pw == B) {
                o.a.emplace_back(0);
                pw = 1;
            }
            o.a.back() = o.a.back() + (x - '0') * pw;
            pw *= 10;
        }
        return is;
    }
    friend ostream& operator << (ostream &os, const BigInt &o) {
        if (o.a.empty()) {
            os << 0;
            return os;
        }
        for (int i = o.a.size() - 1, c; i >= 0; i--) {
            string s = to_string(o.a[i]);
            if (s.size() != b && i != o.a.size() - 1) {
                c = s.size();
                for (int j = c + 1; j <= b; j++) {
                    os << "0";
                }
            }
            os << s;
        }
        return os;
    }
    BigInt(void) {a.clear();}
    BigInt(ull x) {if (x) a.emplace_back(x);}
    BigInt(int siz, ull x) {a.resize(siz, x);}
    friend BigInt operator + (BigInt x, BigInt o) {
        int siz = max(x.a.size(), o.a.size());
        x.a.resize(siz), o.a.resize(siz);
        BigInt res(siz, 0);
        int d = 0;
        for (int i = 0; i < siz; i++) {
            res.a[i] = x.a[i] + o.a[i] + d;
            d = res.a[i] / B;
            res.a[i] %= B;
        }
        if (d) res.a.emplace_back(d);
        return res;
    }
    bool operator < (BigInt o) {
        if (a.size() < o.a.size()) return 1;
        else if (a.size() > o.a.size()) return 0;
        int siz = a.size();
        for (int i = siz - 1; i >= 0; i--) {
            if (a[i] < o.a[i]) return 1;
            else if (a[i] > o.a[i]) return 0;
        }
        return 0;
    }
    bool operator <= (BigInt o) {
        if (a.size() < o.a.size()) return 1;
        else if (a.size() > o.a.size()) return 0;
        int siz = a.size();
        for (int i = siz - 1; i >= 0; i--) {
            if (a[i] < o.a[i]) return 1;
            else if (a[i] > o.a[i]) return 0;
        }
        return 1;
    }
};
struct Qry {
    BigInt v;
    int id;
    bool operator < (Qry o) {
        return v < o.v;
    }
}n[57];
int ans[57];
int main(void) {
    //freopen("data.in", "r", stdin);
    //freopen("data.out", "w", stdout);
    ios::sync_with_stdio(0), cin.tie(0);

    int T = 1;
    cin >> T;
    for (int i = 1; i <= T; i++) {
        cin >> n[i].v;
        n[i].id = i;
    }
    sort(n + 1, n + 1 + T);
    int r = 1;
    BigInt f1(1), f2(2), f3;
    for (; r <= T && n[r].v <= f2; r++) ans[n[r].id] = 0;
    for (int i = 3; i < maxn; i++) {
        f3 = f1 + f2 + BigInt(1);
        for (; r <= T && n[r].v < f3; r++) ans[n[r].id] = (i - 2) / 2;
        if (r > T) break;
        f1 = f2, f2 = f3;
    }
    for (int i = 1; i <= T; i++) {
        if (n[i].v.a.size() == 1 && n[i].v.a[0] == 6) ans[n[i].id] = 0;
    }
    for (int i = 1; i <= T; i++) {
        cout << ans[i] << "\n";
    }

    return 0;
}
```
:::
