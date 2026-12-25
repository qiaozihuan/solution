宝宝。

### 思路：

注意到字符串是随机的，所以你可以猜测有一个阈值限制 $B$，大于 $B$ 的字符串大概率不会造成贡献。

算一下冲突概率，值域是 $V$，单次和前面冲突的概率大概是 $\frac{MB}{V^B}$，然后询问的时候总共是 $O(Q)$ 个长度为 $B$ 的段，那么都不冲突的概率是小于 $\frac{QMB}{V^B}$ 的，取 $B \ge 21$ 一般就行了。

然后再考虑原问题，如果没有强制钦定断开的话，那么显然贪心的每次去选最优的就是最优的（这是因为 $[l, r]$ 有贡献的话，那么它所有子区间 $l \le l' \le r' \le r$ 的 $[l', r']$ 也有贡献）。

于是维护一个 $nxt_i$ 表示最远的使得 $[i, nxt_i]$ 在前面出现的位置，然后询问就是从 $l$ 一直跳直到 $>r$。

加上强制钦定 $x, x + 1$ 断开的限制，那本质上就是对 $i \le x$ 的 $nxt_i$ 对 $x$ 取 $\min$；然后因为有 $nxt_i \le i + B$，所以每次钦定 $x, x + 1$ 只会改前面 $O(B)$ 个位置的 $nxt$。

然后有区间 $O(len + B)$ 个位置的 $nxt$ 要重构，考虑怎么快速求重构后的 $nxt$？直接建一个广义 SAM 维护 $[i, nxt_i]$ 的串，然后 $i \to i + 1$ 后，看一下是否会跳到 link 的位置，然后走 nxt 边就行了；这样重构是线性的（广义 SAM 其实不必要的，其实直接中间放个分隔符拼起来建 SAM 就行）。

询问暴力复杂度也是错的，你发现跳 $nxt$ 这不弹飞绵阳吗？直接分块一下，重构的时候算每个点跳出块的第一个点然后暴力跳就是 $O(\sqrt n)$ 的。

于是总时间复杂度是 $O((n + q) \sqrt n + (T + qB)B)$。

----

实测 $B = 3$ 可以通过（即只考虑涉及到的是 $[l - B, r]$，与 $[x - B, x]$），数据水完了……其实也没多好卡……

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define lowbit(x) ((x) & (-(x)))
using namespace std;
typedef long long ll;
const int N = 4e5 + 10, B = 25, M = sqrt(1e5) + 10;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
    if(x < 0){
        putchar('-');
        x = -x;
    }
    if(x > 9)
      write(x / 10);
    putchar(x % 10 + '0');
}
int n, m, q, len, x, op, l, r, t, k;
int a[N], A[N], L[N], R[N];
int pnxt[N], nxt[N], num[N], nnxt[N];
namespace SAM{
    struct State{
        int link, maxlen;
        unordered_map<int, int> nxt;
    }T[N];
    int cnt, now, lst;
    inline void init(){
        cnt = lst = 1;
        now = 0;
    }
    inline void insert(int c){
        now = ++cnt;
        T[now].maxlen = T[lst].maxlen + 1;
        int u = lst;
        while(u && !T[u].nxt[c]){
            T[u].nxt[c] = now;
            u = T[u].link;
        }
        if(!u){
            T[now].link = 1;
            lst = now;
            return ;
        }
        int v = T[u].nxt[c];
        if(T[v].maxlen == T[u].maxlen + 1){
            T[now].link = v;
            lst = now;
            return ;
        }
        int _new = ++cnt;
        T[_new] = T[v];
        T[_new].maxlen = T[u].maxlen + 1;
        while(u && T[u].nxt[c] == v){
            T[u].nxt[c] = _new;
            u = T[u].link;
        }
        T[now].link = T[v].link = _new;
        lst = now;
    }
};
set<int> S;
inline void build(int id){
    for(int i = R[id]; i >= L[id]; --i){
        if(nxt[i] > R[id])
          nnxt[i] = nxt[i], num[i] = 1;
        else
          nnxt[i] = nnxt[nxt[i]], num[i] = 1 + num[nxt[i]];
    }
}
inline void reset(int l, int r){
    l = A[l], r = A[r];
    for(int i = l; i <= r; ++i)
      build(i);
}
inline void solve(int l, int r){
    int now = 1, len = 0;
    for(int i = l; i <= r; ++i){
        if(len){
            if(SAM::T[SAM::T[now].link].maxlen == len - 1)
              now = SAM::T[now].link;
            --len;     
        }
        // cerr << i << ' ' << len << ' ' << SAM::T[SAM::T[now].link].maxlen << '\n';
        while(i + len <= n && SAM::T[now].nxt.count(a[i + len])){
            now = SAM::T[now].nxt[a[i + len]];
            ++len;
        }
        pnxt[i] = nxt[i] = i + len;
        auto it = S.upper_bound(i);
        if(it != S.end())
          nxt[i] = min(pnxt[i], (*it));        
        // cerr << i << ' ' << len << '\n';
    }
    // cerr << "Yes\n";
    reset(l, r);
}
inline void update(int l, int r){
    for(int i = l; i <= r; ++i){
        auto it = S.upper_bound(i);
        if(it != S.end())
          nxt[i] = min(pnxt[i], (*it));
        else
          nxt[i] = pnxt[i];
    }
    reset(l, r);
}
inline int ask(int l, int r){
    int ans = 0;
    while(A[l] != A[r]){
        ans += num[l];
        l = nnxt[l];
    }    
    while(l <= r){
        l = nxt[l];
        ++ans;
    }
    return ans;
}
int main(){
    n = read(), m = read(), q = read(), read();
    SAM::init();
    for(int i = 1; i <= m; ++i){
        len = read();
        while(len--){
            x = read();
            SAM::insert(x);
        }
        SAM::insert(0);
    }
    t = sqrt(n), k = (n + t - 1) / t;
    for(int i = 1; i <= n; ++i){
        a[i] = read();
        A[i] = (i - 1) / t + 1;
    }
    for(int i = 1; i <= k; ++i){
        L[i] = R[i - 1] + 1;
        R[i] = i * t;
    }
    R[k] = n;
    solve(1, n);
    while(q--){
        op = read();
        if(op == 1){
            x = read() + 1;
            if(S.count(x))
              S.erase(x);
            else
              S.insert(x);
            update(max(x - B, 1), x - 1);
            // for(int i = 1; i <= n; ++i)
            //   cerr << nxt[i] << ' ';
            // cerr << '\n';
        }
        else if(op == 2){
            l = read(), r = read();
            for(int i = l; i <= r; ++i)
              a[i] = read();
            solve(max(l - B, 1), r);
        }
        else{
            l = read(), r = read();
            write(ask(l, r));
            putchar('\n');
            // exit(0);
        }
    }
    return 0;
}
```
