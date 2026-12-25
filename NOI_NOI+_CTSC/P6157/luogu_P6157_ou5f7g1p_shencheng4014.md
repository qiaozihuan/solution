# P6157 有趣的游戏

## 思路

### 省流：码风良好，注释明了，思路简单，操作暴力，放心食用。

这道题两个树上操作，一个单点修改，一个区间查询取模最值，其中后者显然需要优先思考和处理，因为前者过于简单，重点在于后者。

观察一下样例可以发现好像模数都是最大值，然后还能发现被取模的都是次大值，那么可以猜测这是结论。

然后就应该思考结论的正确性：设 $W_{max1}$，$W_{max2}$ 分别指 $W_i$ 的最大值和次大值，那么用 $W_{max2} \ \operatorname{mod}\  W_{max1}$ 最后的结果一定是 $W_{max2}$。若用其他的值作为模数，则答案一定比 $W_{max2}$ 小，那么一定不优，由此对于小 A 的查询就只需要维护一个最大值和次大值就可以了。

那么现在考虑小 B 的查询，同上，这个查询要求等价于查询除了选的两个点的整颗树中的次大值。

对于这个查询，其实完全可以这么操作：记录下来小 A 选的两个点和他们的值，然后将他们单点修改成 $-1$，再查询整颗树的次大值就可以了，最后再把这两个点改回原先的值。

这样子搞思路异常简单，而且时间复杂度是树剖标准的 $O(q \log_2^2 n)$。虽然常数特别大，但是代码很好写，只需要加~~亿~~点卡常技巧，再把语言换成 c++23 或者 c++20 就可以过掉了。

## code：

~~~cpp
#include <bits/stdc++.h>
#define ls (p<<1)      // 左儿子节点索引
#define rs ((p<<1)|1)  // 右儿子节点索引

using namespace std;

namespace fastio
{    
	// 快速I/O优化实现（省略具体实现细节）
    // 支持高速读入整数、浮点数，高速输出各种数据类型
    // 包含输入类IN和输出类OUT
    const int bufl=1<<20;
    const double base1[16]={1,1e-1,1e-2,1e-3,1e-4,1e-5,1e-6,1e-7,1e-8,1e-9,1e-10,1e-11,1e-12,1e-13,1e-14,1e-15};
    const double base2[16]={1,1e1,1e2,1e3,1e4,1e5,1e6,1e7,1e8,1e9,1e10,1e11,1e12,1e13,1e14,1e15};
    struct IN{
        FILE *IT;char ibuf[bufl],*is=ibuf,*it=ibuf;
        IN(){IT=stdin;}IN(char *a){IT=fopen(a,"r");}
        inline char getChar(){if(is==it){it=(is=ibuf)+fread(ibuf,1,bufl,IT);if(is==it)return EOF;}return *is++;}
        template<typename Temp>inline void getInt(Temp &a){a=0;int b=0,c=getChar();while(c<48||c>57)b^=(c==45),c=getChar();while(c>=48&&c<=57)a=(a<<1)+(a<<3)+c-48,c=getChar();if(b)a=-a;}
        template<typename Temp>inline void getDouble(Temp &a){a=0;int b=0,c=getChar(),d=0;__int128 e=0,f=0;while(c<48||c>57)b^=(c==45),c=getChar();while(c>=48&&c<=57)e=(e<<1)+(e<<3)+c-48,c=getChar();if(c==46){c=getChar();while(c>=48&&c<=57)d++,f=(f<<1)+(f<<3)+c-48,c=getChar();}a=e+base1[d]*f;if(b)a=-a;}
        IN& operator>>(char &a){a=getChar();return *this;}
        IN& operator>>(char *a){do{*a=getChar();}while(*a<=32);while(*a>32)*++a=getChar();*a=0;return *this;}
        IN& operator>>(string &a){char b=getChar();while(b<=32)b=getChar();while(b>32)a+=b,b=getChar();return *this;}
        IN& operator>>(int &a){getInt(a);return *this;}
        IN& operator>>(long long &a){getInt(a);return *this;}
        IN& operator>>(__int128 &a){getInt(a);return *this;}
        IN& operator>>(float &a){getDouble(a);return *this;}
        IN& operator>>(double &a){getDouble(a);return *this;}
        IN& operator>>(long double &a){getDouble(a);return *this;}
    };
    struct OUT{
        FILE *IT;char obuf[bufl],*os=obuf,*ot=obuf+bufl;int Eps;long double Acc;
        OUT(){IT=stdout,Eps=6,Acc=1e-6;}OUT(char *a){IT=fopen(a,"w"),Eps=6,Acc=1e-6;}
        inline void ChangEps(int x=6){Eps=x;}
        inline void flush(){fwrite(obuf,1,os-obuf,IT);os=obuf;}
        inline void putChar(int a){*os++=a;if(os==ot)flush();}
        template<typename Temp>inline void putInt(Temp a){if(a<0){putChar(45);a=-a;}if(a<10){putChar(a+48);return;}putInt(a/10);putChar(a%10+48);}
        template<typename Temp>inline void putLeading(Temp a,int b){if(!b)return;putLeading(a/10,b-1);putChar(a%10+48);}
        template<typename Temp>inline void putDouble(Temp a){if(a<0){putChar(45);a=-a;}__int128 b=a;putInt(b);a-=b;a*=base2[Eps];b=a+Acc;putChar(46);putLeading(b,Eps);}
        OUT& operator<<(char a){putChar(a);return *this;}
        OUT& operator<<(char *a){while(*a>32)putChar(*a++);return *this;}
        OUT& operator<<(string a){for(auto c:a)putChar(c);return *this;}
        OUT& operator<<(int a){putInt(a);return *this;}
        OUT& operator<<(long long a){putInt(a);return *this;}
        OUT& operator<<(__int128 a){putInt(a);return *this;}
        OUT& operator<<(float a){putDouble(a);return *this;}
        OUT& operator<<(double a){putDouble(a);return *this;}
        OUT& operator<<(long double a){putDouble(a);return *this;}
        ~OUT(){flush();}
    };
}
using fastio::IN;
using fastio::OUT;
IN fin;    // 全局输入对象
OUT fout;  // 全局输出对象
#define cin fin   // 重定向标准输入
#define cout fout // 重定向标准输出
//以上是快写快读

const int N = 1e5 + 100; // 最大节点数
int n, q, tot;           // 节点数，查询数，DFS序计数器
// 树链剖分相关数组
int point[N];    // 节点的初始权值
int idx[N];      // 节点在DFS序中的位置
int top[N];      // 节点所在重链的顶端节点
int fa[N];       // 节点的父节点
int dep[N];      // 节点的深度
int siz[N];      // 以节点为根的子树大小
int hson[N];     // 节点的重儿子
int pre[N];      // DFS序对应回原节点的映射
vector<int> g[N]; // 树的邻接表表示

// 第一次DFS：计算子树大小、深度、重儿子
void dfs1(int u) {
    siz[u] = 1; // 初始化子树大小
    // 遍历所有子节点
    for (int v : g[u]) {
        if (v == fa[u]) continue; // 跳过父节点
        fa[v] = u;                // 设置父节点
        dep[v] = dep[u] + 1;      // 计算子节点深度
        dfs1(v);                  // 递归遍历
        siz[u] += siz[v];         // 累加子树大小
        // 更新重儿子（选择子树最大的子节点）
        if (siz[v] > siz[hson[u]]) hson[u] = v;
    }
}

// 第二次DFS：构建DFS序和重链
void dfs2(int u, int tp) {
    idx[u] = ++tot; // 分配DFS序编号
    pre[tot] = u;   // 记录DFS序对应的原节点
    top[u] = tp;    // 记录所在重链顶端
    // 优先遍历重儿子（保证重链连续）
    if (hson[u]) dfs2(hson[u], tp);
    // 遍历轻儿子（每个轻儿子都是新重链的起点）
    for (int v : g[u]) {
        if (v == fa[u] || v == hson[u]) continue;
        dfs2(v, v); // 新重链以v为顶端
    }
}
//以上是树剖预处理

// 线段树节点结构体
struct node {
    int max1, max2; // 最大值和严格次大值
    int id1, id2;    // 对应节点的原始ID
} tr[N << 3];        // 线段树数组

// 自定义比较函数：按值降序排序
inline bool cmp(pair<int, int> a, pair<int, int> b) {
    return a.first > b.first;
}

// 合并两个线段树节点
inline node merge(node x, node y) {
    node res = {-1, -1, -1, -1}; // 初始化为无效状态
    vector<pair<int, int>> tmp;   // 候选值列表（值，节点ID）
    
    // 收集两个节点的所有有效值（最多4个）
    if (x.id1 != -1) tmp.push_back({x.max1, x.id1});
    if (x.id2 != -1) tmp.push_back({x.max2, x.id2});
    if (y.id1 != -1) tmp.push_back({y.max1, y.id1});
    if (y.id2 != -1) tmp.push_back({y.max2, y.id2});
    
    if (tmp.empty()) return res; // 没有有效值直接返回
    
    // 按值降序排序候选值
    sort(tmp.begin(), tmp.end(), cmp);
    
    // 设置最大值和对应节点
    res.max1 = tmp[0].first;
    res.id1 = tmp[0].second;
    
    // 寻找严格次大值（不等于最大值的最大数）
    for (int i = 1; i < tmp.size(); i++) {
        if (tmp[i].first != res.max1) {
            res.max2 = tmp[i].first;
            res.id2 = tmp[i].second;
            break;
        }
    }
    return res;
}

// 线段树向上更新
inline void pushup(int p) {
    tr[p] = merge(tr[ls], tr[rs]);
}

// 构建线段树
inline void build(int p, int l, int r) {
    if (l == r) { // 叶节点：存储单个节点的信息
        int node_id = pre[l]; // 获取DFS序对应节点
        tr[p].max1 = point[node_id];
        tr[p].id1 = node_id;
        tr[p].max2 = -1; // 没有次大值
        tr[p].id2 = -1;
        return;
    }
    int mid = (l + r) >> 1;
    build(ls, l, mid);      // 构建左子树
    build(rs, mid + 1, r);  // 构建右子树
    pushup(p);              // 合并子节点信息
}

// 单点加法更新（类型0操作）
inline void update1(int p, int l, int r, int pos, int k) {
    if (l == r) {
        tr[p].max1 += k; // 直接增加权值
        return;
    }
    int mid = (l + r) >> 1;
    if (pos <= mid) update1(ls, l, mid, pos, k);
    else update1(rs, mid + 1, r, pos, k);
    pushup(p); // 更新后向上合并
}

// 单点覆盖更新（临时屏蔽节点用）
inline void update2(int p, int l, int r, int pos, int k) {
    if (l == r) {
        tr[p].max1 = k; // 直接设置新权值
        return;
    }
    int mid = (l + r) >> 1;
    if (pos <= mid) update2(ls, l, mid, pos, k);
    else update2(rs, mid + 1, r, pos, k);
    pushup(p);
}

// 区间查询
inline node query(int p, int l, int r, int ql, int qr) {
    if (ql <= l && r <= qr) return tr[p]; // 完全包含直接返回
    
    node res = {-1, -1, -1, -1}; // 初始化为无效值
    int mid = (l + r) >> 1;
    
    // 合并左右子树的结果
    if (ql <= mid) res = merge(res, query(ls, l, mid, ql, qr));
    if (qr > mid) res = merge(res, query(rs, mid + 1, r, ql, qr));
    
    return res;
}

//以上是线段树

// 点权增加操作（对外接口）
inline void add_point(int u, int k) {
    update1(1, 1, n, idx[u], k); // 调用加法更新
}

// 查询路径(x,y)上的最大/次大节点
inline node ask_path(int x, int y) {
    node res = {-1, -1, -1, -1}; // 初始化结果
    
    // 树链剖分标准过程：不断向上跳重链
    while (top[x] != top[y]) {
        if (dep[top[x]] < dep[top[y]]) swap(x, y);
        // 合并当前重链区间
        res = merge(res, query(1, 1, n, idx[top[x]], idx[x]));
        x = fa[top[x]]; // 跳到重链顶端的父节点
    }
    
    // 处理最后一条重链
    if (dep[y] < dep[x]) swap(x, y);
    res = merge(res, query(1, 1, n, idx[x], idx[y]));
    
    return res;
}

// 处理查询操作（类型1）
inline void solve(int x, int y) {
    int sum1, sum2;
    // 步骤1：获取路径上的最大值和严格次大值
    node res1 = ask_path(x, y);
    sum1 = res1.max2; // 路径严格次大值
    
    // 无次大值（路径上节点值相同或不足2个不同值）
    if (sum1 == -1) {
        cout << -1 << '\n';
        return;
    }
    
    /* 关键操作：临时屏蔽最大/次大节点 */
    // 记录原始值并临时设为-1（使它们不影响全局查询）
    if (res1.id1 != -1) update2(1, 1, n, idx[res1.id1], -1);
    if (res1.id2 != -1) update2(1, 1, n, idx[res1.id2], -1);
    
    // 步骤2：查询整棵树的最大/次大值（排除路径关键节点后）
    node res2 = query(1, 1, n, 1, n);
    sum2 = res2.max2; // 全局严格次大值
    
    // 恢复原始值（解除屏蔽）
    if (res1.id1 != -1) update2(1, 1, n, idx[res1.id1], res1.max1);
    if (res1.id2 != -1) update2(1, 1, n, idx[res1.id2], res1.max2);
    
    // 输出结果：路径次大值 + 全局次大值
    cout << sum1 << ' ' << sum2 << '\n';
}

int main() {
    cin >> n; // 读入节点数
    
    // 建树
    for (int i = 1; i < n; i++) {
        int u, v;
        cin >> u >> v;
        g[u].push_back(v);
        g[v].push_back(u); // 无向边
    }
    
    // 读入节点初始权值
    for (int i = 1; i <= n; i++) cin >> point[i];
    
    // 树链剖分预处理
    dfs1(1); // 从根节点1开始
    dfs2(1, 1); // 从根节点1开始，初始重链顶端为1
    
    // 构建线段树（基于DFS序）
    build(1, 1, n);
    
    // 处理查询
    cin >> q;
    while (q--) {
        int opt, x, y;
        cin >> opt >> x >> y;
        if (opt == 0) add_point(x, y); // 点权增加操作
        if (opt == 1) solve(x, y);     // 路径查询操作
    }
    return 0;
}
~~~
