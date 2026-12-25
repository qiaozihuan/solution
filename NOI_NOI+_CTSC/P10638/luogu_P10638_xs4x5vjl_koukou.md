注意到操作 $1$ 中的 $c\ge0$，所以我们不必真的去区间赋值，不妨将区间对 $0$ 取 $\min$，再对 $c$ 取 $\max$，这显然是与直接区间赋值等价的。

接着考虑操作 $2$ 的本质，你发现人类都是先加再跟 $0$ 取 $\max$，于是改成区间加 $c$，再跟 $0$ 取 $\max$。

那么这两个操作都可以通过吉司机线段树实现。

还有一个查询操作，题目给了一个很有用的条件就是保证了在任意时刻都有 $a_i\ge0$，又因为吉司机线段树维护了区间最小值和最小值的个数，这启示我们，如果区间最小值为 $0$，直接返回 $cnt$，否则该区间答案为 $0$ 即可。

代码很长折叠了一下。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll inf = 1e18;
const int N = 3e5 + 5;
int n, q, a[N];
struct Seg
{
    ll sum[N << 2], add[N << 2];
    int cnt_max[N << 2], cnt_min[N << 2];
    ll max1[N << 2], max2[N << 2], min1[N << 2], min2[N << 2];
    void pushup(int rt)
    {
        int ls = rt << 1, rs = rt << 1 | 1;
        sum[rt] = sum[ls] + sum[rs];
        if(max1[ls] > max1[rs])
        {
            max1[rt] = max1[ls];
            cnt_max[rt] = cnt_max[ls];
            max2[rt] = max(max2[ls], max1[rs]);
        }
        else if(max1[ls] < max1[rs])
        {
            max1[rt] = max1[rs];
            cnt_max[rt] = cnt_max[rs];
            max2[rt] = max(max1[ls], max2[rs]);
        }
        else
        {
            max1[rt] = max1[ls];
            max2[rt] = max(max2[ls], max2[rs]);
            cnt_max[rt] = cnt_max[ls] + cnt_max[rs];
        }
        if(min1[ls] < min1[rs])
        {
            min1[rt] = min1[ls];
            cnt_min[rt] = cnt_min[ls];
            min2[rt] = min(min2[ls], min1[rs]);
        }
        else if(min1[ls] > min1[rs])
        {
            min1[rt] = min1[rs];
            cnt_min[rt] = cnt_min[rs];
            min2[rt] = min(min1[ls], min2[rs]);
        }
        else
        {
            min1[rt] = min1[ls];
            min2[rt] = min(min2[ls], min2[rs]);
            cnt_min[rt] = cnt_min[ls] + cnt_min[rs];
        }
        return;
    }
    void apply_add(int rt, int len, ll val)
    {
        sum[rt] += val * len, max1[rt] += val;
        if(max2[rt] != -inf) max2[rt] += val;
        min1[rt] += val;
        if(min2[rt] != inf) min2[rt] += val;
        add[rt] += val;
        return;
    }
    void apply_max(int rt, int len, ll val)
    {
        if(min1[rt] >= val) return;    
        sum[rt] += (val - min1[rt]) * cnt_min[rt];    
        if(max1[rt] == min1[rt]) max1[rt] = val;
        else if(max2[rt] == min1[rt]) max2[rt] = val;
        min1[rt] = val;
        return;
    }    
    void apply_min(int rt, int len, ll val)
    {
        if(max1[rt] <= val) return;    
        sum[rt] += (val - max1[rt]) * cnt_max[rt];    
        if(min1[rt] == max1[rt]) min1[rt] = val;
        else if(min2[rt] == max1[rt]) min2[rt] = val;
        max1[rt] = val;
        return;
    }
    void pushdown(int rt, int l, int r)
    {
        int ls = rt << 1, rs = rt << 1 | 1, mid = l + r >> 1;
        if(add[rt])
        {
            apply_add(ls, mid - l + 1, add[rt]);
            apply_add(rs, r - mid, add[rt]);
            add[rt] = 0;
        }
        apply_max(ls, mid - l + 1, min1[rt]);
        apply_max(rs, r - mid, min1[rt]);
        apply_min(ls, mid - l + 1, max1[rt]);
        apply_min(rs, r - mid, max1[rt]);
        return;
    }
    void build(int rt, int l, int r)
    {
        add[rt] = 0;
        if(l == r)
        {
            sum[rt] = max1[rt] = min1[rt] = a[l];
            max2[rt] = -inf;
            min2[rt] = inf;
            cnt_max[rt] = cnt_min[rt] = 1;
            return;
        }
        int mid = l + r >> 1;
        build(rt << 1, l, mid);
        build(rt << 1 | 1, mid + 1, r);
        pushup(rt);
        return;
    }
    void update_add(int rt, int l, int r, int ql, int qr, ll val)
    {
        if(ql <= l && r <= qr)
        {
            apply_add(rt, r - l + 1, val);
            return;
        }
        pushdown(rt, l, r);
        int mid = l + r >> 1;
        if(ql <= mid) update_add(rt << 1, l, mid, ql, qr, val);
        if(qr > mid)  update_add(rt << 1 | 1, mid + 1, r, ql, qr, val);
        pushup(rt);
        return;
    }
    void update_max(int rt, int l, int r, int ql, int qr, ll val)
    {
        if(min1[rt] >= val) return;
        if(ql <= l && r <= qr && min2[rt] > val)
        {
            apply_max(rt, r - l + 1, val);
            return;
        }
        pushdown(rt, l, r);
        int mid = l + r >> 1;
        if(ql <= mid) update_max(rt << 1, l, mid, ql, qr, val);
        if(qr > mid)  update_max(rt << 1 | 1, mid + 1, r, ql, qr, val);
        pushup(rt);
        return;
    }
    void update_min(int rt, int l, int r, int ql, int qr, ll val)
    {
        if(max1[rt] <= val) return;
        if(ql <= l && r <= qr && max2[rt] < val)
        {
            apply_min(rt, r - l + 1, val);
            return;
        }
        pushdown(rt, l, r);
        int mid = l + r >> 1;
        if(ql <= mid) update_min(rt << 1, l, mid, ql, qr, val);
        if(qr > mid)  update_min(rt << 1 | 1, mid + 1, r, ql, qr, val);
        pushup(rt);
        return;
    }
    ll query(int rt, int l, int r, int ql, int qr)
    {
        if(ql <= l && r <= qr) return (min1[rt] == 0) * cnt_min[rt];
        pushdown(rt, l, r);
        int mid = l + r >> 1;
        ll res = 0;
        if(ql <= mid) res +=query(rt << 1, l, mid, ql, qr);
        if(qr > mid)  res += query(rt << 1 | 1, mid + 1, r, ql, qr);
        return res;
    }
}tr;
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
    cin >> n >> q;
    for(int i = 1; i <= n; i++) cin >> a[i];
    tr.build(1, 1, n);
    while(q--)
    {
        int op;
        cin >> op;
        if(op == 1)
        {
            ll val;
            int l, r;
            cin >> l >> r >> val;
            tr.update_min(1, 1, n, l, r, 0);
            tr.update_max(1, 1, n, l, r, val);
        }
        else if(op == 2)
        {
            ll val;
            int l, r;
            cin >> l >> r >> val;
            tr.update_add(1, 1, n, l, r, val);
            tr.update_max(1, 1, n, l, r, 0);
        }
        else
        {
            int l, r;
            cin >> l >> r;
            cout << tr.query(1, 1, n, l, r) << "\n";
        }
    }
    return 0;
}
```
:::
