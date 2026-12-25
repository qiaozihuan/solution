# 28pts

注意到可以用十分朴素的数位动态规划来拿前两个包，应该没什么好说的吧。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
#define pb push_back
#define rep(x, y, z) for (int x = (y); x <= (z); x++)
#define per(x, y, z) for (int x = (y); x >= (z); x--)
#define rp(x, y) for (int x = 1; x <= (y); x++)
#define pr(x, y) for (int x = (y); x >= 1; x--)
namespace IO
{
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
    inline bool blank(const char x) { return !(x ^ 32) || !(x ^ 10) || !(x ^ 13) || !(x ^ 9); }
    template <typename Tp>
    inline void Rd(Tp &x) { x = 0; register bool z = true; register char a = gc(); for (; !isdigit(a); a = gc()) if (a == '-') z = false; for (; isdigit(a); a = gc()) x = (x << 1) + (x << 3) + (a ^ 48); x = (z ? x : ~x + 1); }
    inline void Rd(double &x) { x = 0.0; register bool z = true; register double y = 0.1; register char a = gc(); for (; !isdigit(a); a = gc()) if (a == '-') z = false; for (; isdigit(a); a = gc()) x = x * 10 + (a ^ 48); if (a != '.') return x = z ? x : -x, void(); for (a = gc(); isdigit(a); a = gc(), y /= 10) x += y * (a ^ 48); x = (z ? x : -x); }
    inline void Rd(char &x) { for (x = gc(); blank(x) && (x ^ -1); x = gc()); }
    inline void Rd(char *x) { register char a = gc(); for (; blank(a) && (a ^ -1); a = gc()); for (; !blank(a) && (a ^ -1); a = gc()) *x++ = a; *x = 0; }
    inline void Rd(string &x) { x = ""; register char a = gc(); for (; blank(a) && (a ^ -1); a = gc()); for (; !blank(a) && (a ^ -1); a = gc()) x += a; }
    template <typename T, typename... Tp>
    inline void Rd(T &x, Tp &...y) { Rd(x), Rd(y...); }
    template <typename Tp>
    inline void Rt(Tp x) { if (!x) return pc(48), void(); if (x < 0) pc('-'), x = ~x + 1; register int len = 0; register char tmp[64]; for (; x; x /= 10) tmp[++len] = x % 10 + 48; while (len) pc(tmp[len--]); }
    inline void Rt(const double x)
    {
        register int a = 6; register double b = x, c = b;
        if (b < 0) pc('-'), b = -b, c = -c;
        register double y = 5 * powl(10, -a - 1); b += y, c += y;
        register int len = 0; register char tmp[64]; if (b < 1) pc(48); else for (; b >= 1; b /= 10) tmp[++len] = floor(b) - floor(b / 10) * 10 + 48;
        while (len) pc(tmp[len--]); pc('.'); for (c *= 10; a; a--, c *= 10) pc(floor(c) - floor(c / 10) * 10 + 48);
    }
    inline void Rt(const pair<int, double> x)
    {
        register int a = x.first;
        if (a < 7)
        {
            register double b = x.second, c = b; if (b < 0) pc('-'), b = -b, c = -c; register double y = 5 * powl(10, -a - 1);
            b += y, c += y; register int len = 0; register char tmp[64];
            if (b < 1) pc(48); else for (; b >= 1; b /= 10) tmp[++len] = floor(b) - floor(b / 10) * 10 + 48;
            while (len) pc(tmp[len--]); a && (pc('.')); for (c *= 10; a; a--, c *= 10) pc(floor(c) - floor(c / 10) * 10 + 48);
        } else cout << fixed << setprecision(a) << x.second;
    }
    inline void Rt(const char x) { pc(x); }
    inline void Rt(const bool x) { pc(x ? 49 : 48); }
    inline void Rt(char *x) { fputs(x, stdout); }
    inline void Rt(const char *x) { fputs(x, stdout); }
    inline void Rt(const string &x) { fputs(x.c_str(), stdout); }
    template <typename T, typename... Tp>
    inline void Rt(T x, Tp... y) { Rt(x), Rt(y...); }
};
using namespace IO;
const int N = 1e5 + 10;
const int mod = 1e9 + 7;
int a[N], cnt, dp[N][10], n, q; string x;
ll dfs(int u, int st, bool op)
{
    if (!u) return 1;
    if (!op && ~dp[u][st]) return dp[u][st];
    int up = op ? a[u] : 9;
    ll ans = 0;
    for (int i = 0; i <= up; i++)
    {
        if (st == 1 && i == 3) continue;
        int tmp = dfs(u - 1, i, op && i == a[u]);
        ans = (ans + tmp) % mod;
    }
    if (!op) dp[u][st] = ans;
    return ans;
}
ll get(string x) { reverse(x.begin(), x.end()); cnt = 0; for (auto c : x) a[++cnt] = (c ^ 48); return dfs(cnt, -1, true); }
inline void solve()
{
	Rd(n, q, x), Rt(get(x), '\n');
    pr(_, q)
    {
        int op, l, r; Rd(op, l, r);
        if (op == 1) { memset(dp, -1, sizeof dp); Rt(get(x.substr(l - 1, r - l + 1)), '\n'); }
        else x[l - 1] = (r + '0');
    }
}
signed main()
{
	cin.tie(nullptr)->sync_with_stdio(false);
	int _ = 1;
    memset(dp, -1, sizeof dp);
	// cin >> _;
	while (_--) solve();
	return 0;
}
```

如果你觉得我的代码长得太丑，那还是往下看吧。

# 100pts

## 注意

重要的事情说三遍。

**不需要推矩阵！**

**不需要推矩阵！**

**不需要推矩阵！**

## 思路

考虑优化。注意到原来的算法每次查询的复杂度都是 $\Theta(N)$ 的，对这道题肯定是超时的（那不然呢）。考虑使用矩阵乘法和线段树进行优化：线段树的每个节点存储**区间对应的转移矩阵**。所以，**区间查询**就相当于**矩阵相乘**，**单点修改**相当于是**更新矩阵**。

所以我们从左到右（即从高位到低位）去做数位动态规划。我们的状态**只有两个标记**：

- up 是紧约束，若 up 为 1，表示前面填的数字**完全等于原串前缀**，下一位最多只能填当前位的数字，为 0 就可以随便填。
- las 标记上一位是不是 1，如果是，那么这一位就不能填 3，否则随便填。

注意到一共有四种情况，因此，矩阵大小为 $4 \times 4$。最终答案是把所有能到达的合法状态的方案加起来，也就是矩阵的第 0 行求和（详见代码）。

我这边用的是**复合转移**，即前半段用一个矩阵，后半段用另一个，因为矩阵乘法**满足结合律**。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
// using ll = long long;
#define int long long
#define pb push_back
#define rep(x, y, z) for (int x = (y); x <= (z); x++)
#define per(x, y, z) for (int x = (y); x >= (z); x--)
#define rp(x, y) for (int x = 1; x <= (y); x++)
#define pr(x, y) for (int x = (y); x >= 1; x--)
#define rd(x, y) for (int x = 0; x <= (y); x++)
// 快读快写
namespace IO
{
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
    inline bool blank(const char x) { return !(x ^ 32) || !(x ^ 10) || !(x ^ 13) || !(x ^ 9); }
    template <typename Tp>
    inline void Rd(Tp &x) { x = 0; register bool z = true; register char a = gc(); for (; !isdigit(a); a = gc()) if (a == '-') z = false; for (; isdigit(a); a = gc()) x = (x << 1) + (x << 3) + (a ^ 48); x = (z ? x : ~x + 1); }
    inline void Rd(double &x) { x = 0.0; register bool z = true; register double y = 0.1; register char a = gc(); for (; !isdigit(a); a = gc()) if (a == '-') z = false; for (; isdigit(a); a = gc()) x = x * 10 + (a ^ 48); if (a != '.') return x = z ? x : -x, void(); for (a = gc(); isdigit(a); a = gc(), y /= 10) x += y * (a ^ 48); x = (z ? x : -x); }
    inline void Rd(char &x) { for (x = gc(); blank(x) && (x ^ -1); x = gc()); }
    inline void Rd(char *x) { register char a = gc(); for (; blank(a) && (a ^ -1); a = gc()); for (; !blank(a) && (a ^ -1); a = gc()) *x++ = a; *x = 0; }
    inline void Rd(string &x) { x = ""; register char a = gc(); for (; blank(a) && (a ^ -1); a = gc()); for (; !blank(a) && (a ^ -1); a = gc()) x += a; }
    template <typename T, typename... Tp>
    inline void Rd(T &x, Tp &...y) { Rd(x), Rd(y...); }
    template <typename Tp>
    inline void Rt(Tp x) { if (!x) return pc(48), void(); if (x < 0) pc('-'), x = ~x + 1; register int len = 0; register char tmp[64]; for (; x; x /= 10) tmp[++len] = x % 10 + 48; while (len) pc(tmp[len--]); }
    inline void Rt(const double x)
    {
        register int a = 6; register double b = x, c = b;
        if (b < 0) pc('-'), b = -b, c = -c;
        register double y = 5 * powl(10, -a - 1); b += y, c += y;
        register int len = 0; register char tmp[64]; if (b < 1) pc(48); else for (; b >= 1; b /= 10) tmp[++len] = floor(b) - floor(b / 10) * 10 + 48;
        while (len) pc(tmp[len--]); pc('.'); for (c *= 10; a; a--, c *= 10) pc(floor(c) - floor(c / 10) * 10 + 48);
    }
    inline void Rt(const pair<int, double> x)
    {
        register int a = x.first;
        if (a < 7)
        {
            register double b = x.second, c = b; if (b < 0) pc('-'), b = -b, c = -c; register double y = 5 * powl(10, -a - 1);
            b += y, c += y; register int len = 0; register char tmp[64];
            if (b < 1) pc(48); else for (; b >= 1; b /= 10) tmp[++len] = floor(b) - floor(b / 10) * 10 + 48;
            while (len) pc(tmp[len--]); a && (pc('.')); for (c *= 10; a; a--, c *= 10) pc(floor(c) - floor(c / 10) * 10 + 48);
        } else cout << fixed << setprecision(a) << x.second;
    }
    inline void Rt(const char x) { pc(x); }
    inline void Rt(const bool x) { pc(x ? 49 : 48); }
    inline void Rt(char *x) { fputs(x, stdout); }
    inline void Rt(const char *x) { fputs(x, stdout); }
    inline void Rt(const string &x) { fputs(x.c_str(), stdout); }
    template <typename T, typename... Tp>
    inline void Rt(T x, Tp... y) { Rt(x), Rt(y...); }
} using namespace IO;
const int N = 1e5 + 10;
const int mod = 1e9 + 7;
const int num[2] = {1, 3};
int n, q, dp[2][2]; char S[N];
inline void add(int &x, int v) { x = (x + v) % mod; }
struct matrix // 矩阵
{
    int mat[4][4]; matrix() { memset(mat, 0, sizeof mat); }
    int get() { int res = 0; rd(i, 3) add(res, mat[0][i]); return res; }
} w[N << 2], M; // M 是单位矩阵
matrix operator *(const matrix &ma, const matrix &mb) // 重载乘法运算符
{ matrix res; rd(k, 3) rd(i, 3) rd(j, 3) add(res.mat[i][j], ma.mat[i][k] * mb.mat[k][j]); return res; }
inline matrix create(int pos) // 生成一位的状态转移矩阵。
{
    matrix res = matrix();
    rd(up, 1) rd(las, 1)
    {
        int lim = (up ? 9 : (S[pos] ^ 48));
        rd(now, lim) // 当前可填的数
        {
            int newlas = 0; if (now == num[las]) newlas = las + 1; else if (now == 1) newlas = 1; if (newlas == 2) continue;
            add(res.mat[(up << 1) + las][((up | (now < lim)) << 1) + newlas], 1);
        }
    }
    return res;
}
// 接下来是基础的线段树维护
inline void pushup(int u) { w[u] = w[u << 1] * w[u << 1 | 1]; }
inline void build(int u, int l, int r)
{
    if (l == r) return w[u] = create(l), void();
    int mid = (l + r) >> 1; build(u << 1, l, mid), build(u << 1 | 1, mid + 1, r);
    pushup(u);
}
inline void update(int u, int l, int r, int pos)
{
    if (l == r) return w[u] = create(l), void();
    int mid = (l + r) >> 1; if (pos <= mid) update(u << 1, l, mid, pos); else update(u << 1 | 1, mid + 1, r, pos);
    pushup(u);
}
inline matrix query(int u, int l, int r, int x, int y)
{
    if (x <= l && r <= y) return w[u]; if (r < x || y < l) return M;
    int mid = (l + r) >> 1; return query(u << 1, l, mid, x, y) * query(u << 1 | 1, mid + 1, r, x, y);
}
inline void solve()
{
	Rd(n, q), Rd(S + 1); rd(i, 3) M.mat[i][i] = 1; build(1, 1, n), Rt(query(1, 1, n, 1, n).get(), '\n');
    // 根据题目意思做即可
    pr(_, q)
    {
        int op, x, y; Rd(op);
        if (op == 1) Rd(x, y), Rt(query(1, 1, n, x, y).get(), '\n');
        else Rd(x, y), S[x] = (y ^ 48), update(1, 1, n, x);
    }
} signed main() { int T = 1; /*Rd(T);*/ pr(_, T) solve(); return 0; }
```
