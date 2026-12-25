### solution
容易（并非）发现，进行一次女装后将区间翻转过来，等价于将前 $p$ 个数移到末尾，相当于把区间放在一个环上转动，所以女装一次和女装无数次是没有区别的。

然后我们考虑用线段树维护区间最长颜色块长度 $ma$，左、右端点颜色块长度 $lm$ 和 $rm$。再维护左、右端点颜色 $lc$ 和 $rc$，区间颜色是否相同 $fc$ 这些信息，来辅助维护长度信息。

在询问时，我们尝试把前缀和后缀拼起来，注意答案不能超过区间长度。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long 
#define ls (p << 1)
#define rs (ls | 1)

using namespace std;

const int N = 2e5 + 10;
int n, m, a[N], tag[N << 2];
struct node {
    int lm, rm, ma;
    int lc, rc, fc;
	node(int lc_ = 0, int rc_ = 0, int fc_ = 0, 
         int lm_ = 0, int rm_ = 0, int ma_ = 0){
	    lm = lm_, rm = rm_, ma = ma_;
        lc = lc_, rc = rc_, fc = fc_;
	}
    friend node operator +(const node &x, const node &y) {
        node res(x.lc, y.rc, x.fc * y.fc, x.lm, y.rm);
        if(x.fc && x.lc == y.lc) res.lm += y.lm; 
        if(y.fc && x.rc == y.rc) res.rm += x.rm;
        if(x.rc == y.lc) res.ma = x.rm + y.lm;
        res.ma = max({res.ma, x.ma, y.ma});
        if(x.rc != y.lc) res.fc = 0; 
        return res;
    } // 合并区间信息
} tr[N << 2];

void push_down(int p, int l, int r) {
    if(!tag[p]) return;
    int mid = l + r >> 1;
    int lz = mid - l + 1;
    int rz = r - mid, t = tag[p];
    tr[ls] = node(t, t, 1, lz, lz, lz);
    tr[rs] = node(t, t, 1, rz, rz, rz);
    tag[ls] = tag[rs] = t; tag[p] = 0;
}

void build(int p, int l, int r) {
    if(l == r) {
        tr[p] = node(a[l], a[l], 1, 1, 1, 1);
        return;
    } int mid = l + r >> 1;
    build(ls, l, mid);
    build(rs, mid + 1, r);
    tr[p] = tr[ls] + tr[rs];
}

void update(int p, int l, int r, int ml, int mr, int k) {
    if(l > mr || ml > r) return;
    if(ml <= l && r <= mr) {
        int siz = r - l + 1;
        tr[p] = node(k, k, 1, siz, siz, siz);
        return (void)(tag[p] = k);
    } push_down(p, l, r);
    int mid = l + r >> 1;
    update(ls, l, mid, ml, mr, k);
    update(rs, mid + 1, r, ml, mr, k);
    tr[p] = tr[ls] + tr[rs];
}

node query(int p, int l, int r, int ml, int mr) {
    if(ml <= l && r <= mr) return tr[p];
    push_down(p, l, r); int mid = l + r >> 1;
    if(mr <= mid) return query(ls, l, mid, ml, mr);
    if(mid < ml) return query(rs, mid + 1, r, ml, mr);
    return query(ls, l, mid, ml, mr) + query(rs, mid + 1, r, ml, mr);
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    for(int i = 1; i <= n; i++) cin >> a[i];
    build(1, 1, n);
    int l, r, k;
    while(m--) {
        char opt;
        cin >> opt >> l >> r >> k;
        if(opt == 'Q') {
            node sum = query(1, 1, n, l, r); int ans = 0;
            if(k && sum.lc == sum.rc) ans = sum.lm + sum.rm; // 尝试女装
            cout << min(max(ans, sum.ma), r - l + 1) << '\n'; // 注意和区间长度取 min
        } else update(1, 1, n, l, r, k);  
    }
}
```
