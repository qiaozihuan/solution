# P8973 题解

[题目传送门](https://www.luogu.com.cn/problem/P8973)

优雅的 $O(n)$ 换根题解。

# 分析

先考虑 $O(n^2)$ 做法。

合法点集的定义与题目中的连接点集类似，只不过要求点的数量 $\ge 1$ 即可。

定义 $dp_{u}$ 为在子树 $u$ 中，一共有多少个**包含** $u$ 的合法点集。转移方程是是显然的：

$$dp_{u} = \sum_{v \in son(u)}(2 \times dp_{v} - 1) + 1$$

其中 $2 \times dp_v + 1$ 表示的是在子树 $v$ 中，**不一定包含** $v$ 的合法点集。

最后，对于每一个根 $rt$，进行以上的状态转移并计算答案。为了简化方程，令 $f_{u} = 2 \times dp_{u} - 1$，则答案计算方式如下：

$$ans_{rt} = \sum_{v1,v2 \in son(rt),v1<v2}(f_{v1} \times f_{v2}) + \sum_{v \in son(rt)}f_{v}$$

原因是显然的：既然 $rt$ 一定要选，那么选 $1 \sim 2$ 个子树的**合法点集**自然就能得到题目要求的**连接点集**。

考虑优化到 $O(n)$ 发现。优化是显然的。因为 $dp$ 数组的转移方程是线性的。这意味着我们可以很方便地剥离掉其中一个子树的贡献。于是用经典的两次深搜来进行换根 DP。从 $u$ 的答案转移到 $v$ 的答案时，暂时剥离掉子树 $v$ 的影响，然后把剥离后的子树 $u$ 作为子树 $v$ 的子树加到子树 $v$ 上即可。最后在递归的同时走一遍计算 $ans_{u}$ 的流程。

如此我们便在 $O(n)$ 的时间内，处理出了每一个点作为根的答案。

不要忘了特判 $n = 1$。

# AC Code

```cpp
#include <bits/stdc++.h>
#define pb push_back
// 取模的最高境界是不出现取模
#define add(x, y) (((x) + (y)) % mod)
#define addto(x, y) ((x) = add((x), (y)))
#define minus(x, y) (((x) - (y) + (mod)) % (mod))
#define minusto(x, y) ((x) = minus((x), (y)))
#define times(x, y) ((1ll * (x) * (y)) % (mod))
#define timesto(x, y) ((x) = times((x), (y)))
#define divide(x, y) (times(x, inv(y)))
#define divideto(x, y) ((x) = divide((x), (y)))
#define isnumber(x) (((x) >= '0') && ((x) <= '9'))
using namespace std;
template<typename T, typename = enable_if_t<std::is_same<T, int>::value || is_same<T, long long>::value>>
inline T read(T &x) { 
	T f = 1; x = 0; char s = getchar();
	while(!isnumber(s)) {if(s == '-') f = -1; s = getchar();}
	while(isnumber(s)) x = (x << 1) + (x << 3) + (s ^ '0'), s = getchar();
	return x *= f;
}
inline int read(char* s) {return scanf("%s", s);}
inline double read(double &x) {scanf(REAL_INPUT_FORMAT_STR, &x); return x;}
inline string& read(string& s) {cin >> s; return s;}
template<typename T, typename... Args> inline void read(T& x, Args&... args) {read(x); read(args...);}
inline void print(bool x, char suf = 0) {if(x) putchar('1'); else putchar('0'); if(suf) putchar(suf);}
template<typename T, typename = enable_if_t<std::is_same<T, int>::value || std::is_same<T, long long>::value>>
inline void print(T x, char suf = 0, int base = 10) {
	if(x < 0) {putchar('-'); x = -x;}
	if(x >= base) print(x / base, 0, base);
	putchar(48 ^ (x % base));
	if(suf) putchar(suf);
}
template<typename T, typename = enable_if_t<std::is_same<T, char*>::value || is_same<T, const char*>::value>>
inline void print(T s, char suf = 0) {printf("%s", s); if(suf) putchar(suf);}
inline void print(double x, char suf = 0, int digits = 2) {
	printf(REAL_OUTPUT_FORMAT_STR, static_cast<signed>(digits), x);
	if(suf) putchar(suf);
}
template<typename T> inline void prints(T x) {print(x, '\n');}
template<typename T, typename... Args> inline void prints(T x, Args... args) {print(x, ' '); prints(args...);}
template<typename... Args> inline void print(Args... args) {prints(args...);}
template<typename T> inline void printarr(T a[], int n) {
	int i; for(i = 1 ; i + 8 <= n ; i += 8) {
		print(a[i], ' '); print(a[i+1], ' ');
		print(a[i+2], ' '); print(a[i+3], ' ');
		print(a[i+4], ' '); print(a[i+5], ' ');
		print(a[i+6], ' '); print(a[i+7], ' ');
	}
	while(i <= n) {print(a[i], ' '); i++;}
	putchar('\n');
}
template<typename T> inline void readarr(T a[], int n) {
	int i; for(i = 1 ; i + 8 <= n ; i += 8) {
		read(a[i]); read(a[i+1]);
		read(a[i+2]); read(a[i+3]);
		read(a[i+4]); read(a[i+5]);
		read(a[i+6]); read(a[i+7]);
	}
	while(i <= n) {read(a[i]); i++;}
}
void solve();
signed main() {
    int cx = 1;
    // read(cx);
    while(cx--) {
        solve();
    }
    return 0;
}
const int N = 3e3 + 5;
const int mod = 1e9 + 7;
int n, dp[N];
vector<int> a[N];
long long sum = 0;
void dfs1(int u, int f) {
    dp[u] = 1;
    for(int v : a[u]) {
        if(v == f) continue;
        dfs1(v, u);
        addto(dp[u], minus(times(dp[v], 2), 1));
    }
}
void dfs2(int u, int f) {
    int ans = 0;
    vector<int> vec;
    for(int v : a[u]) {
        vec.pb(minus(times(dp[v], 2), 1));
    }
    for(int i = 1 ; i < vec.size() ; i++) {
        addto(ans, times(vec[i], vec[i-1]));
        addto(vec[i], vec[i-1]);
    }
    addto(ans, vec[vec.size()-1]);
    sum ^= static_cast<long long>(ans) * u;
    for(int v : a[u]) {
        if(v == f) continue;
        minusto(dp[u], minus(times(dp[v], 2), 1));
        addto(dp[v], minus(times(dp[u], 2), 1));
        dfs2(v, u);
        minusto(dp[v], minus(times(dp[u], 2), 1));
        addto(dp[u], minus(times(dp[v], 2), 1));
    }
}
void solve() {
    read(n);
    if(n == 1) {
        puts("0");
        return ;
    }
    for(int i = 1 ; i < n ; i++) {
        int u, v;
        read(u, v);
        a[u].pb(v);
        a[v].pb(u);
    }
    dfs1(1, 0);
    dfs2(1, 0);
    print(sum, '\n');
}


```
