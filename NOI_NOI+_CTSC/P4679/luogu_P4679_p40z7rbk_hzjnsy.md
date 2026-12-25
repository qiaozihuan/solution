**[题目传送门](https://www.luogu.com.cn/problem/P4679)**

> - 给出一棵 $n$ 个点的树。每个点有 $\text{A,B}$ 两个区域，若不是障碍物，每次可以走到相邻点的相同区域，或当前点的另一个区域。
>
> - $m$ 次操作，有两种类型：
>
>    - $\texttt{Q }u\texttt{ }v$，查询从 $u$ 开始，向 $v$ 的方向走，最多能不重复地访问多少区域。
>
>    - $\texttt{C }u\texttt{ }s$，将 $u$ 的区域状态改成 $s$。
>
> - $n\le 5\times 10^4$，$m\le 10^5$。

下文用 $0$ 区域代表 $\text{A}$ 区域，用 $1$ 区域代表 $\text{B}$ 区域。

考虑重链剖分 + 线段树。

在线段树的一个节点内，维护：

- $f_{i,j}\,(i,j\in\{0,1\})$ 表示从左端点 $i$ 区域走到右端点 $j$ 区域可以踩的最多格子数。若不能走到，则状态为 $0$。

- $g_{i,j}\,(i,j\in\{0,1\})$ 表示从右端点 $i$ 区域走到左端点 $j$ 区域可以踩的最多格子数。若不能走到，则状态为 $0$。

- $a_i\,(i\in\{0,1\})$ 表示从左端点 $i$ 区域开始最多能走多远。

- $b_i\,(i\in\{0,1\})$ 表示从右端点 $i$ 区域开始最多能走多远。

- $l$ 表示左端点的地图形状。

- $r$ 表示右端点的地图形状。

信息可以这样合并，大概就是考虑是否走过区间中点，以及从哪个区域走过区间中点：

```cpp
#define str string
#define co const
#define mst memset
struct node { 
    int f[2][2], g[2][2], a[2], b[2]; str l, r; bool e; 
    node(str l_ = "", str r_ = "", bool e_ = 1) {
        l = l_; r = r_; e = e_; 
        mst(f, 0, sof f); mst(g, 0, sof g); mst(a, 0, sof a); mst(b, 0, sof b);
    }
    node operator+(co node o) const {
        if (e) return o; if (o.e) return *this; node ret(l, o.r, 0);
        for (int i = 0; i < 2; ++i) {
            ret.a[i] = a[i]; ret.b[i] = o.b[i];
            for (int j = 0; j < 2; ++j) {
                for (int k = 0; k < 2; ++k) {
                    bool op = (r[k] == '.' && o.l[k] == '.');
                    if (op && f[i][k] && o.f[k][j]) 
                        ret.f[i][j] = max(ret.f[i][j], f[i][k] + o.f[k][j]);
                    if (op && o.g[i][k] && g[k][j])
                        ret.g[i][j] = max(ret.g[i][j], o.g[i][k] + g[k][j]);
                }
                bool op = (r[j] == '.' && o.l[j] == '.');
                if (op && f[i][j]) ret.a[i] = max(ret.a[i], f[i][j] + o.a[j]);
                if (op && o.g[i][j]) ret.b[i] = max(ret.b[i], o.g[i][j] + b[j]);
            }   
        }
        return ret;
    }
};
```

对于单点，有初始化：

```cpp
void upd(node &o, co str s) { // 将叶子 o 的地图改成 s。
    o = node(s, s, 0);
    for (int i = 0; i < 2; ++i) 
        if (s[i] == '.') o.f[i][i] = o.g[i][i] = o.a[i] = o.b[i] = 1;
    if (s[0] =='.' && s[1] == '.') 
        o.f[0][1] = o.f[1][0] = o.g[0][1] = o.g[1][0] = 
        o.a[0] = o.a[1] = o.b[0] = o.b[1] = 2;
}
```

只需要支持跳链查询、单点修改即可。注意跳链查询要翻转一条链。

时间复杂度为 $\mathcal{O}(m\log ^2 n)$，空间复杂度为 $\mathcal{O}(n)$。

**[提交记录](https://www.luogu.com.cn/record/131467335) [代码](https://www.luogu.com.cn/paste/l8hxqcn4)**
