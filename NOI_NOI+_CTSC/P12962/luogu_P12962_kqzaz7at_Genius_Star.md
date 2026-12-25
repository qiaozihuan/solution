简单题。

### 思路：

没看懂啊，先 $A|B$ 建一个 SAM。

然后对于询问 $p, s$，你直接二分一下匹配长度，就变为查询 $B[s:mid]$ 是否在 $A[1:p]$ 中出现过了，找到 $B[s:mid]$ 在 SAM 上对应的点（这个从 $B_{mid}$ 对应的前缀 SAM 结点 parents 树上倍增跳即可），于是变为查询这个结点的 $\operatorname{endpos}$ 集合中是否存在 $\le p$ 的点，也即看一下最小值是否 $\le p$。直接 SAM 上预处理 $mn_u$ 表示 $u$ 子树 $\operatorname{endpos}$ 集合最小值，转移是容易的。

时间复杂度为 $O(n \log^2 n)$，具体是二分一个 $O(\log n)$ 和找 $B[s : mid]$ 的倍增一个 $O(\log n)$。

精细实现的话可以翻转一下字符串，然后此时就可以从 $B_s$ 开始跳 parents 树，倍增二分写法就可以做到 $O(\log n)$；但是没必要，懒了。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define lowbit(x) ((x) & (-(x)))
using namespace std;
typedef long long ll;
const int N = 4e5 + 10, LN = 18, M = 27;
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
namespace SAM{
    struct State{
        int link;
        int maxlen;
        int nxt[M];
    }T[N];
    int Mn[N];
    int cnt, now, lst;
    vector<int> E[N];
    inline void init(){
        for(int i = 1; i <= cnt; ++i){
            Mn[i] = 0;
            E[i].clear();
            T[i].link = T[i].maxlen = 0;
            for(int j = 0; j < M; ++j)
              T[i].nxt[j] = 0;
        }
        now = 0;
        cnt = lst = 1;
    }
    inline int insert(int c, int id){
        now = ++cnt;
        Mn[now] = id;
        T[now].maxlen = T[lst].maxlen + 1;
        int u = lst;
        while(u && !T[u].nxt[c]){
            T[u].nxt[c] = now;
            u = T[u].link;
        }
        if(!u){
            T[now].link = 1;
            lst = now;
            return now;
        }
        int v = T[u].nxt[c];
        if(T[v].maxlen == T[u].maxlen + 1){
            T[now].link = v;
            lst = now;
            return now;
        }
        int _new = ++cnt;
        T[_new] = T[v];
        T[_new].maxlen = T[u].maxlen + 1;
        while(u && T[u].nxt[c] == v){
            T[u].nxt[c] = _new;
            u = T[u].link;
        }
        T[now].link = T[v].link = _new;
        lst = now;
        return now;
    }
    int fa[N][LN];
    inline void dfs(int u){
        for(int i = 1; i < LN; ++i)
          fa[u][i] = fa[fa[u][i - 1]][i - 1];
        for(auto v : E[u]){
            fa[v][0] = u;
            dfs(v);
            Mn[u] = (Mn[u] ? min(Mn[u], Mn[v]) : Mn[v]);
        }
    }
    inline void build(){
        for(int i = 2; i <= cnt; ++i)
          E[T[i].link].push_back(i);
        dfs(1);
    }
};
int T, n, m, q, x, y;
int posa[N], posb[N];
char a[N], b[N];
inline int getnode(int l, int r){
    int u = posb[r];
    for(int i = LN - 1; i >= 0; --i)
      if(SAM::fa[u][i] && SAM::T[SAM::fa[u][i]].maxlen >= r - l + 1)
        u = SAM::fa[u][i];
    return u;
}
inline void solve(){
    scanf("%s%s", a + 1, b + 1);
    q = read();
    SAM::init();
    n = strlen(a + 1), m = strlen(b + 1);
    for(int i = 1; i <= n; ++i)
      posa[i] = SAM::insert(a[i] - 'A', i);
    SAM::insert(26, 1e9);
    for(int i = 1; i <= m; ++i)
      posb[i] = SAM::insert(b[i] - 'A', n + i);
    SAM::build();
    while(q--){
        int x = read(), y = read();
        y = m - y + 1;
        int l = 1, r = m - y + 1, ans = 0;
        while(l <= r){
            int mid = (l + r) >> 1;
            int u = getnode(y, y + mid - 1);
            if(SAM::Mn[u] <= x){
                ans = mid;
                l = mid + 1;
            }
            else
              r = mid - 1;
        }
        write(ans);
        putchar(' ');
    }
    putchar('\n');
}
int main(){
    int cas = 0;
    T = read();
    while(T--){
        printf("Case #%d: ", ++cas);
        solve();
    }
    return 0;
}
``
