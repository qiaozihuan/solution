### [P11219 【MX-S4-T3】「yyOI R2」youyou 的序列 II](https://www.luogu.com.cn/problem/P11219) 题解

首先，如果 $\max{a_i} > w_1$，则 youyou 无论如何都无法染完全部点。

接下来我们分析博弈的部分：

- 因为 $a_i \ge 0$，所以 yy 每次操作都会尽量染 $c_2$ 的长度，否则特地分开多次染肯定不优。

- yy 不能染色到的区间，youyou 至少肯定能一个一个地染完。

- yy 能染色到的最大区间 youyou 如果不能一次染完则无法获胜。
    证明：可以将此区间看成左右两部分。如果 youyou 先染了左边部分，则 yy 可以把左边部分染回来，右边部分同理。

也就是说，**youyou 能获胜当且仅当询问区间 yy 染不了或者该区间内 yy 能染的最大区间 youyou 能一次染完**。

问题在于如何找到 yy 能染色到的最大区间的左右端点 $L, R$。

两端点需要分别满足 $\sum\limits_{i=L}^{L+c_2-1} a_i > w_2$ 和 $\sum\limits_{i=R-c_2+1}^{R} a_i > w_2$。

当我们遇到需要查找一类合法区间或者是利用线段树的性质去找第一个合法点或者最后一个合法点的时候，一般就需要线段树二分来解决这些问题了。此题中因为 $c_2$ 是定值，可以将线段树的节点 $i$ 的权值当作 $\sum\limits_{k = i}^{i+c_2-1} a_k$，这样就将查询转化成了区间最大值，需要找到最左/右侧权值大于 $w_2$ 的点。此时单点修改位置 $x$ 相当于区间修改 $[x-c_2+1, x]$。

最后考虑询问区间 $[x,y]$：

- 如果 $y-x+1<c_2$，那么直接判断该区间权值和是否 $ \le w_2$ 或者 $y-x+1 \le c_1$ 且区间权值和 $\le w_1$。

- 否则找到 $L, R$。若找不到则说明 yy 不能染。否则使 $R \leftarrow R+c_2-1$ 转化到原区间。判断是否 $R-L+1 \le c_1$ 且原区间 $[L, R]$ 权值和 $\le w_1$。

因为同时需要原区间的区间最大值和权值和，所以一共需要维护两个线段树。实现时注意边界。

---

参考代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
constexpr int N = 3e5+5;
#define pll pair<ll, ll>
#define fi first
#define se second

int a[N], pre[N];
int n, q, c1, c2, w1, w2;

struct segtree{
    ll sum[N<<2], mx[N<<2], tag[N<<2];
    #define ls (x<<1)
    #define rs (x<<1|1)
    void pushdown(int x, int l, int r){
        if(!tag[x]) return;
        int mid = (l+r)>>1;
        sum[ls] += tag[x]*(mid-l+1), sum[rs] += tag[x]*(r-mid);
        mx[ls] += tag[x], mx[rs] += tag[x];
        tag[ls] += tag[x], tag[rs] += tag[x];
        tag[x] = 0;
    }
    void pushup(int x){
        sum[x] = sum[ls]+sum[rs];
        mx[x] = max(mx[ls], mx[rs]);
    }
    void build(int x, int l, int r, bool op){
        tag[x] = 0;
        if(l==r && op==0){
            sum[x] = mx[x] = a[l];
            return;
        }
        if(l==r && op==1){
            sum[x] = mx[x] = pre[l+c2-1]-pre[l-1];
            return;
        }
        int mid = (l+r)>>1;
        build(ls, l, mid, op);
        build(rs, mid+1, r, op);
        pushup(x);
    }
    void update(int x, int l, int r, int ql, int qr, ll v){
        if(l>=ql && r<=qr){
            sum[x] += (r-l+1)*v;
            tag[x] += v; mx[x] += v;
            return;
        }
        int mid = (l+r)>>1;
        pushdown(x, l, r);
        if(ql<=mid) update(ls, l, mid, ql, qr, v);
        if(qr>mid) update(rs, mid+1, r, ql, qr, v);
        pushup(x);
    }
    pll querys(int x, int l, int r, int ql, int qr){
        if(l>=ql && r<=qr)
            return {sum[x], mx[x]};
        int mid = (l+r)>>1; pll res = {0, 0};
        pushdown(x, l, r);
        if(ql<=mid){
            pll tmp = querys(ls, l, mid, ql, qr);
            res = {res.fi+tmp.fi, max(res.se, tmp.se)};
        }
        if(qr>mid){
            pll tmp = querys(rs, mid+1, r, ql, qr);
            res = {res.fi+tmp.fi, max(res.se, tmp.se)};
        }
        return res;
    }
    int getl(int x, int l, int r, int ql, int qr, ll k){
        if(l>=ql && r<=qr){
            if(mx[x]<=k) return -1;
            if(l==r) return l;
            int mid = (l+r)>>1;
            pushdown(x, l, r);
            if(mx[ls]>k) return getl(ls, l, mid, ql, qr, k);
            else return getl(rs, mid+1, r, ql, qr, k);
        }
        int mid = (l+r)>>1, res = -1;
        pushdown(x, l, r);
        if(ql<=mid && mx[ls]>k) res = getl(ls, l, mid, ql, qr, k);
        if(qr>mid && res==-1 && mx[rs]>k) res = getl(rs, mid+1, r, ql, qr, k);
        return res;
    }
    int getr(int x, int l, int r, int ql, int qr, ll k){
        if(l>=ql && r<=qr){
            if(mx[x]<=k) return -1;
            if(l==r) return l;
            int mid = (l+r)>>1;
            pushdown(x, l, r);
            if(mx[rs]>k) return getr(rs, mid+1, r, ql, qr, k);
            else return getr(ls, l, mid, ql, qr, k);
        }
        int mid = (l+r)>>1, res = -1;
        pushdown(x, l, r);
        if(qr>mid && mx[rs]>k) res = getr(rs, mid+1, r, ql, qr, k);
        if(ql<=mid && res==-1 && mx[ls]>k) res = getr(ls, l, mid, ql, qr, k);
        return res;
    }
}tr, extr;

int main(){
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    cin>>n>>q>>c1>>c2>>w1>>w2;
    for(int i=1; i<=n; i++){
        cin>>a[i];
        pre[i] = pre[i-1]+a[i];
    }
    int m = max(n-c2+1, n);
    tr.build(1, 1, n, 0);
    extr.build(1, 1, m, 1);
    while(q--){
        int op, x, y; cin>>op>>x>>y;
        if(op==1){
            tr.update(1, 1, n, x, x, y);
            extr.update(1, 1, m, max(1, x-c2+1), min(x, m), y);
        } else{
            pll res = tr.querys(1, 1, n, x, y);
            if(res.se > w1){
                cout<<"tetris\n";
                continue;
            }
            if(y-x+1 < c2){
                if((res.fi<=w2) || (y-x+1<=c1 && res.fi<=w1)){
                    cout<<"cont\n";
                    // 如果 yy 不能染，那么 youyou 一定可以一个一个染
                    // 或者 youyou 能一次染完，否则相当于两边 yy 必有一边可染
                } else{
                    cout<<"tetris\n";
                }
                continue;
            }
            int L = extr.getl(1, 1, m, x, y-c2+1, w2), R = extr.getr(1, 1, m, x, y-c2+1, w2);
            if(L==-1 || R==-1){
                cout<<"cont\n";
            } else if(R+c2-1-L+1<=c1 && tr.querys(1, 1, n, L, R+c2-1).fi<=w1){
                cout<<"cont\n";
            } else{
                cout<<"tetris\n";
            }
        }
    }
    return 0;
}
```
