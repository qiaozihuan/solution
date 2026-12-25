## 分析
先看第一个条件，满足数位和为 $S$，比较经典的做法，不在此赘述。

再看第二个条件，$x \times D = P$，很自然地想到可以逐一处理每一个位数乘上 $D$ 的结果，再将进位转移到下一个状态。

但是我们会发现，直接这样子写，是不太好还原出最小的答案的（本蒟蒻没有想法），因此，我们可以贪心地从最高位开始填入数字，对于进位，可以枚举低位向高位进的数，如果这个状态可以，则直接加入答案中，因此这里的 `dfs` 相当于一个可行性状态的转移。

在 `dfs` 判断时，就可以将当前枚举出来填的数字是否符合上一轮位所需的进位，若不符合，直接跳过。在代码中体现为，`if (pos > 0 && val / 10 != jw) continue;` 这里的 `pos > 0` 因为最高位根本不需要向前一位进位。

则 $dp$ 状态就是 $dp[pos][sum1][sum2][jw]$ 表示当前填的是第 $pos$ 位，数位和为 $sum1$，乘上 $D$ 后的数位和为 $sum2$，上一位要求当前进位为 $jw$。

然而，直接这么写的话，即使是在 `short` 范围内 $dp$ 也会超出内存。此时，就可以用 `bitset` 优化，因为 $dp$ 的值只有可行与不可行两个状态，为了方便区分是否走过这个状态与方案不可行，可以再引入一个 $vis$ 来标记。

**剪枝**
  - `dfs` 中对于当前位来说，如果后面全部填入 $9$ 也无济于事，则直接 `return 0`。不加的话可能会超时几个点，因为总状态数可能达到 $N \times S \times P \times jw = 1 \times 10^9$。

## 代码
```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define D(x) cout << #x << ": " << x << ' '
#define DE(x) cout << #x << ": " << x << '\n'
#define pii pair<ll, ll>
#define mkp(x, y) make_pair(x, y)
#define pl p << 1
#define pr p << 1 | 1
using namespace std;
namespace fast_IO {
#define IOSIZE 100000
    unsigned int precision = 6, POW[10] = {1, 10, 100, 1000, 10000, 100000, 1000000, 10000000, 100000000, 1000000000};
    char obuf[IOSIZE], *p3 = obuf;
    char ibuf[IOSIZE], *p1 = ibuf, *p2 = ibuf;
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
    template<typename T> inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !(ch>47 and ch<58) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while ((ch>47 and ch<58)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
    template<typename T> inline void print(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) print(x / 10); putchar(x % 10 + 48); }
    inline bool read(char &s) { while (s = getchar(), isspace(s) and s != EOF); return s != EOF; }
    inline void print(char x) { putchar(x); }
    inline bool read(char *s) { char ch; while (ch = getchar(), (ch<33) && ch != EOF); if (ch == EOF) return false; while (!(ch<33) and (ch != EOF)) *s++ = ch, ch = getchar(); *s = '\0'; return true; }
    inline void print(char *x) { while (*x) putchar(*x++); }
    inline void print(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
    inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), (ch<33) and ch != EOF); if (ch == EOF) return false; while (!(ch<33)) s += ch, ch = getchar(); return true; }
    inline void print(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
    inline bool read(bool &b) { char ch; while(ch=getchar(), (ch<33) and ch != EOF); return ch == EOF ?false :(b=ch^48, true); }
    inline void print(bool b) { putchar(b+48); }
    inline bool read(double &x) { char ch = getchar(); int f = 1; for(x=0; (ch<48 or 57<ch) and (ch != EOF); ch=getchar()) if(ch == '-')    f = -1; if(ch == EOF)   return false; for(x=0; 47<ch and ch<58; ch=getchar())   x = x*10 + (ch^48); if(ch != '.')   return x *= f, true; double y = 0.1; for(ch=getchar(); 47<ch and ch<58; ch=getchar())   x += y*(ch^48), y /= 10; return x *= f, true; }
    inline void print(double x) { if(x < 0) putchar('-'), x = -x; if(!precision) print((unsigned long long)(x-(unsigned long long)(x)>=0.5 ?x+1 :x)); else { unsigned long long xx = x; double y = ((x-xx)*POW[precision]); unsigned long long yy = (y-(unsigned long long)(y)>=0.5 ?y+1 :y); if(yy == POW[precision])  xx++, yy = 0; print(xx), putchar('.'); for(int j=precision-1; ~j; j--)  putchar(48+yy/POW[j]%10); } }
    template<typename T, typename... T1> inline int read(T& a, T1&... other) { return read(a) + read(other...); }
    template<typename T, typename... T1> inline void print(T a, T1... other) { print(a), print(other...); }
    template<typename T> inline T read() { T a; return read(a), a; }
    struct Fast_IO {
        bool flag = 1;
        inline ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); }
        inline void SetPrecision(int x) { if(x > 9) throw std::runtime_error("Precision too high!"); else if(x < 0) throw std::runtime_error("Precision too low!"); else precision = x; }
        inline operator bool() { return flag; }
    } io;
    Fast_IO& operator >> (Fast_IO &io, char *b) { return io.flag &= read(b), io; }
    template<typename T> Fast_IO& operator >> (Fast_IO &io, T &b) { return io.flag &= read(b), io; }
    template<typename T> Fast_IO& operator << (Fast_IO &io, T b) { return print(b), io; }
#define cout io
#define cin io
#define endl '\n'
} using namespace fast_IO;
mt19937_64 rng(chrono ::steady_clock ::now().time_since_epoch().count());
constexpr ll MOD = 998244353ll, inf = 1ll << 60;
constexpr double eps = 1e-10;
ll tt;
ll n, m, k, qq;
ll s, d, p;
ll ans[110];
bitset<1005> vis[105][905][10];
bitset<1005> dp[105][905][10];

bool dfs(ll pos, ll sum1, ll sum2, ll jw)
{
    if (sum1 > s || sum2 > p)
        return 0;
    if (s - sum1 > 9 * (n - pos) || p - sum2 > 9 * (n - pos))
        return 0;
    if (pos >= n)
        return (sum1 == s && sum2 == p);
    if (vis[pos][sum1][jw][sum2])
        return dp[pos][sum1][jw][sum2];
    // DE(dp[pos][sum1][jw][sum2]);
    vis[pos][sum1][jw][sum2] = 1;
    ll down = (pos == 0);
    ll up_jw = (pos == n - 1 ? 0 : d - 1);
    for (int i = down; i <= 9; i++)
        for (int j = 0; j <= up_jw; j++)
        {
            ll val = i * d + j;
            if (pos > 0 && val / 10 != jw)
                continue;
            ll nxtsum1 = sum1 + i;
            ll nxtsum2 = sum2 + val % 10 + (pos == 0 ? val / 10 : 0);
            if (dfs(pos + 1, nxtsum1, nxtsum2, j))
            {
                ans[pos] = i;
                return dp[pos][sum1][jw][sum2] = 1;
            }
        }
    return dp[pos][sum1][jw][sum2] = 0;
}

void solve()
{
    cin >> n >> s >> p >> d;
    if (s > 9 * n || p > 9 * n + 8)
        return cout << "-1\n", void();
    if (!dfs(0, 0, 0, 0))
        return cout << "-1\n", void();
    for (int i = 0; i < n; i++)
        cout << ans[i];
}

int main()
{
    // ios ::sync_with_stdio(0), cin.tie(0), cout.tie(0);
#ifdef HJ
    freopen("in.txt", "r", stdin);
#endif
#ifdef LOG
    freopen("out.txt", "w", stdout);
#endif
    for (tt = 1; tt--;)
        solve();
    return 0;
} 
```
