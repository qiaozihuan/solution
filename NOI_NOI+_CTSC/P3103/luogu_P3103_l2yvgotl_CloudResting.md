## Solution

全部坐下的时间即为最后坐下的奶牛的时间，我们一头奶牛一头奶牛的算。

对于一头已经计算完坐下时间的牛。当它在收行李时， 前面的牛可能会被它挡住，它给予了前面的牛一个限制。${x_i, y_i}$， 即前面的牛想要到达 $x_i$ 至少需要 $y_i$ 的时间
(**$xi$ 是这头牛的座位** )。

对于一头想要去坐下的牛。编号比它大的牛给予了它诸多限制。那么这头牛到达座位的时间就为 $\max \{y_i + (S_i - x_i)\}(x \le S_i)$。

**证明：** 假设取到 $\max$ 的奶牛为 $j$，当前奶牛为 $i$

1. 若奶牛 $j$ 后面有收东西的奶牛，奶牛 $i$ 一定不会被它们阻挡 (走到那里时，它们已经收完了)。否则奶牛 $j$ 给予的限制就取不到 $\max$ 了，基于后面奶牛计算出的到达时间会更大。

2. 对于奶牛 $j$ 前面的奶牛，也是同理。$i$ 可能被阻挡， 但也一定会被奶牛 $j$ 给予的限制阻挡。

那么，方案就出来了。我们使用一个数据结构，存储所有的 $y - x$。对于奶牛 $i$, 只需要取出 $\max \{y - x\}(x \le S_i) + S_i + T_i$ 即为答案。~~一眼权值线段树，但这是不行的~~。

一只牛对前面的牛的限制是会发生改变的，最初会被这头牛 $i$ 影响的只有座位在它后面的。但随着被它影响的牛越来越多，在它收东西时，后面可能跟着一坨牛。之后的牛会距离 $x_i$ 几个身位就被挡下来， 相应的到达 $x_i$ 的时间 $y_i$ 因距离增加也会增加。所以我们需要**平衡树**，来维护**每个限制能影响到的位置** (刚开始为 $S_i$ )， 维护操作看注释。

## Code

```cpp
#include <bits/stdc++.h>
#define lowbit(x) x & -x
#define cmax(a, b) a = max(a , b)
using namespace std;
using ll = long long;
const int N = 2e5 + 5;
int n, rt;
struct {int s, t;} cow[N];
struct FHQTreap {
    int id;
    struct node {
        int l, r;
        int pri;
        pair<int, int> key;
        //first 为影响得到的位置
        //second 为 y - x
        int siz, tag, val;
    } tr[N];
    int newnode(pair<int, int> x) {
        ++id;
        tr[id].l = tr[id].r = 0;
        tr[id].siz = 1;
        tr[id].key = x, tr[id].tag = 0;
        tr[id].pri = rand();
        tr[id].val = x.second;
        return id;
    }
    void push_down(int u) {
        if(tr[u].tag) {
            if(tr[u].l) {
                tr[tr[u].l].key.first -= tr[u].tag;
                tr[tr[u].l].val += tr[u].tag;
                tr[tr[u].l].key.second += tr[u].tag;
                tr[tr[u].l].tag += tr[u].tag;
            }
            if(tr[u].r) {
                tr[tr[u].r].key.first -= tr[u].tag;
                tr[tr[u].r].val += tr[u].tag;
                tr[tr[u].r].key.second += tr[u].tag;
                tr[tr[u].r].tag += tr[u].tag;
            }
            tr[u].tag = 0;
        }
    }
    void update(int u) {
        tr[u].siz = tr[tr[u].l].siz + tr[tr[u].r].siz + 1;
        tr[u].val = tr[u].key.second;
        if(tr[u].l) cmax(tr[u].val, tr[tr[u].l].val);
        if(tr[u].r) cmax(tr[u].val, tr[tr[u].r].val);
    }
    void split(int u, int k, int&L, int&R) {
        if(u == 0) {L = R = 0; return ;}
        push_down(u);
        if(tr[u].key.first <= k) L = u, split(tr[u].r, k, tr[u].r, R);
        else R = u, split(tr[u].l, k, L, tr[u].l);
        update(u);
    }
    int merge(int L, int R) {
        if(!L || !R) return L | R;
        if(tr[L].pri < tr[R].pri) {
            push_down(L);
            tr[L].r = merge(tr[L].r, R), update(L);
            return L;
        } else {
            push_down(R);
            tr[R].l = merge(L, tr[R].l), update(R);
            return R;
        }
    }
} f;
void solve() {
    cin >> n;
    for(int i = 1, s, t; i <= n; ++i) {
        cin >> s >> t;
        cow[i] = {s, t};
    }
    int ans = 0;
    rt = f.newnode({0, 0});
    for(int i = n; i >= 1; --i) {
        int L, R;
        f.split(rt, cow[i].s, L, R); 
        //把影响到的位置在这头牛座位前面的牛剖下来
        int time = f.tr[L].val + cow[i].s + cow[i].t;
        f.tr[L].key.second++, f.tr[L].val++, f.tr[L].tag++; 
        //对于这些限制来说，在这些奶牛收东西时，多了 i 这头牛等待
        //之后的牛想走到 xi 间隔距离多了 1，需要多花 1 时间
        f.tr[L].key.first--; 
        //为何-1， 是因为这些限制多了 i 这头牛，它们影响的左端点就向前推移一
        cmax(ans, time);
        rt = f.merge(f.merge(L, f.newnode({cow[i].s, time + 1 - cow[i].s})), R);
    }
    cout << ans << "\n";
    return ;
}
int main() {
    srand(time(0));
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    solve();
    return 0;
}
```

时间复杂度 $O(n \log n)$

**注：** 因为是按影响位置分裂的平衡树，可能计算的 $x$ 会大于 $S_i$，但不影响正确性。 因为 $S_i - x$ 为负数， 也就把 $y$ 多出来的走到 $x$ 用的时间抵消了。
