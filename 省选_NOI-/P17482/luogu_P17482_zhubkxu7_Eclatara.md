~~格雷码？CCF🐎\*4~~

**声明：部分卡壳的地方得到了 AI 的提示，文章经过了 deepseek 的润色和笔误修改。**

下面给出一个更有启发意义的做法：

首先前面的内容和完善程序一样 $A=1,B=-1$，$a_{i,j} \in \{-1,1\}$ 表示第 $i$ 个选手第 $j$ 个题目的答案，$t_i \in \{-1,1\}$ 表示第 $i$ 题答案。

那么每个人的得分为：$r_i=\frac{m+\sum_{j=1}^m a_{i,j}t_j}{2}$

那么即转化为 $\sum_{i=1}^n\left|m-2x_i+\sum_{j=1}^m a_{i,j}t_j\right|$ 最大化的问题。

考虑和原题一样记 $c_i=m-2x_i$

考虑到

$$\sum_{i=1}^n\left|m-2x_i+\sum_{j=1}^m a_{i,j}t_j\right|=\sum_{i=1}^n \max_{s\in{-1,1}}s(c_i+\sum_{j=1}^m a_{i,j}t_j)
$$

得到

$$
\begin{aligned}
2Ans
&=\max_{s,t \in \{-1,1\}}\sum_{i=1}^n s_i\left(c_i+\sum_{j=1}^m a_{i,j}t_j\right)\\
&=\max_{s,t \in \{-1,1\}}\left(\sum_{i=1}^nc_is_i+\sum_{j=1}^mt_j\sum_{i=1}^n s_ia_{i,j}\right)\\
&\le\max_{s,t \in \{-1,1\}}\left(\sum_{i=1}^nc_is_i+\sum_{j=1}^m \left|\sum_{i=1}^n s_ia_{i,j}\right|\right)
\end{aligned}
$$

记

$$
L(s)=\sum_{i=1}^n c_is_i,\qquad
H(s)=\sum_{j=1}^m\left|\sum_{i=1}^n s_ia_{i,j}\right|.
$$

对于 $s,-s$ 两个状态，很容易发现只需要保留一个，不妨让 $s_n=1$。此时这一对状态能够取得的最优值为 $H(s)+|L(s)|$，于是只需要枚举前 $n-1$ 个 $s_i$。

注意到：**每道题对 $H$ 的贡献只依赖于它与状态 $S$ 的 Hamming 距离**。(此处获得了 AI 的点播，注意力有些牛了)。

对于第 $j$ 道题，将绝对值内部整体乘上 $a_{n,j}$，得到:

$$
\left|\sum_{i=1}^n s_ia_{i,j}\right|
=
\left|1+\sum_{i=1}^{n-1}s_i a_{i,j}a_{n,j}\right|.
$$

将前 $n-1$ 个 $s_i$ 编成二进制状态 $S$，其中第 $i$ 位为 $1$ 表示 $s_i=-1$（即 $s_i$ 取负号）。相应地，对第 $j$ 道题构造一个状态 $P_j$，其第 $i$ 位为 $1$ 当且仅当 $a_{i,j}\ne a_{n,j}.$

于是 $P_j$ 的第 $i$ 位刻画了 $a_{i,j}a_{n,j}$ 的符号：若该位为 $1$，则 $a_{i,j}a_{n,j}=-1$；否则为 $+1$。

不妨令:$d=\operatorname{popcount}(S\oplus P_j),$即 $S$ 与 $P_j$ 的 Hamming 距离。

由定义，$d$ 恰好是满足“$s_i$ 与 $a_{i,j}a_{n,j}$ 异号”的位置个数：这些位置在 $S$ 与 $P_j$ 上取值不同，对应 $s_i a_{i,j}a_{n,j}=-1$；其余 $n-1-d$ 个位置同号，对应 $+1$。

因此:
$$\left|\sum_{i=1}^n s_ia_{i,j}\right|=|1+(n-1-d)-d|=|n-2d|$$

也就是说，**一道题对状态 $S$ 的贡献只与 $S$ 和 $P_j$ 的 Hamming 距离有关**，与具体是哪一道题无关。

于是可以按 $P$ 值把题目归类。记 $cnt[P]=\operatorname{card}\{j\mid P_j=P\},
k[X]=|n-2\operatorname{popcount}(X)|,$

那么 $H[S]=\sum_P cnt[P]\,K[S\oplus P]$

这正是异或卷积的标准形式，可以用 FWT 一次性求出所有 $H[S]$。

$L[S]$ 的计算要简单得多：

令: $C=\sum_{i=1}^n c_i,$

那么对于状态 $S$（仍固定 $s_n=1$），

$$
\begin{aligned}
L[S] =\sum_{i=1}^n c_is_i
=c_n+\sum_{i=1}^{n-1}c_is_i
=C-2\sum_{i\in S}c_i.
\end{aligned}
$$

所有子集的 $\sum_{i\in S}c_i$ 可以使用 lowbit 递推在 $O(2^{n-1})$ 内求出。

因此最终只需要枚举所有 $S$，取 $\max_S\left(H[S]+|L[S]|\right).$

若最优状态满足 $L[S]<0$，说明在 $s$ 与 $-s$ 这一对中，我们真正要选的是 $-s$，即应该将所有 $s_i$ 整体取反。

确定最终的 $s_i$ 后，对于每一道题重新计算 $v_j=\sum_i s_ia_{i,j}.$

由于表达式对每个 $t_j$ 独立取最优，故当 $v_j\ge0$ 时标准答案取 `A`（即 $t_j=1$），否则取 `B`（即 $t_j=-1$），即可构造出一组达到最优的标准答案。

时间复杂度为$O(nm+n2^{n-1})$。

下面是让deepseek进行了卡常的代码，比没卡常的累计快了40ms:

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
namespace fast_IO {
#define IOSIZE 100000
    char ibuf[IOSIZE], obuf[IOSIZE], *p1 = ibuf, *p2 = ibuf, *p3 = obuf;
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
#define isdigit(ch) (ch>47&&ch<58)
#define isspace(ch) (ch<33)
    template<typename T> inline T read() { T s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s * w; }
    template<typename T> inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
    template<typename T> inline void print(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) print(x / 10); putchar(x % 10 + 48); }
    inline bool read(char &s) { while (s = getchar(), isspace(s)); return true; }
    inline bool read(char *s) { char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) *s++ = ch, ch = getchar(); *s = '\000'; return true; }
    inline void print(char x) { putchar(x); }
    inline void print(char *x) { while (*x) putchar(*x++); }
    inline void print(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
    inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) s += ch, ch = getchar(); return true; }
    inline void print(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
    inline bool read(bool &b) { char ch; while(ch=getchar(), isspace(ch)); b=ch^48; return true; }
    inline void print(bool b) { putchar(b+48); }
    template<typename T, typename... T1> inline int read(T& a, T1&... other) { return read(a) + read(other...); }
    template<typename T, typename... T1> inline void print(T a, T1... other) { print(a), print(other...); }
    struct Fast_IO { ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); } } io;
    template<typename T> Fast_IO& operator >> (Fast_IO &io, T &b) { return read(b), io; }
    template<typename T> Fast_IO& operator << (Fast_IO &io, T b) { return print(b), io; }
#define cout io
#define cin io
#define endl '\n'
} using namespace fast_IO;

const int MAXN = 1 << 17;
int cnt[MAXN], kk[MAXN], s1[MAXN], LL[MAXN];
ll hh[MAXN];

inline void fwt_i(int *a, int n) {
    for (int i = 1; i < n; i <<= 1) {
        int step = i << 1;
        for (int j = 0; j < n; j += step) {
            int *p = a + j, *q = p + i;
            for (int k = 0; k < i; ++k) {
                int x = p[k], y = q[k];
                p[k] = x + y;
                q[k] = x - y;
            }
        }
    }
}

inline void fwt_l(ll *a, int n) {
    for (int i = 1; i < n; i <<= 1) {
        int step = i << 1;
        for (int j = 0; j < n; j += step) {
            ll *p = a + j, *q = p + i;
            for (int k = 0; k < i; ++k) {
                ll x = p[k], y = q[k];
                p[k] = x + y;
                q[k] = x - y;
            }
        }
    }
}

int main() {
    int n, m;
    cin >> n >> m;
    int x[20];
    for (int i = 0; i < n; ++i) cin >> x[i];
    static char a[20][305];
    for (int i = 0; i < n; ++i) cin >> a[i];

    int N = 1 << (n - 1);

    for (int j = 0; j < m; ++j) {
        int p = 0;
        char An = a[n - 1][j];
        for (int i = 0; i < n - 1; ++i) {
            if (a[i][j] != An) p |= (1 << i);
        }
        ++cnt[p];
    }

    for (int i = 0; i < N; ++i) {
        int pc = __builtin_popcount((unsigned)i);
        int v = n - 2 * pc;
        kk[i] = v < 0 ? -v : v;
    }

    fwt_i(cnt, N);
    fwt_i(kk, N);
    for (int i = 0; i < N; ++i) hh[i] = (ll)cnt[i] * kk[i];
    fwt_l(hh, N);

    int C = 0;
    int c[20];
    for (int i = 0; i < n; ++i) {
        c[i] = m - 2 * x[i];
        C += c[i];
    }

    s1[0] = 0;
    LL[0] = C;
    for (int i = 1; i < N; ++i) {
        int lb = i & (-i);
        s1[i] = s1[i ^ lb] + c[__builtin_ctz((unsigned)lb)];
        LL[i] = C - 2 * s1[i];
    }

    ll best = LLONG_MIN;
    int bstid = 0;
    for (int i = 0; i < N; ++i) {
        int av = LL[i] < 0 ? -LL[i] : LL[i];
        ll val = hh[i] + (ll)N * av;
        if (val > best) {
            best = val;
            bstid = i;
        }
    }

    int s[20];
    for (int i = 0; i < n - 1; ++i) {
        s[i] = (bstid & (1 << i)) ? -1 : 1;
    }
    s[n - 1] = 1;
    if (LL[bstid] < 0) {
        for (int i = 0; i < n; ++i) s[i] = -s[i];
    }

    string ans(m, 'A');
    for (int j = 0; j < m; ++j) {
        int v = 0;
        for (int i = 0; i < n; ++i) {
            v += s[i] * (a[i][j] == 'A' ? 1 : -1);
        }
        ans[j] = (v >= 0) ? 'A' : 'B';
    }
    cout << ans;
}
```
