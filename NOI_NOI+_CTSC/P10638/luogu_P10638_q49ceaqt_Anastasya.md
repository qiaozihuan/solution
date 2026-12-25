应该是比模板题简单的吉司机。

这道题的几个操作给的莫名其妙。操作 $1$ 的赋值其实可以看成是将区间内的数**加上一个极小数**再**对 $c$ 取 $\max$**。而操作 $2$ 则是先将区间内元素**加 $c$ 再对 $0$ 取 $\max$**。这些操作都是吉司机的板子操作。

而操作 $3$ 则是吉司机处理区间最值思维的一个简单应用。要你求出区间内值为 $0$ 的点的个数。我们考虑面对区间加和区间取 $\max$ 的时候，吉司机会维护什么信息。显然是区间**最小**和**次小**以及区间**最小的个数**。

于是思考怎么用这些信息拼出答案来。借用吉司机的思想分类讨论一下：

- 如果区间最小都 $> 0$，那么这个区间内**不可能有点的值为 $0$**，直接返回 $0$。
- 如果区间最小 $\le 0$，但区间次小 $>0$，由于 $a_i$ 始终非负，那么这个区间内有多少个最小值就有多少个 $0$。因此直接返回**区间最小的个数**。
- 否则，继续递归。

于是这道题就做完了。
```cpp
#include<bits/stdc++.h>
#define LoveCyrene ios :: sync_with_stdio(false), cin.tie(nullptr), cout.tie(nullptr)
#define int long long int
using namespace std;
constexpr int N = 3e5 + 8197;
constexpr int INF = 4e18;

struct SEGBEAT{
    int len[N << 2];
    int mn[N << 2], mnlen[N << 2], mnadd[N << 2];
    int se[N << 2], selen[N << 2], seadd[N << 2];

    void pushup(int x){
        int l = x << 1, r = x << 1 | 1;
        len[x] = len[l] + len[r];
        
        if(mn[l] == mn[r]){
            mn[x] = mn[l];
            mnlen[x] = mnlen[l] + mnlen[r];
        	
			if(se[l] < se[r]) se[x] = se[l], selen[x] = selen[l];
            else if(se[l] > se[r]) se[x] = se[r], selen[x] = selen[r];
            else se[x] = se[l], selen[x] = selen[l] + selen[r];
        }
		else if(mn[l] < mn[r]){
            mn[x] = mn[l]; mnlen[x] = mnlen[l];
            
			if(se[l] < mn[r]) se[x] = se[l], selen[x] = selen[l];
            else if(se[l] > mn[r]) se[x] = mn[r], selen[x] = mnlen[r];
            else se[x] = mn[r], selen[x] = selen[l] + mnlen[r];
        }
		else{
            mn[x] = mn[r]; mnlen[x] = mnlen[r];
            
			if(se[r] < mn[l]) se[x] = se[r], selen[x] = selen[r];
            else if(se[r] > mn[l]) se[x] = mn[l], selen[x] = mnlen[l];
            else se[x] = mn[l], selen[x] = selen[r] + mnlen[l];
        }
    }

    void applyadd(int x, int xmn, int xse){
        mn[x] += xmn;
        se[x] += xse;
        mnadd[x] += xmn;
        seadd[x] += xse;
    }

    void pushdown(int x){
        int l = x << 1, r = x << 1 | 1;
        int mln = min(mn[l], mn[r]);
        applyadd(l, mn[l] == mln ? mnadd[x] : seadd[x], seadd[x]);
        applyadd(r, mn[r] == mln ? mnadd[x] : seadd[x], seadd[x]);
        mnadd[x] = seadd[x] = 0;
    }

    void build(int x, int l, int r, const vector<int> &a){
        if(l == r){
            mn[x] = a[r];
            len[x] = mnlen[x] = 1;
            se[x] = INF;
            return;
        }
        int mid = (l + r) >> 1;
        build(x << 1, l, mid, a);
        build(x << 1 | 1, mid + 1, r, a);
        pushup(x);
    }

    void modiadd(int x, int l, int r, int ql, int qr, int v){
        if(l > r || ql > r || qr < l) return;
        if(ql <= l && r <= qr) { applyadd(x, v, v); return; }
        pushdown(x);
        int mid = (l + r) >> 1;
        modiadd(x << 1, l, mid, ql, qr, v);
        modiadd(x << 1 | 1, mid + 1, r, ql, qr, v);
        pushup(x);
    }

    void modimax(int x, int l, int r, int ql, int qr, int v){
        if(l > r || ql > r || qr < l || mn[x] > v) return;
        if(ql <= l && r <= qr && se[x] > v) { applyadd(x, v - mn[x], 0); return; }
        pushdown(x);
        int mid = (l + r) >> 1;
        modimax(x << 1, l, mid, ql, qr, v);
        modimax(x << 1 | 1, mid + 1, r, ql, qr, v);
        pushup(x);
    }

    int q0(int x, int l, int r, int ql, int qr){
        if(l > r || ql > r || qr < l || mn[x] > 0) return 0;
        if(ql <= l && r <= qr && se[x] >= 0) return mnlen[x];
        pushdown(x);
        int mid = (l + r) >> 1;
        return q0(x << 1, l, mid, ql, qr) + q0(x << 1 | 1, mid + 1, r, ql, qr);
    }

    void opt1(int n, int l, int r, int c) { modiadd(1, 1, n, l, r, -1e12), modimax(1, 1, n, l, r, c); }

    void opt2(int n, int l, int r, int c) { modiadd(1, 1, n, l, r, c), modimax(1, 1, n, l, r, 0); }

    int opt3(int n, int l, int r){ return q0(1, 1, n, l, r); }
} segbeat;

signed main(){
    LoveCyrene;
    int n, m; cin >> n >> m;
    vector<int> a(n + 1);
    for (int i = 1; i <= n; ++i) cin >> a[i];
    segbeat.build(1, 1, n, a);
    for (int o, l, r, c; m; --m){
        cin >> o >> l >> r;
        if (o == 1) cin >> c, segbeat.opt1(n, l, r, c);
        else if (o == 2) cin >> c, segbeat.opt2(n, l, r, c);
        else cout << segbeat.opt3(n, l, r) << '\n';
    }
    return 0;
}
```
