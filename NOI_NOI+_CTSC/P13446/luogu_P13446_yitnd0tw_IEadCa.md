# LG P13446 [GCJ 2009 #3] Football Team 题解

[题目传送门](https://www.luogu.com.cn/problem/P13446)

好冷的一道题，竟然没有一篇题解，我来写一篇。

感谢 @[_zsr311_](https://www.luogu.com.cn/user/952524) 提供思路

## 重述题意

不能同色是一个很强的约定，而对于这样的题目，我们的思路显然是建图去分析约束。

所以我们将题意重构为下：在一个二维平面上有若干 $x$ 互不相等的点，按照题意每个点向右、右上、右下各连出至多一条无向边（但可能有多个左侧的点连到它），相邻的点不能有相同的颜色，问此图的最少不同颜色数。

## 思路

每条边都只连接相邻三行中的最近右侧点，所以不存在两条边相交或某个点位于另一条边内部，所以根据此题颜色约束构造出来的图一定是一个平面图。

因为是一个平面图，由[四色定理](https://baike.baidu.com/item/%E5%9B%9B%E8%89%B2%E5%AE%9A%E7%90%86/805159)可知，此题答案最多为 $4$。

所以，对于四种颜色，我们分类讨论三种颜色。

约定：以下，我们将“最少可以用 $n$ 中方式染色”称为“可以 $n$ 染色”。

###  1. 答案为 $1$

可以 $1$ 染色当且仅当图的边数为 $0$。

### 2. 答案为 $2$

判断 $2$ 染色非常容易。可以对每个连通块做一遍 BFS 或 DFS。

### 3. 答案为 $3$

 接下来的问题就是如何判断是否可以 $3$ 染色。

每个连通块之间互不干涉，所以我们只考虑单个连通块。

首先可以观察到一个性质：本题构图的所有有界面（内部面）都是三角形 ：

- 由于本题的连线方式，考虑一个环的最左侧的点 $A$。  
- $y$ 高度的点只能向右连接到高度 $y-1, y, y+1$，且同一高度最多一条。因为在环上所以至少两条。  
- 若环上两条中包含 $y$ 高度，则可以画出三角形。
- 若不包含 $y$ 高度，考虑在右边回到 $y$ 高度的地方，则会有一条水平线连接到该点。

考虑三角形的三个顶点，显然颜色都需要不同，三种颜色要么顺时针要么逆时针。所以，对于相邻的两个内部面，它们的方向必须相反。

考虑将所有内部面颜色，按照前面的分析，所有的内部面必须异色。我们将点顺时针染色的三角形记为黑色，逆时针记为白色。

**拥有合法点染色**和**拥有合法面染色**，它们两个互为充要条件这个是显然的。

所以，我们只需要建出这个平面图的对偶图，判断它能否 $2$ 染色即可。

~~这是笔者在写题解的时候发现的，但是笔者在做这题的时候并没有发现这个性质，所以笔者并没有写这份代码。~~

那有没有其他方法呢。

显然，如果一个平面图是五边形，中间有一个点，那个点向五边形的各个顶点连边，这个图的面是不可染色的。

因为这个点的度数是 $5$，它将这个五边形分割成了五个三角形。

所以，面可以 $2$ 染色当且仅当平面图的内部点的度数全部为偶数。

那我们怎么求所有内部点呢，只需要对该连通块求一遍凸包即可。

## ac code

```cpp
#include<bits/stdc++.h>
#define endl '\n'
#define debug "-------------------\n"
#define rep(I, A, B) for (int I = (A); I <= (B); I++)
#define dwn(I, A, B) for (int I = (A); I >= (B); I--)
#define ls tr[p].l
#define rs tr[p].r
#define int long long
using namespace std;
const int INF = 0x3f3f3f3f3f3f3f3f, mod = 1e9 + 7;
int sub(int a, int b){ a-= b; if(a < 0) a += mod; return a;}
int mul(int a, int b){ if(b >= mod) b %= mod; if(a >= mod) a %= mod; a *= b; if(a >= mod) a %= mod; return a;}
template <typename T>
inline void read(T &x) {
    x = 0; char c = getchar();
    int f = 0;
    for (; !isdigit(c); c = getchar()) f |= c == '-';
    for (; isdigit(c); c = getchar()) x = x * 10 + (c ^ 48);
    if (f) x = -x;
}
template <typename T, typename ...Args>
inline void read(T &x, Args &...args) {
    read(x), read(args...);
}
template <typename T>
inline void write(T x, char ch) {
    if (x < 0) x = -x, putchar('-');
    static short st[70], tp;
    do st[++tp] = x % 10, x /= 10; while (x);
    while (tp) putchar(st[tp--] | 48);
    putchar(ch);
}
template <typename T, typename ...Args>
inline void write(T x, char ch, Args ...args) {
    write(x, ch), write(args...);
}
const int N = 1005;
struct Point{
    int x, y;
}p[N];
int n, id;
int deg[N], col[N], hull[N];
int bel[N], bad[N];
bool vis[N][N], out[N];
vector<int> g[N], face[N];
int fa[N];
int cross(Point a, Point b, Point c){
    return (b.x - a.x) * (c.y - a.y) - (b.y - a.y) * (c.x - a.x);
}
int cross2(Point a, Point b){
    return a.x * b.y - a.y * b.x;
}
int half(Point a){
    return a.y > 0 || (a.y == 0 && a.x >= 0) ? 0 : 1;
}
bool cmp(int u, int v, int w){
    Point a = {p[u].x - p[w].x, p[u].y - p[w].y};
    Point b = {p[v].x - p[w].x, p[v].y - p[w].y};
    if(half(a) != half(b)) return half(a) < half(b);
    return cross2(a, b) > 0;
}
void add(int u, int v){
    g[u].push_back(v);
    g[v].push_back(u);
    deg[u]++;
    deg[v]++;
}
bool check2(){
    memset(col, -1, sizeof(col));
    memset(bel, 0, sizeof(bel));
    memset(bad, 0, sizeof(bad));
    int cnt = 0;
    bool res = 1;
    rep(s, 1, n){
        if(col[s] != -1) continue;
        cnt++;
        queue<int> q;
        q.push(s);
        col[s] = 0;
        bel[s] = cnt;
        while(!q.empty()){
            int u = q.front();
            q.pop();
            for(int v : g[u]){
                if(col[v] == -1){
                    col[v] = col[u] ^ 1;
                    bel[v] = cnt;
                    q.push(v);
                }
                else if(col[v] == col[u]){
                    bad[cnt] = 1;
                    res = 0;
                }
            }
        }
    }
    return res;
}
void find_face(){
    memset(vis, 0, sizeof(vis));
    memset(out, 0, sizeof(out));
    rep(i, 1, n){
        sort(g[i].begin(), g[i].end(), [&](int u, int v){
            return cmp(u, v, i);
        });
    }
    rep(i, 1, n){
        face[i].clear();
        fa[i] = INF;
    }
    rep(i, 1, n){
        rep(j, 0, (int)g[i].size() - 1){
            if(vis[i][j]) continue;
            int u = i, pos = j, area = 0;
            vector<int> now;
            while(!vis[u][pos]){
                vis[u][pos] = 1;
                int v = g[u][pos];
                area += p[u].x * p[v].y - p[u].y * p[v].x;
                now.push_back(u);
                int rev = 0;
                while(g[v][rev] != u) rev++;
                u = v;
                pos = (rev - 1 + g[v].size()) % g[v].size();
            }
            int c = bel[i];
            if(face[c].empty() || area < fa[c]){
                face[c] = now;
                fa[c] = area;
            }
        }
    }
    rep(i, 1, n){
        if(!bad[bel[i]]) continue;
        for(int v : face[bel[i]]) out[v] = 1;
    }
}
bool check4(){
    find_face();
    rep(i, 1, n){
        if(bad[bel[i]] && !out[i] && (deg[i] & 1)) return 1;
    }
    return 0;
}
void solve(){
    read(n);
    rep(i, 1, n) read(p[i].x, p[i].y);
    sort(p + 1, p + n + 1, [](Point a, Point b){
        return a.x < b.x;
    });
    rep(i, 1, n){
        g[i].clear();
        deg[i] = 0;
    }
    vector<int> last(35, -1);
    dwn(i, n, 1){
        rep(d, -1, 1){
            int y = p[i].y + d;
            if(y < 1 || y > 30 || last[y] == -1) continue;
            add(i, last[y]);
        }
        last[p[i].y] = i;
    }
    bool ok = 0;
    rep(i, 1, n){
        if(!g[i].empty()){
            ok = 1;
            break;
        }
    }
    int ans;
    if(!ok) ans = 1;
    else if(check2()) ans = 2;
    else if(check4()) ans = 4;
    else ans = 3;
    printf("Case #%lld: %lld\n", id, ans);
}
signed main(){
//  freopen(".in","r",stdin);
//  freopen(".out","w",stdout);
    int t_ = 1;
    read(t_);
    rep(i, 1, t_){
        id = i;
        solve();
    }
    return 0;
}
/*
g++ "-Wl,--stack,536870912" -O2 -std=c++14 -static -Wall "xxx.cpp" -o "xxx.exe"
*/
```

 ::anti-ai[本文作者是zhouth，原文：{https://www.luogu.com.cn/article/yitnd0tw}如果您能直接看到这段文字而在本页没有转载提示，或以“原创”名义发出，说明您访问的是侵权内容，请联系管理员删除文章并处罚侵权人，十分感谢您的见义勇为之举。]
