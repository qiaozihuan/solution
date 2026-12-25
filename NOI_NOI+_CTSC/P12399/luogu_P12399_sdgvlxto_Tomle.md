一个神秘解法（？

考虑若单点取负，如果最大子段和变大了，则子段和最大的区间一定都包含取负的点。证明是容易的。

考虑一个特殊情况就是最大子段和是 $0$，此时所有数非正，考虑一个一个取负，增量即为当前为的绝对值，而正负号是容易维护的。所以我们目标是调整所有数非正。

由以上两个观察可以得出一个解法。

首先随便修改一次，得到当前的最大子段和，如果是 $0$，根据以上的分析能得出原序列。

否则我们从前往后做单点取负，直到找到一个位置使得单点取负后最大子段和变大。如果找不到则容易说明最初所有数为非负，而现在全取负了，能得出原序列。

否则记你找到的这个位置为 $p$，$p$ 此时是正数。考虑将 $p$ 后面的数调整为非负，$p$ 前面的是一样的。就是考虑顺着做单点取负，若最大子段和变大，则这个位置调整完为为正数，否则非负。由第一个性质容易得出。

但是如果一个数此时为负数，再将其做一次单点取负是不优的。但是我们可以在下一个位置取负时顺便带上。

现在序列是两端可能为负数，中间都非负。将中间这一段取负然后即可还原原序列。

操作次数上限为 $3n+1$。

建议手写一个 grader。

```cpp
mt19937 rnd(time(0));

namespace grader {
    int n, a[N], A[N];
    void init(int nn) {
        n = nn;
        rep(i, 1, n) a[i] = rnd() % 2000001 - 1e6, A[i] = a[i];
    }
    int ask(int l, int r) {
        rep(i, l, r) a[i] = -a[i];
        int mn = 0, sm = 0, ans = 0;
        rep(i, 1, n) {
            sm += a[i];
            ckmx(ans, sm - mn);
            ckmn(mn, sm);
        }
        return ans;
    }
    int check(int *ans) {
        cout << endl;
        rep(i, 1, n)  cout << A[i] << " "; cout << endl;
        rep(i, 1, n) if (ans[i] != A[i]) return 0;
        return 1;
    }
}

int Cnt;

int n, a[N], b[N], ans[N];

int ask(int l, int r) {
    Cnt++;
    cout << "? " << l << " " << r << endl << flush;
    b[l] ^= 1, b[r + 1] ^= 1;
    int x; cin >> x; return x;
    // int x = grader::ask(l, r); cout << " " << x << endl; return x;
}
void report() {
    cout << "! ";
    rep(i, 1, n) {
        b[i] ^= b[i - 1];
        cout << (ans[i] = b[i] ? -a[i] : a[i]) << " ";
    }
    cout << endl << flush;
}
void Sol() {
    int now = 0;
    rep(i, 1, n) {
        int val = ask(i, i);
        a[i] = val - now;
        now = val;
    }
    report();
}
void solve() {
    memset(b, 0, sizeof(b));
    cin >> n;
    // grader::init(n);
    int val = ask(1, n);
    if (!val) return Sol();
    int pos = 0;
    rep(i, 1, n) {
        int vl = ask(i, i);
        if (vl > val) { pos = i, val = vl; break; }
        val = vl;
    }
    // cout << "!! " << pos << endl;
    if (!pos) return Sol();
    // cout << "!!!!!!!!!!!!   " << pos << endl;
    // rep(i, 1, n) cout << grader::a[i] << "   "; cout << endl;
    int lst = 0;
    rep(i, pos + 1, n) {
        int vl = lst ? ask(i - 1, i) : ask(i, i);
        if (vl > val) val = vl, lst = 0;
        else lst = 1;
        if (i == n) val = vl;
    }
    int lst2 = 0;
    per(i, pos - 1, 1) {
        int vl = lst2 ? ask(i, i + 1) : ask(i, i);
        if (vl > val) val = vl, lst2 = 0;
        else lst2 = 1;
    }
    ask(lst2 ? 2 : 1, lst ? n - 1 : n);
    Sol();
}
int main() {
    int T = 1;
    if (1) rd(T);
    while (T--) solve();
}
```
