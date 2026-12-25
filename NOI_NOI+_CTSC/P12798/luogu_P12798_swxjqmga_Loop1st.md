考虑一个比较乱搞的暴力：每次找到所有非 $0$ 数字最多的位数，将所有这个位置非 $0$ 的点放在一个集合，其余点继续往下找，然后发现 $10$ 次之后只剩下一个数，且第 $i - 1$ 次得到的集合中，只要查询剩下 $10 - i + 1$ 次就可以唯一确定，且第 $1$ 次顺带判断了询问的数是不是在这个集合。

时间复杂度 $\mathcal{O}(nmk)$，其中 $n = 5982, m = 20000, k = 10$，常数较小，询问次数 $\le 10$。
```cpp
namespace Loop1st {
struct Bigint {
    int num[N], len;
    int& operator [] (const int &x) { return num[x]; }
    void operator *= (const int &x) {
        for (int i = 0; i < len; i++) num[i] *= x;
        for (int i = 0; i < len; i++) num[i + 1] += num[i] / 10, num[i] %= 10;
        while (num[len]) num[len + 1] += num[len] / 10, num[len] %= 10, len++;
    }
} fac[M + 1];
int realAns;
vector<int>pick, r[11];
vector<pii>info;
int ask(int x) {
    cout << "? " << x << endl;
    int v = fac[realAns][x];
    // dbg(v);
    cin >> v;
    info.push_back({x, v});
    return v;
}
void answer(int x) {
    cout << "! " << x << endl;
    string _; cin >> _;
}
void init() {
    fac[0][0] = 1; fac[0].len = 1;
    for (int i = 1; i <= M; i++) {
        fac[i] = fac[i - 1], fac[i] *= i;
        r[0].push_back(i);
    }
    for (int t = 1; t <= 10; t++) {
        vector<int>cnt(N, 0), pos;
        int mx = 0;
        for (int x : r[t - 1]) for (int i = 0; i < fac[x].len; i++) cnt[i] += (bool)fac[x][i], mx = max(mx, fac[x].len);
        for (int i = 0; i < mx; i++) pos.push_back(i);
        sort(pos.begin(), pos.end(), [&](const int &x, const int &y) { return cnt[x] > cnt[y]; });
        pick.push_back(pos[0]);
        for (int x : r[t - 1]) if (!fac[x][pos[0]]) r[t].push_back(x);
    }
}
void Main(int tc) {
    // cin >> realAns;
    info.clear();
    for (int t = 1; t <= 10; t++) {
        int p = pick[t - 1];
        if (!ask(p)) continue;
        for (int i = 1; i + t <= 10 && i + p < 20000; i++) ask(i + p);
        for (int x : r[t - 1]) {
            bool fl = 1;
            for (auto [k, v] : info) fl &= fac[x][k] == v;
            if (fl) {
                answer(x);
                return ;
            }
        }
    }
    answer(r[10][0]);
}

}
```
