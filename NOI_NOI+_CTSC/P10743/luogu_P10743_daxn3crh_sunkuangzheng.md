$\textbf{P10743}$

> - 定义一个序列是好的，当且仅当可以把每个元素划分至 $A,B$ 中的某一个集合，使得 $\operatorname{AND}_{x \in A} = \operatorname{OR}_{x \in B}$ 且 $A,B$ 均非空。
> - 给定序列 $a$，$q$ 次询问 $a[l_i,r_i]$ 是否是好的。
> - $1 \le n,q \le 10^5,0 \le a_i < 2^{30}$。

考虑每一个二进制位，如果 $\operatorname{AND} = \operatorname{OR} = 0$ 则要求 $B$ 集合包含所有该位是 $0$ 的元素，否则要求 $A$ 集合包含所有该位是 $1$ 的元素。

将所有元素排序后，从高到低考虑每一个二进制位带来的限制。不难发现，一个合法的划分总满足 $B$ 集合是一段前缀，$A$ 集合是一段后缀。

注意到序列的前后缀 $\operatorname{AND},\operatorname{OR}$ 都只有 $\mathcal O(\log V)$ 个，因此每次询问我们只需要找到这些区间然后暴力判断判断值相等的区间是否有交集。寻找区间时，我们对每个二进制上是 $0,1$ 的分别开一个 st 表，想要从当前的前缀 $\operatorname{OR}$ 推到下一个时，只需要当前前缀 $\operatorname{OR}$ 没有的位上 $1$ 的 st 表里找最小值即可。

时间复杂度 $\mathcal O(n \log V \log n + q\log^2 V)$。

实现时注意对相同元素的处理。

```cpp
/**
 *    author: sunkuangzheng
 *    created: 11.07.2024 08:09:44
**/
#include<bits/stdc++.h>
#ifdef DEBUG_LOCAL
#include <mydebug/debug.h>
#endif
using ll = long long;
const int N = 5e5+5,oi = 0,ai = (1ll << 31) - 1;
using namespace std;
int T,n,tot,q,a[N],b[N],l,r,rt[N],vl[N],tm_[N]; 
struct tr{int l,r,o,a;}t[N*40];
using pi = pair<int,int>; vector<pi> c;
template <class S,S (*op)(S,S)> struct rmq{
    private:
        vector<vector<S>> st; int n,lg;
    public:
        rmq() : rmq(0){}
        rmq(int _n){
            n = _n,lg = __lg(n),st.resize(lg + 1,vector<S>(n + 1));
        }void init(vector<S> a){
            for(int i = 1;i <= n;i ++) st[0][i] = a[i];
            for(int j = 1;j <= lg;j ++) for(int i = 1;i + (1 << j) - 1 <= n;i ++)
                st[j][i] = op(st[j-1][i],st[j-1][i+(1<<j-1)]);
        }void init(S *a){
            vector<S> tmp(n + 1);
            for(int i = 1;i <= n;i ++) tmp[i] = a[i];
            init(tmp);
        }S qry(int l,int r){
            int k = __lg(r - l + 1);
            return op(st[k][l],st[k][r-(1<<k)+1]);
        }
}; 
using rn = rmq<int,[](int x,int y){return min(x,y);}>;
using rx = rmq<int,[](int x,int y){return max(x,y);}>;
int main(){
    ios::sync_with_stdio(0),cin.tie(0);
    cin >> n >> q;
    for(int i = 1;i <= n;i ++) cin >> a[i],c.emplace_back(a[i],i);
    sort(c.begin(),c.end());
    t[0].o = oi,t[0].a = ai;
    for(int i = 1;i <= n;i ++) b[i] = lower_bound(c.begin(),c.end(),pi{a[i],i}) - c.begin() + 1,
        vl[b[i]] = a[i];
    rn mn(n),Mn[32];
    rx mx(n),Mx[32];
    mn.init(b),mx.init(b);
    for(int i = 0;i <= 30;i ++){
        Mn[i] = rn(n),Mx[i] = rx(n);
        for(int j = 1;j <= n;j ++) tm_[j] = (a[j] >> i & 1 ? b[j] : ai);
        Mn[i].init(tm_);
        for(int j = 1;j <= n;j ++) tm_[j] = (a[j] >> i & 1 ? oi : b[j]);
        Mx[i].init(tm_);
    }while(q --){
        cin >> l >> r;
        int ql = mn.qry(l,r),qr = mx.qry(l,r); 
        map<int,vector<pi>> mp;
        int la = vl[ql],lt = ql;
        for(int i = 1;i <= 30;i ++){
            int mn = qr + 1;
            for(int j = 0;j <= 30;j ++) if(!((la >> j) & 1)) mn = min(mn,Mn[j].qry(l,r));
            mp[la].emplace_back(lt,mn),lt = mn,la |= vl[lt];
            if(lt == qr + 1) break;
        }la = vl[qr],lt = qr + 1;
        for(int i = 1;i <= 30;i ++){
            int mn = ql - 1;
            for(int j = 0;j <= 30;j ++) if((la >> j & 1)) mn = max(mn,Mx[j].qry(l,r));
            mp[la].emplace_back(mn + 1,lt),lt = mn + 1,la &= vl[lt - 1];
            if(lt == ql) break;
        }int fg = 0;
        for(auto [x,y] : mp)
            if(y.size() == 2){
                auto [l1,r1] = y[0]; auto [l2,r2] = y[1];
                if(max(l1 + 1,l2) < min(r1 + 1,r2)){fg = 1,cout << "YES\n"; break;}
            }
        if(!fg) cout << "NO\n";
    }
}
```
