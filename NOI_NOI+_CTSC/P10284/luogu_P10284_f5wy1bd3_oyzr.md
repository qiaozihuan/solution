### 做法一：分块 + Treap（在线）

#### 1. 思路

注意到 $a_i \le 2 \times 10^5$，这个值域是比较小的，可以进行分块预处理（设块长为 $B$）

那么对于询问，我们先二分跳到第一个 $x \in [-2 \times 10^5,2 \times 10^5]$ 的情况，再走一下非整块和整块部分，复杂度为 $O(B + \frac{B}{n})$

下面的问题是我们如何在一个较小的复杂度内预处理每个块

对于一个操作，我们发现，它会使 $(L,0] \to (L+a_i,a_i]$，$(0,R) \to (-a_i,R-a_i)$，区间会一点点缩小，而且因为 $a_i$ 单调递减，区间一定是连续的，那我们考虑如何维护它

可以使用 treap，这样可以记录每个点的 $id$ 和 $val$ 信息

![两种情况的分类](https://cdn.luogu.com.cn/upload/image_hosting/rfax1vpx.png)

我们每次按 $val$ 在 0 点把区间拆分成两部分，然后给 $rt1$ 打上 $+a_i$ 的 tag，给 $rt2$ 打上 $-a_i$ 的 tag

对于重合区间，我们可以把 $rt3$ 的每个结点遍历一遍，记录一下 $val$ 对应的 $id$，然后把 $rt4$ 的每个结点的 $id$ 使用并查集合并到和它 $val$ 相同的 $rt3$ 的节点上，重合区间合并一次后就被删掉了，这部分对于每块来说总复杂度 $O(Vk)$（$k$ 是并查集的复杂度，不知道咋证，应该比较小）

更具体地，对于重合区间的范围，我们有两种情况：（我一开始把区间边界当成 inf 处理了，没考虑分类，挂了好久）

1. $-a_i + 1 \le L + a_i$
    - 重合区间：$[L + a_i, R - a_i]$​
    - 总区间：$[-a_i+1,a_i]$
2. $-a_i + 1 > L + a_i$​
    - 重合区间：$[-a_i+1,a_i]$
    - 总区间：$[L+a_i,R-a_i]$

处理完重复区间后，我们再一次合并子树即可

那么我们就完成了对于每块的处理，复杂度大概是 $O(\frac{n}{b}(V+\sqrt n\log V + V))$​（注意 treap 的建树用一个递归可以做到 $O(V)$）

总结：这个做法的复杂度比较炸裂，我卡着 2.00s 过的，图一乐就好，空间复杂度也到了 $O(\frac{n}{b} V)$​

#### 2. 代码

```c++
#include <bits/stdc++.h>
using namespace std;
const int Maxn = 2e5 + 5, Maxcnt = 50;
const int MaxV = 2e5;
class disjoint_set{
private:
    const static int Size = 2 * Maxn;
    int fa[Size];
public:
    /**
     * @brief 初始化并查集
     */
    void init(){
        for (int i = 0; i < Size; i++)
            fa[i] = i;
    }
    /**
     * @brief 获取 x 节点所在连通块的代表员，并进行路径压缩
     * @param x 要获取代表员的节点
     * @return int x 节点所在连通块的代表员
     */
    int getfa(int x){
        if (fa[x] == x) return x;
        return fa[x] = getfa(fa[x]);
    }
    /**
     * @brief 将第二个连通块合并到第一个连通块
     * @param x 第一个连通块的任一成员
     * @param y 第二个连通块的任一成员
     */
    void merge(int x, int y){
        int fx = getfa(x);
        int fy = getfa(y);
        fa[fy] = fx;
    }
};
disjoint_set DSU;
int mp[2 * Maxn];
class treap{
private:
    #define lson (t[id].ch[0])
    #define rson (t[id].ch[1])
    const static int Size = 2 * Maxn;
    struct Node{
        int val, rnd;
        int size;
        int ch[2];
        int id, lazy;
        Node(){
            size = 0;
            rnd = rand();
            id = val = 0;
            ch[0] = ch[1] = 0;
            lazy = 0;
        }
        Node(int a, int b = 0){
            size = 1;
            rnd = rand();
            id = val = a;
            ch[0] = ch[1] = 0;
            lazy = b;
        }
        bool haveLazy(){
            return lazy != 0;
        }
        void resetLazy(){
            lazy = 0;
        }
        void operator *= (const Node T){
            val += T.lazy;
            lazy += T.lazy;
        }
    };
    int newNode(int val){
        ++tot;
        t[tot] = Node(val);
        return tot;
    }
    void pushdown(int id){
        if (t[id].haveLazy()){
            if (lson)
                t[lson] *= t[id];
            if (rson)
                t[rson] *= t[id];
            t[id].resetLazy();
        }
    }
    void update(int id){
        t[id].size = 1 + t[lson].size + t[rson].size;
    }
public:
    Node t[Size];
    int tot = 0;
    void split(int id, int val, int &x, int &y){
        if (!id)
            return (void)(x = y = 0);
        pushdown(id);
        if (t[id].val <= val){
            x = id;
            split(rson, val, rson, y);
        }
        else{
            y = id;
            split(lson, val, x, lson);
        }
        update(id);
    }
    int merge(int x, int y){
        if (!x || !y)
            return x + y;
        if (t[x].rnd < t[y].rnd){
            pushdown(x);
            t[x].ch[1] = merge(t[x].ch[1], y);
            update(x);
            return x;
        }
        else{
            pushdown(y);
            t[y].ch[0] = merge(x, t[y].ch[0]);
            update(y);
            return y;
        }
    }
    void clear(){
        // for (int i = 1; i <= tot; i++)
        //     t[i] = Node();
        tot = 0;
    }
    void build(int &id, int l, int r){
        if (l > r)
            return;
        int mid = (l + r) >> 1;
        id = newNode(mid);
        build(lson, l, mid - 1);
        build(rson, mid + 1, r);
        update(id);
    }
    void add(int id){
        if (!id)
            return;
        mp[t[id].val + MaxV] = t[id].id;
        add(lson);
        add(rson);
    }
    void upd(int id){
        if (!id)
            return;
        DSU.merge(mp[t[id].val + MaxV] + MaxV, t[id].id + MaxV);
        upd(lson);
        upd(rson);
    }
    void pushdownTree(int id){
        if (!id)
            return;
        pushdown(id);
        pushdownTree(lson);
        pushdownTree(rson);
    }
    void addLazy(int rt, int lazy){
        if (rt == 0)
            return;
        t[rt] *= Node(0, lazy);
    }
    /**
     * @brief 切下来 l <= val <= r 的结点，保证 l或r 是rt的一端
     * @param rt 
     * @param l 
     * @param r 
     * @return int 切下来的结点对应的treap的根
     */
    int cut(int &rt, int l, int r){
        int x = 0, y = 0;
        split(rt, r, rt, x);
        split(rt, l - 1, rt, y);
        rt = merge(rt, x);
        return y;
    }
    // int kth(int rt, int k){
    //     while(rt){
    //         pushdown(rt);
    //         int lsize = t[t[rt].ch[0]].size;
    //         if (k <= lsize)
    //             rt = t[rt].ch[0];
    //         else if (k > lsize + 1)
    //             rt = t[rt].ch[1], k = k - lsize - 1;
    //         else
    //             return t[rt].val;
    //     }
    //     return -2147483648;
    // }
};
treap Treap;
#define block(x) ((x - 1) / blockSize + 1)
#define blockLeft(x) ((x - 1) * blockSize + 1)
#define blockRight(x) min(x * blockSize, n)
int a[Maxn];
long long sum[Maxn];
int val[Maxcnt][2 * Maxn];
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    // freopen("C:\\Users\\oyang\\Downloads\\prob2_platinum_open24\\8.in", "r", stdin);
    // freopen("C:\\Users\\oyang\\Downloads\\prob2_platinum_open24\\8.txt", "w", stdout);
    int n;
    cin >> n;
    for (int i = 1; i <= n; i++)
        cin >> a[i];
    for (int i = 1; i <= n; i++)
        sum[i] = sum[i - 1] + a[i];
    int blockSize = pow(n, 0.71), blockCnt = (n + blockSize - 1) / blockSize;
    for (int b = 1; b <= blockCnt; b++){
        DSU.init();
        int rt = 1;
        Treap.build(rt, -MaxV, MaxV);
        int L = -MaxV, R = MaxV;
        for (int i = blockLeft(b); i <= blockRight(b); i++){
            int rt1 = 0, rt2 = 0, rt3 = 0, rt4 = 0;
            Treap.split(rt, 0, rt1, rt2);
            Treap.addLazy(rt1, a[i]);
            Treap.addLazy(rt2, -a[i]);
            int l = max(L + a[i], -a[i] + 1), r = min(R - a[i], a[i]);
            // cout << "-------------" << endl;
            // cout << i << ' ' << Treap.kth(rt1, 1) << ' ' << Treap.kth(rt1, Treap.t[rt1].size)<< endl;
            // cout << i << ' ' << Treap.kth(rt2, 1) << ' ' << Treap.kth(rt2, Treap.t[rt2].size) << endl;
            // cout << l << ' ' << r << endl;
            rt3 = Treap.cut(rt1, l, r);
            rt4 = Treap.cut(rt2, l, r);
            // if (Treap.t[rt3].size != Treap.t[rt4].size){
            //     cout << endl;
            //     cout << endl;
            //     cout << "!!!!!!!!!!!!!!!!!!!!!!" << endl;
            //     cout << a[i] << endl;
            //     cout << l << ' ' << r << endl;
            //     cout << Treap.kth(rt3, 1) << ' ' << Treap.kth(rt4, 1) << endl;
            //     cout << Treap.t[rt3].size << ' ' << Treap.t[rt4].size << endl;
            // }
            // assert(Treap.t[rt3].size == Treap.t[rt4].size);
            Treap.pushdownTree(rt3);
            Treap.add(rt3);
            Treap.pushdownTree(rt4);
            Treap.upd(rt4);
            if (L + a[i] < -a[i] + 1)
                rt = Treap.merge(Treap.merge(rt1, rt3), rt2);
            else
                rt = Treap.merge(Treap.merge(rt2, rt3), rt1);
            L = min(L + a[i], -a[i] + 1), R = max(R - a[i], a[i]);
            // cout << L << ' ' << R << endl;
        }
        Treap.pushdownTree(rt);
        for (int i = 1; i <= Treap.tot; i++)
            val[b][Treap.t[i].id + MaxV] = Treap.t[i].val;
        for (int i = -MaxV; i <= MaxV; i++)
            val[b][i + MaxV] = val[b][DSU.getfa(i + MaxV)];
        // if (DSU.getfa(i + MaxV) != i + MaxV){
        //     cout << "?" << endl;
        //     cout << b << endl;
        //     cout << val[b][i + MaxV] << endl;
        //     cout << DSU.getfa(i + MaxV) << ' ' << i + MaxV << endl;
        // }
        // assert(DSU.getfa(i + MaxV) == i + MaxV);
        Treap.clear();
    }
    int q;
    cin >> q;
    while (q--){
        int l, r;
        long long x;
        cin >> l >> r >> x;
        int L = l - 1, R = r, ans = r;
        if (x >= 0){
            while (L <= R){
                int mid = (L + R) >> 1;
                if (x - (sum[mid] - sum[l - 1]) <= MaxV)
                    R = mid - 1, ans = mid;
                else
                    L = mid + 1;
            }
            x = x - (sum[ans] - sum[l - 1]);
        }else{
            while (L <= R){
                int mid = (L + R) >> 1;
                if (x + (sum[mid] - sum[l - 1]) >= -MaxV)
                    R = mid - 1, ans = mid;
                else
                    L = mid + 1;
            }
            x = x + (sum[ans] - sum[l - 1]);
        }
        l = ans + 1;
        if (l > r){   
            cout << x << endl;
            continue;
        }
        if (block(l) == block(r)){
            for (int i = l; i <= r; i++){
                if (x <= 0)
                    x += a[i];
                else
                    x -= a[i];
            }
        }else{
            for (int i = l; i <= blockRight(block(l)); i++){
                if (x <= 0)
                    x += a[i];
                else
                    x -= a[i];
            }
            for (int i = block(l) + 1; i <= block(r) - 1; i++){
                x = val[i][x + MaxV];
            }
            for (int i = blockLeft(block(r)); i <= r; i++){
                if (x <= 0)
                    x += a[i];
                else
                    x -= a[i];
            }
        }
        cout << x << endl;
    }
    return 0;
}
```



### 做法二：Treap（离线）

#### 1. 思路

我们还是开一个 treap 维护，维护情况几乎和上面的相同，但是我们发现每个块维护一个 treap 太麻烦了，我们把整个询问离线下来跑一次 treap 就够了，treap 的维护方法和上面一样

对于每个新到的点，由于当前区间是连续的，treap 里第 $val - L + 1$ 个点的值就是 $val$，我们把 $id$ 合并到这个点的 $id$ 上即可

对于每个查询，我们的区间是连续的，treap 里 $id$ 对应结点的 $rank + L - 1$，就是我们的 $ans$

- 这里需要顺序建 treap，以获得 $id$ 和 treap 结点编号的对应关系
- 给定一个结点求 $rank$ 我们可以一直向它的 $fa$ 跳，如果它是 $fa$ 的右子，那么 $fa$ 的左子和 $fa$ 都比它小，累加即可

总复杂度  $O((n + q) \log V)$

注意二分应该跳到最小的 $mid$ 满足 $x + a_l + a_{l+1} + \cdots + a_{mid} \in [-a_{mid}+1, a_{mid}]$

#### 2. 代码

```c++
#include <bits/stdc++.h>
using namespace std;
const int Maxn = 2e5 + 5;
const int MaxV = 2e5;
class disjoint_set{
private:
    const static int Size = 3 * Maxn;
    int fa[Size];
public:
    /**
     * @brief 初始化并查集
     */
    void init(){
        for (int i = 0; i < Size; i++)
            fa[i] = i;
    }
    /**
     * @brief 获取 x 节点所在连通块的代表员，并进行路径压缩
     * @param x 要获取代表员的节点
     * @return int x 节点所在连通块的代表员
     */
    int getfa(int x){
        if (fa[x] == x) return x;
        return fa[x] = getfa(fa[x]);
    }
    /**
     * @brief 将第二个连通块合并到第一个连通块
     * @param x 第一个连通块的任一成员
     * @param y 第二个连通块的任一成员
     */
    void merge(int x, int y){
        int fx = getfa(x);
        int fy = getfa(y);
        fa[fy] = fx;
    }
};
disjoint_set DSU;
int mp[2 * Maxn];
class treap{
private:
    #define lson (t[id].ch[0])
    #define rson (t[id].ch[1])
    const static int Size = 2 * Maxn;
    int f[Size];
    struct Node{
        int val, rnd;
        int size;
        int ch[2];
        int id, lazy;
        Node(){
            size = 0;
            rnd = rand();
            id = val = 0;
            ch[0] = ch[1] = 0;
            lazy = 0;
        }
        Node(int a, int b = 0){
            size = 1;
            rnd = rand();
            id = val = a;
            ch[0] = ch[1] = 0;
            lazy = b;
        }
        bool haveLazy(){
            return lazy != 0;
        }
        void resetLazy(){
            lazy = 0;
        }
        void operator *= (const Node T){
            val += T.lazy;
            lazy += T.lazy;
        }
    };
    void pushdown(int id){
        if (t[id].haveLazy()){
            if (lson)
                t[lson] *= t[id];
            if (rson)
                t[rson] *= t[id];
            t[id].resetLazy();
        }
    }
    void update(int id){
        t[id].size = 1 + t[lson].size + t[rson].size;
        if (lson)
            f[lson] = id;
        if (rson)
            f[rson] = id;
        f[id] = 0;
    }
public:
    Node t[Size];
    int newNode(int val){
        ++tot;
        t[tot] = Node(val);
        return tot;
    }
    int tot = 0;
    void split(int id, int val, int &x, int &y){
        if (!id)
            return (void)(x = y = 0);
        pushdown(id);
        if (t[id].val <= val){
            x = id;
            split(rson, val, rson, y);
        }
        else{
            y = id;
            split(lson, val, x, lson);
        }
        update(id);
    }
    int merge(int x, int y){
        if (!x || !y)
            return x + y;
        if (t[x].rnd < t[y].rnd){
            pushdown(x);
            t[x].ch[1] = merge(t[x].ch[1], y);
            update(x);
            return x;
        }
        else{
            pushdown(y);
            t[y].ch[0] = merge(x, t[y].ch[0]);
            update(y);
            return y;
        }
    }
    void add(int id){
        if (!id)
            return;
        mp[t[id].val + MaxV] = t[id].id;
        add(lson);
        add(rson);
    }
    void upd(int id){
        if (!id)
            return;
        DSU.merge(mp[t[id].val + MaxV] + MaxV, t[id].id + MaxV);
        upd(lson);
        upd(rson);
    }
    void pushdownTree(int id){
        if (!id)
            return;
        pushdown(id);
        pushdownTree(lson);
        pushdownTree(rson);
    }
    void addLazy(int rt, int lazy){
        if (rt == 0)
            return;
        t[rt] *= Node(0, lazy);
    }
    /**
     * @brief 切下来 l <= val <= r 的结点，保证 l或r 是rt的一端
     * @param rt 
     * @param l 
     * @param r 
     * @return int 切下来的结点对应的treap的根
     */
    int cut(int &rt, int l, int r){
        int x = 0, y = 0;
        split(rt, r, rt, x);
        split(rt, l - 1, rt, y);
        rt = merge(rt, x);
        return y;
    }
    Node kth(int rt, int k){
        while(rt){
            pushdown(rt);
            int lsize = t[t[rt].ch[0]].size;
            if (k <= lsize)
                rt = t[rt].ch[0];
            else if (k > lsize + 1)
                rt = t[rt].ch[1], k = k - lsize - 1;
            else
                return t[rt];
        }
        return Node(-2147483648);
    }
    int rank(int id){
        int res = t[lson].size + 1; //id的左子树和id自己
        for (int fa = f[id]; fa; id = fa, fa = f[id])
            if (id == t[fa].ch[1])
                res += t[t[fa].ch[0]].size + 1; //fa的左子树和fa自己
        return res;
    }
};
treap Treap;
int a[Maxn];
long long sum[Maxn];
int ans[Maxn];
struct Node{
    int id;
    int val;
};
vector <Node> change[Maxn], query[Maxn];
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int n;
    cin >> n;
    for (int i = 1; i <= n; i++)
        cin >> a[i];
    for (int i = 1; i <= n; i++)
        sum[i] = sum[i - 1] + a[i];
    int q;
    cin >> q;
    for (int i = 1; i <= q; i++){
        int l, r;
        long long x;
        cin >> l >> r >> x;
        int L = l - 1, R = r, res = r;
        if (x >= 0){
            while (L <= R){
                int mid = (L + R) >> 1;
                if (x - (sum[mid] - sum[l - 1]) <= a[res])
                    R = mid - 1, res = mid;
                else
                    L = mid + 1;
            }
            x = x - (sum[res] - sum[l - 1]);
        }else{
            while (L <= R){
                int mid = (L + R) >> 1;
                if (x + (sum[mid] - sum[l - 1]) > -a[res])
                    R = mid - 1, res = mid;
                else
                    L = mid + 1;
            }
            x = x + (sum[res] - sum[l - 1]);
        }
        l = res + 1;
        // cout << i << ' ' << l << ' ' << r << ' ' << x << ' ' << a[res] << endl;
        if (l > r){
            ans[i] = x;
        }else{
            change[l].push_back({i, (int)x});
            query[r].push_back({i, (int)x});
        }
    }
    DSU.init();
    int rt = 0;
    for (int i = -MaxV; i <= MaxV; i++)
        rt = Treap.merge(rt, Treap.newNode(i));
    int L = -MaxV, R = MaxV;
    //重要性质：区间一定是连续的, 结点id=结点初始值, 结点编号=结点初始值+MaxV+1=id+MaxV+1
    for (int i = 1; i <= n; i++){
        for (auto [id, val]: change[i]){
            // cout << "C: " << i << ' ' << id << ' ' << val - L + 1 << endl;
            DSU.merge(Treap.kth(rt, val - L + 1).id + MaxV, id + 2 * MaxV);
        }
        int rt1 = 0, rt2 = 0, rt3 = 0, rt4 = 0;
        Treap.split(rt, 0, rt1, rt2);
        Treap.addLazy(rt1, a[i]);
        Treap.addLazy(rt2, -a[i]);
        int l = max(L + a[i], -a[i] + 1), r = min(R - a[i], a[i]);
        rt3 = Treap.cut(rt1, l, r);
        rt4 = Treap.cut(rt2, l, r);
        Treap.pushdownTree(rt3);
        Treap.add(rt3);
        Treap.pushdownTree(rt4);
        Treap.upd(rt4);
        if (L + a[i] < -a[i] + 1)
            rt = Treap.merge(Treap.merge(rt1, rt3), rt2);
        else
            rt = Treap.merge(Treap.merge(rt2, rt3), rt1);
        L = min(L + a[i], -a[i] + 1), R = max(R - a[i], a[i]);
        for (auto [id, val]: query[i]){
            // cout << "Q: " << id << ' ' << ' '  << id + 2 * MaxV << ' ' << DSU.getfa(id + 2 * MaxV) + 1 << endl;
            ans[id] = Treap.rank(DSU.getfa(id + 2 * MaxV) + 1) + L - 1;
        }
    }
    for (int i = 1; i <= q; i++)
        cout << ans[i] << endl;
    return 0;
}
```
