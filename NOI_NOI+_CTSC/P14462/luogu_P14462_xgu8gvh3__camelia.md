与 [@xxr___](https://www.luogu.com.cn/user/929151) 学长的思路大体相同。

类似构造的思路，小区间分讨，大区间找性质。

- 对于 $len = r - l + 1 = 1$ 的区间，显然是无解的。

- 对于 $len = 2$ 的区间，我们分几种情况考虑：

1. 两个值都是 $1$ 可以一次操作完成，移到第 $n + 1$ 个桶里。

2. 一个 $1$ 一个 $2$ 显然无解。

3. 对于更一般的情况，可以先将这个区间内的两个位置各取出 $1$ 移到一个空位置，转化为 $len \ge 3$ 的一般情况。

- 对于 $len \ge 3$ 的一般情况，单独分讨一下全是 $1$ 的情况后，有一个较为显然的贪心是移动到区间 $[l,r]$ 中泡面个数最多的位置，但是这样不一定对，易举出反例可能会有奇偶性的问题导致无法移动，所以还需要取区间内的**严格次大值**进行尝试。

这样我们知道应该把泡面最后移到哪个桶里了，有两种策略：

可以每次选目标桶以外的最大的两个桶来移动，这样如果所有被操作的桶的和是偶数可以达成目标，步数为总和的一半，否则我们可以将目标桶中的一个和操作桶中的一个移动到一个空桶里，达到总和增加 $ 1 $ 的效果，所以总的步数是 $ \lfloor \frac {(\Sigma a_i) + 1} {2} \rfloor + (\Sigma a_i \mod 2) $。

另一种是尽量让操作桶里最大的往后和其他操作桶匹配移动，这样是 $ \max a_i $ 步。

所有情况取 $\min$。

code：

（感觉我的码风非常好啊。）

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5e5 + 5;
const int mod = 998244353;
const int inf = 4e18;

int n,q;
int a[N];
int sum[N];
struct node {
    int mx,se,mx_id,se_id;
    node(){
        mx = se = mx_id = se_id = 0;
    }
};
node merge(node a,node b){
    node c;
    if(a.mx > b.mx){
        c.mx = a.mx;
        c.mx_id = a.mx_id;
        c.se = max(a.se,b.mx);
        c.se_id = (a.se > b.mx) ? a.se_id : b.mx_id;
        return c;
    }
    else if(a.mx < b.mx){
        c.mx = b.mx;
        c.mx_id = b.mx_id;
        c.se = max(a.mx,b.se);
        c.se_id = (a.mx > b.se) ? a.mx_id : b.se_id;
        return c;
    }
    else{
        c.mx = a.mx;
        c.mx_id = a.mx_id;
        c.se = max(a.se,b.se);
        c.se_id = (a.se > b.se) ? a.se_id : b.se_id;
        return c;
    }
}
struct seg {
    int n;
    vector<node> t;
    seg(int _n){
        n = _n;
        t.assign(n << 2,node());
    }
    #define ls p << 1
    #define rs p << 1 | 1
    #define lson ls,l,mid
    #define rson rs,mid + 1,r
    #define mid ((l + r) >> 1)
    void build(int p,int l,int r){
        if(l == r){
            t[p].mx = a[l];
            t[p].mx_id = l;
            return;
        }
        build(lson);
        build(rson);
        t[p] = merge(t[ls],t[rs]);
    }
    node query(int p,int l,int r,int ll,int rr){
        if(ll <= l && r <= rr) return t[p];
        if(rr <= mid) return query(lson,ll,rr);
        if(ll > mid) return query(rson,ll,rr);
        return merge(query(lson,ll,rr),query(rson,ll,rr));
    }
    node query(int l,int r){
        if(l > r) return node();
        return query(1,1,n,l,r);
    }
};

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T;
    cin >> T;
    while(T--){
        cin >> n >> q;
        for(int i = 1; i <= n; i++){
            cin >> a[i];
            sum[i] = sum[i - 1] + a[i];
        }
        seg t(n);
        t.build(1,1,n);
        auto get = [&](int x,int s) -> int {
            return max(x,(x + s + 1) / 2 + ((s + x) & 1));
        };
        while(q--){
            int l,r;
            int ans = inf;
            cin >> l >> r;
            if(r - l + 1 >= 3){
                auto [mx,se,mx_id,se_id] = t.query(l,r);
                if(mx <= 1){
                    cout << (r - l + 1) / 2 << '\n';
                    continue;
                }
                else{
                    int pre_mx = t.query(l,mx_id - 1).mx;
                    int suf_mx = t.query(mx_id + 1,r).mx;
                    int oth_mx = max(pre_mx,suf_mx);
                    ans = min(ans,get(oth_mx,sum[r] - sum[l - 1] - mx - oth_mx));
                    if(se_id){
                        ans = min(ans,get(mx,sum[r] - sum[l - 1] - mx - se));
                    }
                }
                cout << ans << '\n';
            }
            else if(r - l + 1 == 1) cout << 0 << '\n';
            else{
                int x = a[l],y = a[r],step = 0;
                if(x > y) swap(x,y);
                if(x == 1 && y == 1){
                    cout << 1 << '\n';
                    continue;
                }
                if(x == 1 && y == 2){
                    cout << -1 << '\n';
                    continue;
                }
                if(x == 1){
                    ++x;
                    --y;
                    ++step;
                }
                int z = 2;
                --x;
                --y;
                ++step;
                ans = min({ans,get(max(x,y),min(x,y)),
                               get(max(x,z),min(x,z)),get(max(y,z),min(y,z))});
                cout << ans + step << '\n';
            }
        }
    }
    return 0;
}

```
