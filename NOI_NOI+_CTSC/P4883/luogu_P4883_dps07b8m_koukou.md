简单题。

第一眼看上去是对于每一个二进制位开一颗平衡树维护答案，区间异或就是区间取反。但是这样常数太大了，会被卡常了，也可能是我太菜了代码实现不好。

你考虑我们用多颗平衡树的原因，显然是这个异或比较麻烦，不能快速算出，但是别的是没有影响的，所以不妨按照前面的想法，但是异或去枚举一下每个二进制位。

随便维护一下，常数会减小很多。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
mt19937 rnd(time(0));
typedef long long ll;
const int N = 1e5 + 5;
int n, q, a[N];
struct Treap
{
    ll sum[N];
    bool rev[N];
    int cnt[N][20];
    int val[N], pri[N], tag[N];
    int root, tot, sz[N], ls[N], rs[N];
    int newnode(int x)
    {
        int rt = ++tot;
        sz[rt] = 1;
        pri[rt] = rnd();
        val[rt] = sum[rt] = x;
        for(int i = 0; i < 20; i++) cnt[rt][i] = (x >> i) & 1;
        return rt;
    }
    void pushup(int rt)
    {
        sz[rt] = sz[ls[rt]] + sz[rs[rt]] + 1;
        sum[rt] = sum[ls[rt]] + sum[rs[rt]] + val[rt];
        for(int i = 0; i < 20; i++) cnt[rt][i] = cnt[ls[rt]][i] + cnt[rs[rt]][i] + ((val[rt] >> i) & 1);
        return;
    }
    void applyrev(int rt)
    {
        if(!rt) return;
        rev[rt] ^= 1;
        swap(ls[rt], rs[rt]);
        return;
    }
    void applyxor(int rt, int x)
    {
        if(!rt) return;
        tag[rt] ^= x;
        val[rt] ^= x;
        ll re = 0;
        for(int i = 0; i < 20; i++)
        {
            if((x >> i) & 1) cnt[rt][i] = sz[rt] - cnt[rt][i];
            re += (ll)cnt[rt][i] << i;
        }
        sum[rt] = re;
        return;
    }
    void pushdown(int rt)
    {
        if(rev[rt])
        {
            if(ls[rt]) applyrev(ls[rt]);
            if(rs[rt]) applyrev(rs[rt]);
            rev[rt] = 0;
        }
        if(tag[rt])
        {
            if(ls[rt]) applyxor(ls[rt], tag[rt]);
            if(rs[rt]) applyxor(rs[rt], tag[rt]);
            tag[rt] = 0;
        }
    }
    int build(int l, int r)
    {
        if(l > r) return 0;
        int mid = (l + r) >> 1;
        int rt = newnode(a[mid]);
        ls[rt] = build(l, mid - 1);
        rs[rt] = build(mid + 1, r);
        pushup(rt);
        return rt;
    }
    int merge(int x, int y)
    {
        if(!x || !y) return x + y;
        if(pri[x] > pri[y])
        {
            pushdown(x);
            rs[x] = merge(rs[x], y);
            pushup(x);
            return x;
        }
        else
        {
            pushdown(y);
            ls[y] = merge(x, ls[y]);
            pushup(y);
            return y;
        }
    }
    void split(int rt, int k, int &x, int &y)
    {
        if(!rt) 
        {
            x = y = 0; 
            return; 
        }
        pushdown(rt);
        if(sz[ls[rt]] >= k)
        {
            y = rt;
            split(ls[rt], k, x, ls[rt]);
        }
        else
        {
            x = rt;
            split(rs[rt], k - sz[ls[rt]] - 1, rs[rt], y);
        }
        pushup(rt);
        return;
    }
    void invert(int pos, int len, int x)
    {
        int a, b, c, d;
        split(root, pos - 1, a, b);
        split(b, len, c, d);
        applyxor(c, x);
        root = merge(merge(a, c), d);
        return;
    }
    void reverse(int pos, int len)
    {
        int a, b, c, d;
        split(root, pos - 1, a, b);
        split(b, len, c, d);
        applyrev(c);
        root = merge(merge(a, c), d);
        return;
    }
    ll getsum(int pos, int len)
    {
        int a, b, c, d;
        split(root, pos - 1, a, b);
        split(b, len, c, d);
        ll ans = sum[c];
        root = merge(merge(a, c), d);
        return ans;
    }
}tr;
int main()
{
    srand(time(0));
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0); 
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
    cin >> n >> q;
    for(int i = 1; i <= n; i++) cin >> a[i];
    tr.root = tr.build(1, n);
    while(q--)
    {
        int op, l, r;
        cin >> op >> l >> r;
        if(op == 1) tr.reverse(l, r - l + 1);
        else if(op == 2)
        {
            int x;
            cin >> x;
            tr.invert(l, r - l + 1, x);
        }
        else cout << tr.getsum(l, r - l + 1) << "\n";
    }
    return 0;
}
```
:::
