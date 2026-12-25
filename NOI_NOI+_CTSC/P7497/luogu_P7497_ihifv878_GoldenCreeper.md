题目传送门：[P7497 四方喝彩](https://www.luogu.com.cn/problem/P7497)

---

建议做本题之前，先做 [【模板】线段树 1](https://www.luogu.com.cn/problem/P3372) 和 [P3373 【模板】线段树 2](https://www.luogu.com.cn/problem/P3373)。这样我们只需要考虑操作 3 就可以了。

开始我觉得只需要维护区间封锁的持续时间就好了，在被封锁时不更新区间，~~这道题太简单了！~~

但其实这是不对的。我们举个例子：现在有区间 $[1, 2]$ ，先把区间 $\times2$，此时父节点的乘法懒标记为 $2$ 。对第 $2$ 个节点封锁 1 个单位时间，然后再把整个区间 $\times2$，此时父节点的乘法懒标记为 $4$，然后查询第二个点。问题来了，此时要下传懒标记，但是父节点有一部分懒标记是在所求的子节点被封锁时变化的，不应该下传那部分懒标记。维护每次懒标记的时间并判断是否下传不太可行，所以这个做法是不对的。

但我们可以根据上面想到，虽然我们不能根据父节点的懒标记直接更新子节点，但我们可以记录子节点的信息，并判断如何更新。具体的讲，对于每个点，我们记录其所表示区间中被未被封锁的数量、被封锁的元素的和、未被封锁的元素的和、被封锁的时间、乘法懒标记和加法懒标记。

想清楚这些，我们就可以开始写了。

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)

using namespace std;

const int N = 1e6 + 10, mod = 1e9 + 7;

// 定义线段树节点的结构体
struct seg{
    int bl, unlock, lock, add, time, len; 
    // bl: 是否被封锁
    // unlock: 未被封锁的元素的惊险值之和
    // lock: 被封锁的元素的惊险值之和
    // add: 加法懒标记
    // time: 乘法懒标记
    // len: 未被封锁的元素的个数
}s[4 * N];

// 更新节点的信息, 板子内容
void pushup(int x){
    if (s[x].bl == 0){
        s[x].unlock = (s[ls(x)].unlock + s[rs(x)].unlock) % mod;
        s[x].lock = (s[ls(x)].lock + s[rs(x)].lock) % mod;
        s[x].len = (s[ls(x)].len + s[rs(x)].len) % mod;
    }
}

int n, m, a[N];

// 构建线段树
void build(int x, int l, int r){
    s[x].time = 1;
    if (l == r){
        cin >> a[l];
        s[x].unlock = a[l];
        s[x].len = 1;
        return;
    }
    int mid = (l + r) >> 1;
    build(ls(x), l, mid);
    build(rs(x), mid + 1, r);
    pushup(x);
}

void pushdown(int x, int l, int r){
    int mid = (l + r) >> 1;
    if (s[ls(x)].bl == 0){
        s[ls(x)].unlock = (s[ls(x)].unlock * s[x].time + s[x].add * s[ls(x)].len % mod) % mod;
        s[ls(x)].add = (s[ls(x)].add * s[x].time % mod + s[x].add) % mod;
        s[ls(x)].time = (s[ls(x)].time * s[x].time) % mod;
    }
    if (s[rs(x)].bl == 0){
        s[rs(x)].unlock = (s[rs(x)].unlock * s[x].time + s[x].add * s[rs(x)].len % mod) % mod;
        s[rs(x)].add = (s[rs(x)].add * s[x].time % mod + s[x].add) % mod;
        s[rs(x)].time = (s[rs(x)].time * s[x].time) % mod;
    }
    s[x].add = 0, s[x].time = 1; // 重置懒标记
}

void modify(int x, int l, int r, int ql, int qr, int k, int opr){
    if (s[x].bl) return; // 如果当前节点被封锁，则直接返回
    if (ql <= l && r <= qr){
        if (opr == 1){ // 操作类型为加法
            s[x].unlock = (s[x].unlock + k * s[x].len % mod) % mod;
            s[x].add = (s[x].add + k) % mod;
        }
        if (opr == 2){ // 操作类型为乘法
            s[x].unlock = s[x].unlock * k % mod;
            s[x].add = s[x].add * k % mod;
            s[x].time = s[x].time * k % mod;
        }
        return;
    }
    int mid = (l + r) >> 1;
    pushdown(x, l, r)
    if (ql <= mid) modify(ls(x), l, mid, ql, qr, k, opr);
    if (qr > mid) modify(rs(x), mid + 1, r, ql, qr, k, opr);
    pushup(x);
}

void Lock(int x, int l, int r, int ql, int qr){
    if (ql <= l && r <= qr){
        if (l != r) pushdown(x, l, r); // 如果当前节点不是叶子节点，则延迟更新当前节点的信息
        if (s[x].bl == 0){ // 如果当前节点未被封锁
            s[x].lock = (s[x].unlock + s[x].lock) % mod; // 更新被封锁的元素的惊险值
            s[x].unlock = s[x].len = 0; // 清空未被封锁的元素的惊险值和个数
        }
        ++s[x].bl; // 标记当前节点为被封锁
        return;
    }
    pushdown(x, l, r);
    int mid = (l + r) >> 1;
    if (ql <= mid) Lock(ls(x), l, mid, ql, qr);
    if (qr > mid) Lock(rs(x), mid + 1, r, ql, qr);
    pushup(x);
}

void unLock(int x, int l, int r, int ql, int qr){
    if (ql <= l && r <= qr){
        --s[x].bl;
        if (s[x].bl == 0){ // 如果当前节点不再被封锁
            if (l == r) swap(s[x].unlock, s[x].lock), s[x].len = 1; // 交换未被封锁的元素的惊险值和被封锁的元素的惊险值，并更新未被封锁的元素个数为 1
            else pushup(x);
        }
        return;
    }
    pushdown(x, l, r);
    int mid = (l + r) >> 1;
    if (ql <= mid) unLock(ls(x), l, mid, ql, qr);
    if (qr > mid) unLock(rs(x), mid + 1, r, ql, qr);
    pushup(x);
}

int query(int x, int l, int r, int ql, int qr){
    if (ql <= l && r <= qr) return (s[x].unlock + s[x].lock) % mod; 
    pushdown(x, l, r);
    int mid = (l + r) >> 1, ret = 0;
    if (ql <= mid) ret += query(ls(x), l, mid, ql, qr);
    if (qr > mid) ret += query(rs(x), mid + 1, r, ql, qr);
    return ret % mod;
}

vector<pair<int,int>> t[N];

signed main(){
    cin >> n >> m;
    build(1, 1, n);
    for (int i = 1;i <= m;++i){
        int op, l, r, x;
        cin >> op >> l >> r;
        if (op <= 3) cin >> x;
        if (op <= 2) modify(1, 1, n, l, r, x, op);
        if (op == 3) Lock(1, 1, n, l, r), t[i + x].push_back({l, r});
        if (op == 4) cout << query(1, 1, n, l, r) << endl;
        for (auto j : t[i]) unLock(1, 1, n, j.first, j.second); //t[i] 表示 t[i] 解封的区间
    }
    return 0;
}
```
