很好的思维题。

被我校某 ad-hoc 大神秒杀了，吓哭。

---

做法没用笛卡尔树，写的尽量详细一点。

**step 1** 有且仅有一种合法重排 $l,r$ 的方式，使之合法。

这个必须要看出来，可以通过手玩样例/观察性质发现。

假设我们已经重排好了 $l,r$，我们该如何计算答案？

**step 2** 考虑对于 $[1,n]$，数字 $1$ 的位置 $p$ 肯定满足 $l_p = 0,r_p = n + 1$。并且这个 $p$ 左边的 $l,r \le p$，右边的 $l,r \ge p$（这只是一个很松的限制，但足以说明 $p$ 把两边割裂开来了）

则我们需要在 $[2,n]$ 中找出 $p - 1$ 个数放到左边，贡献是 $\binom{n - 1}{p - 1}$。

然后往左右两边分治下去计算，把贡献乘起来。每次可以用 `map` 找出 $p$。

如何重排 $l,r$ ？这里给出一种做法：

**step 3** 考虑从左往右，维护一个单调递增的单调栈，则每次加入 $i$，弹栈次数为 $t_{r_i}$。并且弹出的这些下标的 $r = i$。$t$ 是一个桶。

这样直接模拟就重排好了 $l,r$！所以我们做完了。

这题似乎还有一个性质：$l,r$ 知道一个就够了，我们仍然可以用上面的做法去做（找最小值那一步，就是找到最靠右的 $l_p= 0$），但我不太会证。

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;

const int N = 1e6 + 10,mod = 998244353;

int l[N],r[N],tl[N],tr[N];
int s[N],tp,n,fac[N],invfac[N];
map <pii,int> mp;

int fpow(int x_,int y_){
    int ret_ = 1;
    while(y_){
        if(y_ & 1) ret_ = ret_ * x_ % mod;
        x_ = x_ * x_ % mod;y_ >>= 1;
    }return ret_;
}

void init(){
    fac[0] = invfac[0] = 1;
    for(int i = 1;i <= n;i ++) fac[i] = fac[i - 1] * i % mod,invfac[i] = fpow(fac[i],mod - 2);  
}

int C(int x,int y){
    if(x < y) return 0;
    else return fac[x] * invfac[x - y] % mod * invfac[y] % mod;
}

int ans = 1;

void solve(int l,int r){
    if(l >= r) return;
    int pos = mp[{l - 1,r + 1}];
    ans = ans * C(r - l,pos - l) % mod;
    solve(l,pos - 1);solve(pos + 1,r);
}

signed main(){
    ios::sync_with_stdio(0); 
    cin.tie(0);
    cin >> n;init();
    for(int i = 1;i <= n;i ++){
        cin >> l[i];tl[l[i]] ++;
    }
    for(int i = 1;i <= n;i ++){
        cin >> r[i];tr[r[i]] ++;
    }
    tp = 0;
    for(int i = 1;i <= n + 1;i ++){
        while(tr[i] --){
            r[s[tp--]] = i;
        }
        s[++tp] = i;
    }

    tp = 0;
    for(int i = n;i >= 0;i --){
        while(tl[i] --){
            l[s[tp--]] = i;
        }
        s[++tp] = i;
    }

    for(int i = 1;i <= n;i ++){
        mp[{l[i],r[i]}] = i;
    }
    solve(1,n);
    cout << ans;
    return 0;
}
```
