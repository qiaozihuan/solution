找性质题。

### 思路：

考虑找一些性质：

- 如果有 $4$，那么说明上下左右全都是 $4$，拓展开来，整个矩阵都是 $4$。

- 如果有 $3$，考虑对于一个连通块的相邻两列，如果它们上边界不同，那么较高那个 $3$ 周边最多只有两个 $3$，一定不满足要求，左右下边界同理，于是 $3$ 一列占据连续若干行。

- 而显然 $3$ 只能占两行，占三行的话中间 $3$ 四周有 $4$ 个了，不合法。

- 对于 $2$ 来说，看作建图，所有点度数都为 $2$，说明构成了一个环。

- 对于 $1$ 来说，它的连通块只有两个 $1$。

- 于是这就好手摸了（打表也可以），可以得到：

- Case 1（全 $2$，循环节为 $1$）：

```
222...
```

- Case 2（两行，循环节为 $6$）：

```
211222211222
222211222211
```

- Case 3（两行，循环节为 $3$）：

```
221221
221221
```

- Case 4（三行，循环节为 $4$）：

```
12221222 
12121212 
22122212 
```

于是本质上所有合法方案一定是两行 $3$ 和上面四种中的一种依次拼起来得到的，所以可以 $dp_i$ 表示前 $i$ 行以 $1, 2$ 的行结尾的方案数，最后答案是 $dp_n + dp_{n - 2}$。

看起来很对，但是注意到**个装饰无法通过绕圆柱轴旋转得到彼此，则认为它们是不同的**，这个相同是循环同构的！

所以上面的方法会算重，考虑 burside 引理去计算方案，有答案是：

$$ans = \frac{1}{m} \sum_{i = 1}^m \operatorname{Fix}(i)$$

其中 $\operatorname{Fix}(i)$ 表示经过转 $i$ 列的置换后还不变的方案数量，设总的循环节为 $p$，那么显然只有 $p \mid i$ 时才不变，而总的循环节是前面选的每种情况的循环节的最小公倍数。

于是上面 $dp$ 的过程中再记一下 $\operatorname{lcm}$ 即可，设 $f_{n, i}$ 表示最后循环节是 $i$ 的方案数。

则：

$$\begin{aligned} ans &= \frac{1}{m} \sum_{i = 1}^m \sum_{p \mid 12} [p \mid i] f_{n, p} \\ &= \frac{1}{m} \sum_{p \mid 12} f_{n, p} \sum_{i = 1}^m[p \mid i]  \\ &= \frac{1}{m} \sum_{p \mid 12} f_{n, p} \frac{m}{p} \\ &= \sum_{p \mid 12} [p \mid m] \frac{f_{n, p}}{p}\end{aligned}$$

算出 $dp_{n, p}$ 即可（因为 $f_{n, p} = dp_{n, p} + dp_{n - 2, p}$），具体的，$p$ 只能是 $1, 2, 3, 4, 6, 12$ 这 $6$ 项，我只要最多 $dp_{n - 5}$ 项，所以可以写成一个 $30 \times 30$ 的转移矩阵，令 $B = 30$，时间复杂度为 $O(T B^3 \log n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define pi pair<ll, ll>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 40, mod = 1e9 + 7;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
inline int qpow(int a, int b){
    int ans = 1;
    while(b){
        if(b & 1)
          ans = 1ll * ans * a % mod;
        a = 1ll * a * a % mod;
        b >>= 1;
    }
    return ans;
}
struct Mat{
    int a[N][N];
    Mat(){
        memset(a, 0, sizeof(a));
    }
    inline int* operator[](int i){
        return a[i];
    }
    inline Mat operator*(const Mat&rhs)const{
        Mat ans;
        for(int i = 0; i < 30; ++i)
          for(int j = 0; j < 30; ++j)
            for(int k = 0; k < 30; ++k)
              ans[i][j] = (ans[i][j] + 1ll * a[i][k] * rhs.a[k][j] % mod) % mod;
        return ans;
    }
}now, base;
int c, T, n, m;
int id[N][N];
pair<int, int> fid[N];
int d[] = {1, 2, 3, 4, 6, 12};
inline int lcm(int x, int y){
    x = d[x];
    int k = x / __gcd(x, y) * y;
    for(int i = 0; i < 6; ++i)
      if(d[i] == k)
        return i;
    return 1;
}
inline void build(){
    memset(base.a, 0, sizeof(base.a));
    memset(now.a, 0, sizeof(now.a));
    int num = 0;
    for(int i = 4; i >= 0; --i){
        for(int j = 0; j < 6; ++j){
            id[i][j] = num++;
            fid[num - 1] = make_pair(i, j);
        }
    }
    for(int i = 4; i >= 1; --i)
      for(int j = 0; j < 6; ++j)
        base[id[i - 1][j]][id[i][j]] += 1;
    int x = 5;
    for(int j = 0; j < 6; ++j)
      base[id[x - 1][j]][id[x - 3][j]] += 1;
    if(m % 3 == 0){
        for(int j = 0; j < 6; ++j)
          base[id[x - 1][lcm(j, 3)]][id[x - 4][j]] += 3;        
    }
    if(m % 6 == 0){
        for(int j = 0; j < 6; ++j)
          base[id[x - 1][lcm(j, 6)]][id[x - 4][j]] += 6;        
    }
    if(m % 4 == 0){
        for(int j = 0; j < 6; ++j)
          base[id[x - 1][lcm(j, 4)]][id[x - 5][j]] += 4;             
    }
    // for(int i = 5; i >= 1; --i){
    //     for(int j = 0; j < 6; ++j){
    //         int now = id[i - 1][j];
    //         if(i == 5)
    //           printf("dp[i + 1][%d] = ", d[j]);
    //         else if(i == 4)
    //           printf("dp[i][%d] = ", d[j]);
    //         else
    //           printf("dp[i - %d][%d] = ", 4 - i, d[j]);
    //         // cerr << "now: " << i << ' ' << j << '\n';
    //           for(int k = 0; k < 30; ++k){
    //             if(!base[now][k])
    //               continue;
    //             // cerr << k << ' ';
    //             int x = fid[k].fi, y = fid[k].se;
    //             // cerr << x << ' ' << y << '\n';
    //             if(x == 4)
    //               printf("%d*dp[i][%d] + ", base[now][k], d[y]);
    //             else
    //               printf("%d*dp[i - %d][%d] + ", base[now][k], 4 - x, d[y]);
    //         }
    //         // cerr << '\n';
    //         putchar('\n');
    //     }
    // }

    if(m % 3 == 0)
      now[id[4][2]][0] = 3;
    if(m % 6 == 0)
      now[id[4][4]][0] = 6;
    now[id[4][0]][0] = 1;

    if(m % 4 == 0)
      now[id[3][3]][0] = 4;
    now[id[3][0]][0] = 1;
    
    if(m % 3 == 0)
      now[id[2][2]][0] = 3;
    if(m % 6 == 0)
      now[id[2][4]][0] = 6;
    
    now[id[1][0]][0] = now[id[0][0]][0] = 1;
}
inline Mat qpow(Mat a, int b){
    Mat ans;
    for(int i = 0; i < 30; ++i)
      ans[i][i] = 1;
    while(b){
        if(b & 1)
          ans = ans * a;
        a = a * a;
        b >>= 1;
    }
    return ans;
}
int f[6];
inline void solve(){
    n = read(), m = read();
    build();
    if(n < 4){
        for(int i = 0; i < 6; ++i)
          f[i] = (now[id[n][i]][0] + (n >= 2 ? now[id[n - 2][i]][0] : 0)) % mod;
    }
    else{
        now = qpow(base, n - 4) * now;
        for(int i = 0; i < 6; ++i)
          f[i] = (now[id[4][i]][0] + now[id[2][i]][0]) % mod;
    }
    int ans = 0;
    for(int i = 0; i < 6; ++i){
        if(m % d[i] != 0)
          continue;
        ans = (ans + 1ll * f[i] * qpow(d[i], mod - 2) % mod) % mod;
    }
    write(ans);
    putchar('\n');
}
int main(){
    // freopen("drum.in", "r", stdin);
    // freopen("drum.out", "w", stdout);
    int cas = 0;
    T = read();
    while(T--){
        printf("Case #%d: ", ++cas);
        solve();
    }
	return 0;
}
```
