## 思路

怎么说这道题还是有点意思的。

先去掉多组询问，考虑最朴素的做法。我们可以 dp，设 $f(i,P)$ 表示考虑到第 $i$ 个集合，选出的数的 $m$ 的乘积 $\leq P$ 的最大 $s$ 之和。那么这样转移时间复杂度是 $O(nv)$ 的，难以接受。

考虑我们不需要知道具体的 $P$ 是什么，只需要知道还可以乘上多大的 $m$，换句话说就是 $\lfloor\frac{v}{P}\rfloor$，又因为经典的整除分块的结论，$\lfloor\frac{v}{P}\rfloor$ 只有 $O(\sqrt{v})$ 个，因此可以优化到 $O(n\sqrt{v})$。

加上询问怎么做呢？我们不妨离线下来分治，对于经过中点 $\text{mid}$ 的询问，我们将他拆成左半部分和右半部分区间，然后简单 $O(\sqrt{v})$ 合并即可。时间复杂度大概是 $O(n\log n\sqrt{v})$，可能需要精细实现。

## 代码

```cpp
#include <bits/stdc++.h>
using std::cin;

namespace solution {
    const int N = 2e5 + 5;
    int n, q, V, num_mp[N], answer[N], fL[N][655], fR[N][655];
    struct card {
        int s, m;
        card(int _s = 0, int _m = 0) : s(_s), m(_m) {}
    };
    struct query {
        int l, r, id;
        query(int _l = 0, int _r = 0, int _id = 0) : l(_l), r(_r), id(_id) {}
    };
    std::basic_string<card> a[N];
    std::basic_string<int> num;
    void chkmax(int& x, int y){ x = std::max(x, y); }
    void cdq(const std::basic_string<query>& q, int l, int r){
        if(q.empty()) return;
        if(l == r){
            int mx = 0;
            for(auto [s, m] : a[l]) if(m <= V) chkmax(mx, s);
            for(auto [l, r, id] : q) answer[id] = mx;
            return;
        }
        int mid = (l + r) >> 1;
        std::basic_string<query> ql, qr, qmid;
        for(auto [l, r, id] : q) (r <= mid ? ql : (l > mid ? qr : qmid)) += query(l, r, id);
        cdq(ql, l, mid), cdq(qr, mid + 1, r);
        auto dp = [&](int beg, int stp, int len, int f[][655]){
            std::fill(f[0], f[0] + num.size(), 0);
            for(auto [s, m] : a[beg]) if(m <= V) chkmax(f[0][num_mp[V / m]], s);
            for(std::size_t i=1;i<num.size();i++) chkmax(f[0][i], f[0][i - 1]);
            for(int i=1,cur=beg+stp;i<len;i++,cur+=stp){
                for(std::size_t j=0;j<num.size();j++) f[i][j] = f[i - 1][j];
                for(auto [s, m] : a[cur]){
                    for(std::size_t j=0;j<num.size()&&num[j]>=m;j++){
                        chkmax(f[i][num_mp[num[j] / m]], f[i - 1][j] + s);
                    }
                }
                for(std::size_t j=1;j<num.size();j++) chkmax(f[i][j], f[i][j - 1]);
            }
        };
        dp(mid, -1, mid - l + 1, fL), dp(mid + 1, 1, r - mid, fR);
        for(auto [l, r, id] : qmid){
            for(std::size_t j=0;j<num.size();j++){
                chkmax(answer[id], fL[mid - l][j] + fR[r - mid - 1][num_mp[V / num[j]]]);
            }
        }
    }
    void solve(){
        cin >> n >> V;
        for(int i=1,len;i<=n;i++){
            cin >> len, a[i].resize(len);
            for(int j=0;j<len;j++) cin >> a[i][j].s >> a[i][j].m;
        }
        for(int l=1,r;l<=V;l=r+1){
            r = V / (V / l), num += V / l;
            num_mp[V / l] = num.size() - 1;
        }
        std::basic_string<query> qry; cin >> q;
        for(int i=1,l,r;i<=q;i++) cin >> l >> r, qry += query(l, r, i);
        cdq(qry, 1, n);
        for(int i=1;i<=q;i++) std::cout << answer[i] << '\n';
    }
}

signed main(){
    std::ios::sync_with_stdio(false), cin.tie(nullptr);
    solution::solve();
    return 0;
}

// [P9818.cpp] Think twice, code once.
// Written by xiezheyuan
```
