**本篇文章借助 Deepseek 完成代码注释部分和答案为四倍的证明部分**

今天外培老师讲了这道题，我严肃开启题解，发现竟然没有 LCT 做法！于是我严肃决定写一篇 LCT 题解。

我们先考虑线段树做法该怎么做，我们参考 ComeIntoPower 大佬的代码，考虑定义 $pre_{j,k}$ 和 $suf_{j,k}$ 表示对于这条链，前缀/后缀的异或在二进制下 $j$ 位有几个 $k\in\{0,1\}$，$v$ 表示这条链的答案，$xs$ 代表这条链的异或和。则如果合并两条相接链 $a$ 和 $b$，并且 $a$ 在左边，合并结果为 $c$，其合并代码应该为

```cpp
node c;
c.v = a.v + b.v;                     // 纯左/右子段贡献
// 跨越左右区间的子段贡献，按位计算
for (int i = 0; i < 10; ++i){
    int zp = (a.xs >> i) & 1;        // 左区间整体异或的第 i 位
    int zs = (b.xs >> i) & 1;        // 右区间整体异或的第 i 位
    // 跨越子段第 i 位异或为 1 → 左右缀该位不同
    c.v += (a.suf[i][0] * b.pre[i][1] + a.suf[i][1] * b.pre[i][0]) << i;

    // 新前缀 = 左前缀 ∪ (左整体异或 xor 右前缀)
    c.pre[i][0] = a.pre[i][0] + b.pre[i][zp];
    c.pre[i][1] = a.pre[i][1] + b.pre[i][!zp];

    // 新后缀 = 右后缀 ∪ (左后缀 xor 右整体异或)
    c.suf[i][0] = b.suf[i][0] + a.suf[i][zs];
    c.suf[i][1] = b.suf[i][1] + a.suf[i][!zs];
}
c.xs = a.xs ^ b.xs;                  // 整体异或
return c;
```

然后上传操作我们就可以看成两次合并，记得一定不能错了合并两个参数的左右位置，不然信息会有误。然后剩下的信息直接维护即可。

如果你直接那么写，那就会发现样例都过不了，但是你可能会惊奇的发现，你的输出正好是答案的四倍，这里给出证明

:::info[证明]
设原 $u$ 到 $v$ 路径上有 $k$ 条边，第 $i$ 条边为 $e_i$，则在 LCT 维护的序列中，这条路径表现为长度 $2k+1$ 的序列 $X$，其中奇数位置为边对应的点，偶数位置为点对应的点。

则原问题的“子路径”等价于选取一段连续的边区间 $[i,j](1 \le i \le j \le k)$ ，其异或和为 $E(i,j) = w_i \operatorname{xor} \dots \operatorname{xor} w_j$，子路径也可以无边（单点），异或和为 $0$。

考虑在序列中，有多少个连续子段对应同一个边区间 $[i,j]$ ？边 $e_i$ 在序列中位于点 $X_{2i-2}$ 与 $X_{2i-1}$ 之间（$X_{2i-1}$ 是 $e_i$ 对应的点），如果想要囊括完整的 $e_i$ 至 $e_j$，子段起点可以是 $X_{2i-2}$（左边点）或 $X_{2i-1}$（$e_i$），
终点可以是 $X_{2j}$（$e_j$ 右边点）或 $X_{2j-1}$（$e_j$），共 $2 \times 2 = 4$ 种子段。这 $4$ 种子段异或和均为 $E(i,j)$（因为中间的点异或 $0$ 无影响）。而单点子路径对应序列中孤立点节点，异或和为 $0$，对和没有贡献（无论乘以多少倍）。

因此，序列所有子段异或和之和就是 $\Sigma 4 \times \text{边区间的异或和} = 4 × \text{原答案}$。
:::

剩下的都是 LCT 的经典 trick，具体见注释

```cpp
/**
 * 洛谷 P3401 洛谷树 题解 （LCT 维护子路径异或和）
 * 
 * 思路概要：
 * 1. 将每条边拆成一个独立的 LCT 节点，原树的点也保留为 LCT 节点。
 *    则一条 u 到 v 的路径在 LCT 中表现为：
 *       点(u) -- 边1 -- 点 -- 边2 -- ... -- 点(v)
 *    即点与边交替出现的序列。
 * 2. 对于原问题，我们要求路径上所有“子路径”的边权异或和之和。
 *    子路径可以由起点点 i 和终点 j（i ≤ j）确定，其边异或和对应一段连续边区间的异或和。
 * 3. 在 LCT 维护的序列中，每个边区间会被“点-边-点”的结构产生 4 个不同序列子段
 *    （起点可以是左边点或边，终点可以是右边点或边），这四个子段异或和完全相同。
 *    而单点（无边）的子路径异或和为 0，不影响和。
 *    因此，整条 LCT 序列上“所有连续子段的异或和之和”恰好是原问题答案的 4 倍。
 *    最终输出时需要将维护的答案除以 4。
 * 4. 对每个二进制位，维护：
 *      - v   : 该区间所有子段的异或和之和（已考虑所有位）。
 *      - xs  : 区间整体异或和。
 *      - pre[i][0/1] : 区间内“前缀异或和”在第 i 位上为 0/1 的个数（前缀指从区间左端开始）。
 *      - suf[i][0/1] : 区间内“后缀异或和”在第 i 位上为 0/1 的个数（后缀指截止到区间右端）。
 *    通过以上信息可以在 pushup 时 O(位数) 合并两个区间，并计算出跨越区间的子段贡献。
 * 5. 使用 LCT 处理路径查询和单点修改（边权修改），复杂度 O((n+q) log n * 10)。
 */

#include<bits/stdc++.h>
using namespace std;
namespace MySpace{
    inline void read() {}
    template <typename T, typename... R>
    inline void read(T &x, R &... oth){
        x = 0; T f = 1;
        char c = getchar();
        while (c < '0' || c > '9') {
            if (c == '-') f = -1;
            c = getchar();
        }
        while (c >= '0' && c <= '9') x = (x << 1) + (x << 3) + (c & 15), c = getchar();
        x *= f;
        read(oth...);
        return;
    }
}
using namespace MySpace;

#define int long long
const int maxn = 1e5 + 5;
int a[maxn];                   // 每个 LCT 节点的权值（点=0，边=边权）

// ===================== LCT 结构体 =====================
struct LCT{
    // ls(x) 左儿子，rs(x) 右儿子
    #define ls(x) c[x][0]
    #define rs(x) c[x][1]
    int f[maxn], c[maxn][3];    // 父亲指针、左右儿子
    stack<int> sta;             // pushdown 用栈
    bool r[maxn];               // 翻转懒标记

    // 判断 x 是否不是所在 Splay 的根（即是否还有父边指向它）
    bool nroot(int x){
        return !(ls(f[x]) != x && rs(f[x]) != x);
    }

    // ---------------- 维护信息的结构体 node ----------------
    struct node{
        // suf[i][0/1] : 后缀异或和在第 i 位为 0/1 的个数
        // pre[i][0/1] : 前缀异或和在第 i 位为 0/1 的个数
        // 虽然边权 ≤ 1023（10 位），这里开到 20 无妨
        int suf[20][3], pre[20][3];
        int v = 0;    // 该区间所有子段异或和之和
        int xs = 0;   // 区间整体异或和

        // 构造函数清零
        node(){
            memset(suf, 0, sizeof suf);
            memset(pre, 0, sizeof pre);
        }

        // 合并两个区间 a (左) + b (右) 得到新区间 c
        friend node operator+(node a, node b){
            node c;
            c.v = a.v + b.v;                     // 纯左/右子段贡献
            // 跨越左右区间的子段贡献，按位计算
            for (int i = 0; i < 10; ++i){
                int zp = (a.xs >> i) & 1;        // 左区间整体异或的第 i 位
                int zs = (b.xs >> i) & 1;        // 右区间整体异或的第 i 位

                // 跨越子段第 i 位异或为 1 → 左右缀该位不同
                c.v += (a.suf[i][0] * b.pre[i][1] + a.suf[i][1] * b.pre[i][0]) << i;

                // 新前缀 = 左前缀 ∪ (左整体异或 xor 右前缀)
                c.pre[i][0] = a.pre[i][0] + b.pre[i][zp];
                c.pre[i][1] = a.pre[i][1] + b.pre[i][!zp];

                // 新后缀 = 右后缀 ∪ (左后缀 xor 右整体异或)
                c.suf[i][0] = b.suf[i][0] + a.suf[i][zs];
                c.suf[i][1] = b.suf[i][1] + a.suf[i][!zs];
            }
            c.xs = a.xs ^ b.xs;                  // 整体异或
            return c;
        }
    } v[maxn];   // 每个 LCT 节点存储的信息

    // 将节点 x 设为权值 c（对点 c=0；对边 c=边权）
    void pusha(int x, int c){
        a[x] = v[x].xs = v[x].v = c;            // 单点区间，v = c，整体异或 = c
        memset(v[x].pre, 0, sizeof v[x].pre);
        memset(v[x].suf, 0, sizeof v[x].suf);
        // 单点区间只有自身一个子段，前后缀异或和集合都只有它自己
        for (int i = 0; i < 10; ++i)
            v[x].pre[i][(c >> i) & 1]++,
            v[x].suf[i][(c >> i) & 1]++;
        return;
    }

    // 根据儿子信息更新节点 x
    void pushup(int x){
        // 先用自己的权值初始化
        pusha(x, a[x]);
        // 依次合并左儿子、自己、右儿子
        v[x] = (v[ls(x)] + v[x]) + v[rs(x)];
        return;
    }

    // 下传翻转标记
    void pushr(int x){
        swap(ls(x), rs(x));
        swap(v[x].pre, v[x].suf);    // 翻转后前后缀交换
        r[x] ^= 1;
        return;
    }

    // 下传所有标记
    void pushdown(int x){
        if (r[x]){
            if (ls(x)) pushr(ls(x));
            if (rs(x)) pushr(rs(x));
            r[x] = 0;
        }
        return;
    }

    // ---------------- LCT 基本操作 ---------------- 
    // 旋转 x 到其父节点位置
    void rot(int x){
        int y = f[x], z = f[y], k = rs(y) == x, w = c[x][!k];
        if (nroot(y)) c[z][rs(z) == y] = x;
        c[x][!k] = y;
        c[y][k] = w;
        if (w) f[w] = y;
        f[y] = x; f[x] = z;
        pushup(y); pushup(x);
        return;
    }

    // 将 x 伸展到所在 Splay 的根
    void splay(int x){
        int y = x;
        for (; !sta.empty(); sta.pop());
        sta.push(x);
        for (; nroot(y); sta.push(y = f[y]));       // 收集到根的路径
        for (; !sta.empty(); pushdown(sta.top()), sta.pop()); // 从上往下 pushdown
        while (nroot(x)){
            int y = f[x], z = f[y];
            if (nroot(y)) rot(((x == rs(y)) ^ (y == rs(z))) ? x : y); // 双旋
            rot(x);
        }
        pushup(x);
        return;
    }

    // 建立 x 到原树根的路径
    void access(int x){
        for (int y = 0; x; x = f[y = x]){
            splay(x);
            rs(x) = y;
            pushup(x);
        }
        return;
    }

    // 将 x 变为原树根
    void makeroot(int x){
        access(x); splay(x);
        pushr(x);             // 翻转整条路径
        return;
    }

    // 找到 x 在原树中的根
    int findroot(int x){
        access(x); splay(x);
        for (; ls(x); pushdown(x), x = ls(x));  // 一直向左走
        splay(x);
        return x;
    }

    // 提取 x 到 y 的路径，操作后 y 为所在 Splay 的根
    void split(int x, int y){
        makeroot(x); access(y);
        splay(y);
        return;
    }

    // 加边 (x, y)
    void link(int x, int y){
        makeroot(x);
        if (findroot(y) != x) f[x] = y;
        return;
    }

    // 删边 (x, y)
    void cut(int x, int y){
        makeroot(x);
        if (findroot(y) == x && f[y] == x && !ls(y)){
            f[y] = rs(x) = 0;
            pushup(x);
        }
        return;
    }
    #undef ls
    #undef rs
} tr;

int n, q;
struct edge { int v, w; };
vector<edge> e[maxn];                        // 未使用，仅作参考
map<pair<int, int>, int> mp;                 // (u, v) → 对应边节点的编号

signed main(){
    read(n, q);
    // 建原树，为每条边分配一个 LCT 节点（编号 n+1 到 2n-1）
    for (int i = 1; i < n; i++){
        int u, v, w; read(u, v, w);
        if (u > v) swap(u, v);
        a[i + n] = w;                        // 边节点的权值
        tr.link(u, i + n);                   // 原树中的点与边节点连接
        tr.link(v, i + n);
        mp[{u, v}] = i + n;                  // 记录边对应的 LCT 节点
    }

    while (q--){
        int opt; read(opt);
        if (opt == 1){
            int u, v; read(u, v);
            tr.split(u, v);                  // 提取路径到 v 节点
            // v 中存的是整条路径“所有序列子段异或和之和”，
            // 恰为原问题答案的 4 倍，故需除以 4。
            printf("%lld\n", tr.v[v].v / 4);
        }else{                               // opt == 2 : 修改边权
            int u, v, w; read(u, v, w);
            if (u > v) swap(u, v);
            int p = mp[{u, v}];              // 找到对应边节点
            tr.splay(p);                     // 先旋到根以便修改
            tr.pusha(p, w);                  // 更新边权
            tr.pushup(p);                    // 重新计算节点信息
        }
    }
    return 0;
}
```
