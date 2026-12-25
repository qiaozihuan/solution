模拟赛 T4，场上倒开秒了。

### 思路：

树上问题一眼点分治，设分治中心为 $rt$，考虑 $u \to rt$ 接上 $rt \to v$ 的贡献：

- 对于每个点 $u$ 看作一个二元组 $(x, y) = (\operatorname{dis}(u, rt), a_u)$ 。

- 然后对于 $u \to rt$，如果中间存在一个 $(x, y)$ 使得 $\operatorname{dis}(u, rt) - x \ge y$ 那么此时就已经合法了，外面接任何 $rt \to v$ 就可以。

- 于是只要找到路径上 $x + y$ 的最小值 $mnA$，如果 $\operatorname{dis}(u, rt) \ge mnA$，那么外面可以接任意 $v$。

- 此时 $v$ 的限制只有 $\operatorname{dis}(u, rt) + \operatorname{dis}(v, rt) \le m$。

- 否则在 $u \to rt$ 的路径上还没有成功，那么只能在 $v \to rt$ 看能否存在一个 $(x, y)$ 满足 $\operatorname{dis}(u, rt) + x \ge y$，于是找到 $rt \to v$ 路径上 $y - x$ 的最小值 $mnB$，当 $\operatorname{dis}(u, rt) \ge mnB$ 时有贡献。

所以只有两种情况的限制：

$$\begin{cases} \operatorname{dis}(v, rt) \le m - \operatorname{dis}(u, rt) & \operatorname{dis}(u, rt) \ge mnA_u \\ \begin{cases} \operatorname{dis}(v, rt) \le m - \operatorname{dis}(u, rt) \\ \operatorname{dis}(u, rt) \ge mnB_v\end{cases} & \operatorname{dis}(u, rt) < mnA_u \end{cases}$$

你发现这不二维数点吗？直接离线拉下来排序走指针 BIT 即可，然后注意减去同子树的贡献（这个在内部也排序走指针 BIT 算贡献）；里面 $mnA_u, mnB_v$ 等都是容易 dfs 的时候算出来的。

于是复杂度是 $O(n \log^2 n)$，可以轻松通过。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define lowbit(x) ((x) & (-(x)))
using namespace std;
typedef long long ll;
const int N = 4e5 + 10;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0'){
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
int n, m;
int a[N], ans[N];
vector<int> E[N];
inline void add(int u, int v){
    E[u].push_back(v);
    E[v].push_back(u);
}
int rt, all, mn;
int siz[N];
bool del[N];
inline void getroot(int u, int fa){
    int s = 0;
    siz[u] = 1;
    for(auto v : E[u]){
        if(v == fa || del[v])
          continue;
        getroot(v, u);
        siz[u] += siz[v];
        s = max(s, siz[v]);
    }
    s = max(s, all - siz[u]);
    if(s < mn){
        mn = s;
        rt = u;
    }
}
inline void Get(int u, int s){
    rt = u, all = mn = s;
    getroot(u, 0);
    getroot(rt, 0);
}
namespace BIT{
    int all = 0, node = 0;
    int a[N];
    inline void add(int x, int v){
        node += v;
        if(x <= 0){
            all += v;
            return ;
        }
        for(int i = x; i <= n; i += lowbit(i))
          a[i] += v;
    }
    inline int ask(int x){
        if(!x)
          return all;
        int sum = all;
        for(int i = x; i; i -= lowbit(i))
          sum += a[i];
        return sum;
    }
};
struct Node{
    int u, dep, mn_x_add_y, mn_y_dec_x, id;
    inline bool operator<(const Node&rhs)const{
        if(dep ^ rhs.dep)
          return dep < rhs.dep;
        return mn_y_dec_x < rhs.mn_y_dec_x;
    }
}h[N];
int cnt = 0;
inline void getdis(int u, int fa, int dep, int mn_x_add_y, int mn_y_dec_x, int from){
    if(dep > m)
      return ;
    mn_x_add_y = min(mn_x_add_y, dep + a[u]);
    mn_y_dec_x = min(mn_y_dec_x, a[u] - dep);
    h[++cnt] = {u, dep, mn_x_add_y, mn_y_dec_x, from};
    for(auto v : E[u]){
        if(v == fa || del[v])
          continue;
        getdis(v, u, dep + 1, mn_x_add_y, mn_y_dec_x, from);
    }
}
inline void calc(int u){
    cnt = 0;
    h[++cnt] = {u, 0, a[u], a[u], u};
    if(a[u] <= 0)
      --ans[u];
    for(auto v : E[u]){
        if(del[v])
          continue;
        int L = cnt + 1;
        getdis(v, u, 1, a[u], a[u], v);
        sort(h + L, h + cnt + 1);
        for(int i = L; i <= cnt; ++i)
          BIT::add(h[i].mn_y_dec_x, 1);
        int head = cnt;
        for(int i = L; i <= cnt; ++i){
            while(h[head].dep > m - h[i].dep && head >= L){
                BIT::add(h[head].mn_y_dec_x, -1);
                --head;
            }
            if(h[i].dep >= h[i].mn_x_add_y)
              ans[h[i].u] -= BIT::node;
            else
              ans[h[i].u] -= BIT::ask(h[i].dep);
        }
        while(head >= L)
          BIT::add(h[head--].mn_y_dec_x, -1);
    }
    sort(h + 1, h + cnt + 1);
    for(int i = 1; i <= cnt; ++i){
        BIT::add(h[i].mn_y_dec_x, 1);
        // cerr << "ins: " << h[i].u << ' ' << h[i].mn_y_dec_x << '\n';
    }
    int head = cnt;
    for(int i = 1; i <= cnt; ++i){
        while(h[head].dep > m - h[i].dep && head){
            BIT::add(h[head].mn_y_dec_x, -1);
            // cerr << "del: " << h[head].u << ' ' << h[head].mn_y_dec_x << '\n';
            --head;
        }
        // cerr << "ask: " << h[i].u << ' ' << h[i].dep << ' ';
        if(h[i].dep >= h[i].mn_x_add_y)
          ans[h[i].u] += BIT::node;
        else
          ans[h[i].u] += BIT::ask(h[i].dep);
        // cerr << ans[h[i].u] << '\n';
    }
    while(head)
      BIT::add(h[head--].mn_y_dec_x, -1);
}
inline void solve(int u){
    // cerr << "solve: " << u << '\n';
    calc(u);
    del[u] = 1;
    for(auto v : E[u]){
        if(del[v])
          continue;
        Get(v, siz[v]);
        solve(rt);
    }
}
int main(){
    //freopen("distort.in", "r", stdin);
    //freopen("distort.out", "w", stdout);
    n = read(), m = read();
    for(int i = 1; i <= n; ++i)
      a[i] = read();
    for(int u, v, i = 1; i < n; ++i){
        u = read(), v = read();
        add(u, v);
    }
    Get(1, n);
    solve(rt);
    for(int i = 1; i <= n; ++i){
        write(ans[i] + (a[i] <= 0));
        putchar('\n');
    }
    return 0;
}
```
