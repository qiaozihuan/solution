Upd on 2026.3.31：更换新的参考代码。

---

K-D Tree 是一种很巧妙的数据结构，可以高效维护一个 $k$ 维空间。

限于个人水平，文中可能存在不足之处，望不吝批评指正。

## K-D Tree 简介

K-D Tree 是一种维护 $k$ 维空间信息的**二叉树**，其每个节点代表空间的一部分，每个节点的左右子树都是两个**不相交的** $k$ 维空间。

相比于 cdq 分治，K-D Tree 可以处理**强制在线**的问题；相比于树套树，K-D Tree 的**内存消耗**又很小。

在 OI 中，一般有 $k = 2$ 或 $k = 3$，极少数情况下会用到 $k = 4$，很少见到 $k$ 很大的题。因此，本文中所有复杂度分析都认为 $k$ 是常数。

## 建树（Build）

下面我们以 $k = 2$ 为例，讲述 K-D Tree 的建树过程。

第一步，我们需要选择一个维度，然后把空间分割。分割时要找到这个维度的**中位数**为分界线，把空间内的元素均匀地分成两部分。以下图为例：

![如果看到这行字，说明图片炸了，请联系作者，谢谢哦~](https://cdn.luogu.com.cn/upload/image_hosting/yc8xijkd.png)


图中，我们选择了**横坐标的维度**，然后找到了这个维度的**中位数（红色的点）**，并把空间分成了左右两个子树。当 $k = 3$ 时同理，空间会被划分为两个长方体。

第二步，我们需要继续划分空间，但应当**换一个维度**。具体地，以 $k = 2$ 为例，要横着切一下，再竖着切一下，交替进行。

下面解释一下为什么要交替进行。不妨假设我每次都是竖着切的，不更换维度。那么，此时我构造一组横坐标相同的点（类似于一条链），就可以使 K-D Tree 退化成链了，复杂度自然爆炸。

因此，我们需要对每个维度轮流处理。于是第二次划分后 K-D Tree 长成这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/jk518049.png)

然后递归下去即可。这种建树的方式保证了树高为 $\mathcal{O}(\log n)$ 级别，使得总时间复杂度正确。

## 查询（Query）

在 K-D Tree 上查询是简单的。如果你理解线段树，则能够更快理解这一部分。

在线段树上查询时，我们从根节点开始往下递归，每次检查节点对应的区间于查询区间的关系。如果发现两个区间不交，则没有贡献；如果发现查询的区间包含这个节点对应的区间，则可以直接加上节点的权值和；否则，需要递归下去处理。

对应到 K-D Tree 上是一样的。如果没有交集，就没有贡献；如果完全包含，可以直接加上权值；否则，才需要继续递归下去求解。下面简单说明 $k = 2$ 时其时间复杂度为 $\mathcal{O}(\sqrt{n})$：

以上图（把平面分为四个部分的）为例，容易发现，无论我怎么画水平或竖直的线，都最多穿过两个矩形（不考虑在边界上的情况，因为总能够通过微小的扰动解决）。因此，这种情况下一次最多经过两个被分割的矩形。

因此有 $T(n) = 2 + 2T(\frac{n}{4})$。显然递归层数为 $\log_4n$，根据等比数列求和公式，可以得到其时间复杂度为 $\mathcal{O}(2^{\log_4 n}) = \mathcal{O}(n^{\log_4 2}) = \mathcal{O}(\sqrt{n})$。

同理可以扩展到 $k$ 维的情况，时间复杂度为 $\mathcal{O}(n^{\frac{k - 1}{k}})$。

## 修改（Modify）

修改与查询类似，也是递归处理。

类似于线段树，我们递归下去，遇到严格包含的区间就打懒标记然后结束递归，否则递归处理。

不过要注意，类似线段树，递归处理前要下放懒标记，即调用 `push_down` 函数。

时间复杂度的证明与查询部分一致，这里不再赘述。

## 插入（Insert）

下面考虑在 K-D Tree 中插入一个点，这是线段树中没有的操作。

首先暴力插入肯定是错的，因为直接插进去的话二叉树就不平衡了。

但是，K-D Tree 是不可旋转的，因此也不能像平衡树那样处理。

因此，添加节点导致的不平衡只能通过**重构**解决。

市面上常见的做法有替罪羊树、根号重构、二进制分组等等。当然，也存在一些比较难的论文做法，例如 qbf 老师的集训队论文中提到的空间优化型做法。

本文主要讲解**二进制分组**做法，因为确实速度较快，且容易在考场上实现。

这个做法顾名思义，就是按照二进制，建 $\log n$ 棵 K-D Tree，大小为 $2$ 的非负整数次幂。每次插入一个新的节点，我们会发现总点数 $n$ 增加 $1$，不妨把这个过程**放到二进制上**去思考。每次插入一个数，最低位会增加 $1$，此时插到第一棵大小为 $2^0 = 1$ 的 K-D Tree 中。接下来，如果发现目前 K-D Tree 的大小超过了规定的大小（例如第二次插入，第一棵树就有 $2 > 1$ 个节点），就要进行**进位**操作。对应到树上，就是两棵 K-D Tree 发生了合并，然后对应低位的 K-D Tree 清空。当然，有可能完成进位后下一位又爆了，此时需要继续做进位。每次查询和修改都在这 $\mathcal{O}(\log n)$ 棵 K-D Tree 上**全部**做一遍即可。

最后我们只需要解决 K-D Tree 合并的细节了。每次合并的时候，我们暴力把两棵 K-D Tree 上的节点全拿下来拍到 $k$ 维空间里，重新建树即可。

每次插入一个点相当于二进制加法。由于建树操作本身带 $\log$，因此插入部分总时间复杂度为 $\mathcal{O}(n \log^2 n)$。

对于查询或修改部分，时间复杂度**并没有**退化到 $\mathcal{O}(\sqrt{n}\log n)$，因为：

$$
\mathcal{O}(\sum\limits_{i = 0}^{\log n} \sqrt{2^i}) = \mathcal{O}(\sum\limits_{i = 0}^{\log n} \sqrt{2}^i) = \mathcal{O}(\frac{\sqrt{2}^{\log n} - 1}{\sqrt{2} - 1}) = \mathcal{O}(\sqrt{2}^{\log_2n}) = \mathcal{O}(n^{\log_2\sqrt{2}}) = \mathcal{O}(\sqrt{n})
$$

同理可以推广到任意 $k$，时间复杂度仍然是 $\mathcal{O}(n^{\frac{k - 1}{k}})$。

## 参考实现

下面给出[模板题](https://www.luogu.com.cn/problem/P14312)的参考代码（**写的很烂，仅供参考**）。

::::info[Code]{open}

提交记录：<https://www.luogu.com.cn/record/271217528>。

```cpp
#include<bits/stdc++.h>
// #define int long long
#define fo(i, l, r) for(auto i = (l); i <= (r); i++)
#define fd(i, l, r) for(auto i = (l); i >= (r); i--)
#define fu(i, l, r) for(auto i = (l); i <  (r); i++)
#define y1 zhang_kevin
#define pii pair<int, int>
#define fi first
#define se second
#define vec vector
#define pb push_back
#define eb emplace_back
#define all(v) v.begin(), v.end()
#define ll long long
#define ull unsigned long long
#define flush() (fwrite(obuf, 1, p3 - obuf, stdout), p3 = obuf)
#define puts wrs
using namespace std;
bool ST;
char ibuf[1 << 20], *p1 = ibuf, *p2 = ibuf, obuf[1 << 20], *p3 = obuf;
inline char gc(){
    if(p1 == p2){
        p1 = ibuf, p2 = ibuf + fread(ibuf, 1, 1 << 20, stdin);
        if(p1 == p2) return EOF;
        return *p1++;
    }
    return *p1++;
}
inline char pc(char ch){
    if(p3 == obuf + (1 << 20)) flush();
    *p3 = ch;
    return *p3++;
}
template<typename type>
inline int rd(type &x){
    x = 0; bool f = 0; char ch = gc();
    while(!isdigit(ch)) f |= ch == '-', ch = gc();
    while(isdigit(ch)) x = (x << 1) + (x << 3) + (ch ^ 48), ch = gc();
    return f ? x = -x : 0;
}
template<typename type, typename ...T>
inline void rd(type &x, T &...y){rd(x), rd(y...);}
class Flush{public: ~Flush(){flush();}}_;
template<typename type>
inline void wr(type x){
    if(x < 0) pc('-'), x = -x;
    if(x > 9) wr(x / 10);
    pc(x % 10 + '0');
    return;
}
inline void wrs(string s){for(auto ch : s) pc(ch);}
namespace Solution{
    int k;
    struct KDT{
        struct Node{
            ll l[3], r[3], d[3];
            int ls, rs, sz;
            ll sum, val, tag;
        }t[150005]; int tot = 0;
        inline int newnode(ll d[], ll val){
            int p = ++tot;
            fu(i, 0, k) t[p].l[i] = t[p].r[i] = t[p].d[i] = d[i];
            t[p].ls = t[p].rs = 0;
            t[p].sum = t[p].val = val, t[p].tag = 0;
            return p;
        }
        inline void push_up(int p){
            fu(i, 0, k) t[p].l[i] = t[p].r[i] = t[p].d[i];
            t[p].sum = t[p].val, t[p].sz = 1;
            if(t[p].ls){
                fu(i, 0, k) t[p].l[i] = min(t[p].l[i], t[t[p].ls].l[i]);
                fu(i, 0, k) t[p].r[i] = max(t[p].r[i], t[t[p].ls].r[i]);
                t[p].sum += t[t[p].ls].sum, t[p].sz += t[t[p].ls].sz;
            }
            if(t[p].rs){
                fu(i, 0, k) t[p].l[i] = min(t[p].l[i], t[t[p].rs].l[i]);
                fu(i, 0, k) t[p].r[i] = max(t[p].r[i], t[t[p].rs].r[i]);
                t[p].sum += t[t[p].rs].sum, t[p].sz += t[t[p].rs].sz;
            }
            return;
        }
        inline void apply(int p, ll val){
            if(!p) return;
            t[p].sum += (ll)t[p].sz * val;
            t[p].val += val, t[p].tag += val;
            return;
        }
        inline void push_down(int p){
            if(!t[p].tag) return;
            apply(t[p].ls, t[p].tag), apply(t[p].rs, t[p].tag);
            t[p].tag = 0;
            return;
        }
        int axis;
        inline int build(vec<int> &id, int l, int r, int dep){
            if(l > r) return 0;
            int mid = (l + r) >> 1; axis = dep % k;
            auto cmp = [this](int x, int y){return t[x].d[axis] < t[y].d[axis];};
            nth_element(id.begin() + l, id.begin() + mid, id.begin() + r + 1, cmp);
            int p = id[mid];
            t[p].ls = build(id, l, mid - 1, dep + 1);
            t[p].rs = build(id, mid + 1, r, dep + 1);
            push_up(p);
            return p;
        }
        inline int judge(int p, ll l[], ll r[]){
            if(!p) return 0;
            fu(i, 0, k){
                if(t[p].r[i] < l[i] || t[p].l[i] > r[i]){
                    return 0;
                }
            }
            fu(i, 0, k){
                if(t[p].l[i] < l[i] || t[p].r[i] > r[i]){
                    return 1;
                }
            }
            return 2;
        }
        inline void modify(int p, ll l[], ll r[], ll val){
            int state = judge(p, l, r);
            if(!state) return;
            if(state == 2) return apply(p, val), void();
            push_down(p);
            bool in = true;
            fu(i, 0, k){
                if(t[p].d[i] < l[i] || t[p].d[i] > r[i]){
                    in = false;
                    break;
                }
            }
            if(in) t[p].val += val;
            modify(t[p].ls, l, r, val), modify(t[p].rs, l, r, val);
            push_up(p);
            return;
        }
        inline ll query(int p, ll l[], ll r[]){
            int state = judge(p, l, r);
            if(!state) return 0;
            if(state == 2) return t[p].sum;
            push_down(p);
            bool in = true;
            fu(i, 0, k){
                if(t[p].d[i] < l[i] || t[p].d[i] > r[i]){
                    in = false;
                    break;
                }
            }
            return in * t[p].val + query(t[p].ls, l, r) + query(t[p].rs, l, r);
        }
        inline void push_out(int p, vec<int> &o){
            if(!p) return;
            push_down(p);
            push_out(t[p].ls, o), push_out(t[p].rs, o);
            o.pb(p);
            return;
        }
    }kdt;
    struct KDForest{
        const int mxlog = 20;
        int rt[20]; bool used[20];
        inline void modify(ll l[], ll r[], ll val){
            fu(i, 0, mxlog){
                kdt.modify(rt[i], l, r, val);
            }
            return;
        }
        inline ll query(ll l[], ll r[]){
            ll res = 0;
            fu(i, 0, mxlog){
                res += kdt.query(rt[i], l, r);
            }
            return res;
        }
        inline void insert(ll d[], ll val){
            int p = kdt.newnode(d, val);
            vec<int> cur = {p};
            fu(i, 0, mxlog){
                if(!used[i]){
                    used[i] = true;
                    rt[i] = kdt.build(cur, 0, cur.size() - 1, 0);
                    break;
                }
                kdt.push_out(rt[i], cur), rt[i] = 0, used[i] = false;
            }
            return;
        }
    }t;
    int q;
    inline void Solve(){
        rd(k, q); ll lst = 0;
        while(q--){
            int op; rd(op);
            if(op == 1){
                ll d[k], val;
                fu(i, 0, k) rd(d[i]), d[i] ^= lst;
                rd(val), val ^= lst;
                t.insert(d, val);
            }else if(op == 2){
                ll l[k], r[k], val;
                fu(i, 0, k) rd(l[i]), l[i] ^= lst;
                fu(i, 0, k) rd(r[i]), r[i] ^= lst;
                rd(val), val ^= lst;
                t.modify(l, r, val);
            }else{
                ll l[k], r[k];
                fu(i, 0, k) rd(l[i]), l[i] ^= lst;
                fu(i, 0, k) rd(r[i]), r[i] ^= lst;
                wr(lst = t.query(l, r)), pc('\n');
            }
        }
        return;
    }
}
bool ED;
signed main(){
    clock_t START = clock();
    // freopen("input.in", "r", stdin), freopen("output.out", "w", stdout);
    Solution::Solve();
    cerr << (double)(clock() - START) / CLOCKS_PER_SEC << " s" << '\n';
    cerr << 1.0 * abs(&ED - &ST) / 1024 / 1024 << " MB" << '\n';
    return 0;
}
```

::::

## 鸣谢

- 感谢 @[lizeqi1127](https://www.luogu.com.cn/user/842626) 老师为我提供 K-D Tree 学习的帮助。
