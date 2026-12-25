奶龙的题，场切了。

### 思路：

特殊性质给的很好啊，先考虑 $a_i \le b_i$ 的情况，显然选的两个 $i, j$，如果它们不会攻击，那么 $[a_i, b_i]$ 与 $[a_j, b_j]$ 一定有交，手摸一下这是显然的；于是只需要选最多的区间使得两两有交即可，可以转化为选点（钦定交为这个点），于是只需要支持区间加，查询全局最大值了。

然后再考虑全部 $b_i \le a_i$ 的情况，手摸一下，你发现此时你选了任意两个 $i, j$，它们一定会攻击，所以最多选一个 $b_i \le a_i$ 的 $i$，答案是 $1$。

回到原问题，我们最多选 $1$ 个 $b_i \le a_i$ 的，还有选若干个两两有交的 $a_i \le b_i$，同时再手摸一下，显然 $[b_i, a_i]$ 必须在它们的交中。

于是算贡献的时候我们直接枚举所有 $b_i \le a_i$ 的钦定选它去算贡献，那么能选的 $a_j \le b_j$ 一定包含 $[b_i, a_i]$，这是一个动态二维数点的形式，可以树套树做，但是实际上没有必要。

注意到，选一个 $b_i \le a_i$ 造成的贡献只有 $1$，所以这说明如果有 $a_j \le b_j$ 且和 $[b_i, a_i]$ 有交且不包含 $[b_i, a_i]$，那么选了 $[b_i, a_i]$ 后就不能选 $j$ 了，但是显然我可以选 $j$ 和选了 $i$ 后包含 $[b_i, a_i]$ 的那些区间，于是此时选 $b_i \le a_i$ 一定不优。

所以我们只需要对那些 $[b_i, a_i]$ 中没有其它 $a_j \le b_j$ 的端点的 $i$ 算它们的贡献，此时包含 $[b_i, a_i]$ 可以等效于包含 $[b_i, a_i]$ 中任意一个点，可以钦定在 $b_i$ 上。

于是，我们只要算出每个 $[b_i, a_i]$ 在什么时刻中间出现了其它线段的端点，那么把它的贡献去掉，这是可以直接 ST 表维护的，即区间最小的被赋值的时间。

那么现在，我们需要支持，区间加，全局最大值，全局激活位置最大值，激活或者删除一个位置，这是线段树轻松可以维护的，时间复杂度为 $O(n \log n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first

#define se second

#define lowbit(x) (x) & (-(x))

using namespace std;
typedef long long ll;
const int N = 2e6 + 10, LN = 21, inf = 2e9; 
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
struct Node{
    int l, r;
    int mx, tag;
    int cnt, rmx;
}X[N << 2];
inline void pushup(int k){
    X[k].mx = max(X[k << 1].mx, X[k << 1 | 1].mx);
    X[k].rmx = max(X[k << 1].rmx, X[k << 1 | 1].rmx); 
}
inline void add(int k, int v){
    X[k].mx += v;
    X[k].rmx += v;
    X[k].tag += v;
}
inline void push_down(int k){
    if(X[k].tag){
        add(k << 1, X[k].tag);
        add(k << 1 | 1, X[k].tag);
        X[k].tag = 0;
    }
}
inline void build(int k, int l, int r){
    X[k].l = l, X[k].r = r;
    if(l == r){
        X[k].rmx = -inf;
        X[k].cnt = 0;
        return ;
    }
    int mid = (l + r) >> 1;
    build(k << 1, l, mid);
    build(k << 1 | 1, mid + 1, r);
    pushup(k);
}
inline void update(int k, int l, int r, int v){
    if(X[k].l == l && r == X[k].r){
        add(k, v);
        return ;
    }
    push_down(k);
    int mid = (X[k].l + X[k].r) >> 1;
    if(r <= mid)
      update(k << 1, l, r, v);
    else if(l > mid)
      update(k << 1 | 1, l, r, v);
    else{
        update(k << 1, l, mid, v);
        update(k << 1 | 1, mid + 1, r, v);
    }
    pushup(k);
}
inline void open(int k, int i, int v){
    if(X[k].l == i && i == X[k].r){
        X[k].cnt += v;
        if(!X[k].cnt)
          X[k].rmx = -inf;
        else
          X[k].rmx = X[k].mx;
        // cerr << i << ' ' << X[k].rmx << '\n';
        return ;
    }
    push_down(k);
    int mid = (X[k].l + X[k].r) >> 1;
    if(i <= mid)
      open(k << 1, i, v);
    else
      open(k << 1 | 1, i, v);
    pushup(k);
}
int n, m, cnt;
int a[N], b[N], tim[N], lg[N], F[LN][N];
bool vis[N];
vector<int> V[N];
inline int askmn(int l, int r){
    int k = lg[r - l + 1];
    return min(F[k][l], F[k][r - (1 << k) + 1]);
}
int main(){
    // freopen("nailong.in", "r", stdin);
    // freopen("nailong.out", "w", stdout);
    read();
    n = read();
    m = (n << 1);
    // m = 2e6;
    build(1, 1, m);
    lg[0] = -1;
    for(int i = 1; i <= m; ++i){
        tim[i] = n + 1;
        lg[i] = lg[i >> 1] + 1;
    }
    for(int i = 1; i <= n; ++i){
        a[i] = read(), b[i] = read();
        // h[++cnt] = a[i], h[++cnt] = b[i];
        if(a[i] <= b[i]){
            tim[a[i]] = min(tim[a[i]], i);
            tim[b[i]] = min(tim[b[i]], i);            
        }
    }
    // sort(h + 1, h + cnt + 1);
    // cnt = unique(h + 1, h + cnt + 1) - (h + 1);
    // for(int i = 1; i <= n; ++i){
    //     a[i] = lower_bound(h + 1, h + cnt + 1, a[i]) - h;
    //     b[i] = lower_bound(h + 1, h + cnt + 1, b[i]) - h;
    //     cerr << a[i] << ' ' << b[i] << '\n';
    // }
    // exit(0);
    for(int i = 1; i <= m; ++i)
      F[0][i] = tim[i];
    for(int j = 1; (1 << j) <= m; ++j)
      for(int i = 1; i + (1 << j) - 1 <= m; ++i)
        F[j][i] = min(F[j - 1][i], F[j - 1][i + (1 << (j - 1))]);
    for(int i = 1; i <= n; ++i){
        if(a[i] <= b[i])
          continue;
        int x = askmn(b[i], a[i]);
        if(x > i){
            V[x].push_back(i);
            vis[i] = 1;
        }
        // cerr << i << ' ' << b[i] << ' ' << a[i] << ' ' << x << ' ' << vis[i] << '\n';
    }
    for(int i = 1; i <= n; ++i){
        // cerr << "now: " << i << '\n';
        if(a[i] <= b[i])
          update(1, a[i], b[i], 1);
        else{
            if(vis[i]){
                // cerr << "ins: " << b[i] << ' ' << a[i] << '\n';
                open(1, b[i], 1);
            }
        }
        for(auto v : V[i])
          /*cerr << "del: " << b[v] << ' ' << a[v] << '\n',*/ open(1, b[v], -1);
        // cerr << X[1].mx << ' ' << X[1].rmx << '\n';
        write(max(X[1].mx, X[1].rmx + 1));
        putchar('\n');
    }
    return 0;
}
```
