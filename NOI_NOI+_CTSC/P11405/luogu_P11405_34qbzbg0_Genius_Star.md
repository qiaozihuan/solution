有意思的题。

### 思路：

显然每次操作一定选择区间最大值操作然后把区间全部干掉，所以问题可以转化为将序列划分为若干个长度不超过 $k$ 的段，使得每段最大值的和最小。

直接 $dp_i$ 表示考虑 $[1, i]$ 的最小贡献，朴素有转移：

$$dp_i = \min_{i - j + 1 \le k} (dp_{j - 1} + \max_{j \le k \le i} a_k)$$

有 $\max_{j \le k \le i} a_k$ 考虑单调队列，对于单调队列上的点才有贡献，同时注意到如果确定了选择区间的最大值，那么左端点应该尽可能左移是不劣的，所以贡献是 $dp_x + a_y$（$x, y$ 是单调队列上相邻两点）（注意特判队头的 $dp_x$ 最多是 $dp_{\max(i - k, 0)}$）。

那么动态维护单调队列的过程中，我们需要支持队头因为 $i - j + 1 \le k$ 的限制弹出，以及队尾单调队列的维护需要弹出，以及要支持队尾插入，询问是全局最小值；直接上堆可以做到 $O(n \log n)$。

考虑**双栈模拟队列**，将序列分为两边分别开个栈维护（两个栈底中间挨着），于是插入删除可以通过分别维护前缀最小值来解决；但是这样会有问题，如果其中一边是空的，此时需要重构一下，具体的，重构成一半一半即可，这样复杂度是均摊的。

于是时间复杂度是 $O(n)$ 线性的。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcountll(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define lowbit(x) ((x) & (-(x)))
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 2.5e6 + 10, mod = 1e9 + 7, base = 23;
const ll inf = 1e18;
int n, k, head = 1, top;
int a[N], qu[N];
ll dp[N], w[N];
namespace PQ{
    ll in[N], out[N];
    ll min_in[N], min_out[N];
    ll num_in, num_out;
    inline void init(){
        min_in[0] = min_out[0] = inf;
        num_in = num_out = 0;
    }
    inline void ins(ll x){
        in[++num_in] = x;
        min_in[num_in] = min(min_in[num_in - 1], in[num_in]);
    }
    inline void del_front(){
        if(!num_out){
            int lim = ((num_in + 1) >> 1);
            for(int i = 1; i <= lim; ++i){
                out[++num_out] = in[lim - i + 1];
                min_out[num_out] = min(min_out[num_out - 1], out[num_out]);
            }
            int len = num_in;
            num_in = 0;
            for(int i = lim + 1; i <= len; ++i){
                in[++num_in] = in[i];
                min_in[num_in] = min(min_in[num_in - 1], in[num_in]);
            }
        }
        --num_out;
    }
    inline void del_back(){
        if(!num_in){
            int lim = ((num_out + 1) >> 1);
            for(int i = 1; i <= lim; ++i){
                in[++num_in] = out[lim - i + 1];
                min_in[num_in] = min(min_in[num_in - 1], in[num_in]);
            }
            int len = num_out;
            num_out = 0;
            for(int i = lim + 1; i <= len; ++i){
                out[++num_out] = out[i];
                min_out[num_out] = min(min_out[num_out - 1], out[num_out]);
            }
        }
        --num_in;  
    }
    inline ll top(){
        return min(min_in[num_in], min_out[num_out]);
    }
}
int solve(int N, int K, int S[]){
    n = N, k = K;
    dp[1] = a[1] = S[0];
    qu[++top] = 1;
    PQ::init();
    ll ans = dp[1];
    for(int i = 2; i <= n; ++i){
        a[i] = S[i - 1];
        while(head <= top && i - qu[head] + 1 > k){
            if(w[head]){
                PQ::del_front();
                w[head] = 0;
                // cerr << "del: " << w[qu[head + 1]] << '\n';
            }
            ++head;
        }
        while(head <= top && a[qu[top]] <= a[i]){
            if(w[top]){
                PQ::del_back();
                w[top] = 0;
                // cerr << "del: " << w[qu[top]] << '\n';
            }
            --top;
        }
        if(head <= top){
            if(w[head]){
                PQ::del_front();
                w[head] = 0;
                // cerr << "del: " << w[qu[head]] << '\n';
            }
            PQ::ins(w[top + 1] = dp[qu[top]] + a[i]);
            // cerr << "ins: " << qu[top] << ' ' << i << ' ' << w[i] << '\n';
        }
        qu[++top] = i;
        dp[i] = min(a[qu[head]] + dp[max(i - k, 0)], PQ::top());
        // if(i == 10)
        //   cerr << a[qu[head]] + dp[max(i - k, 0)] << ' ' << PQ::top() << '\n';
        ans = (ans * base + dp[i]) % mod;
        // cerr << head << ' ' << top << ' ' << qu[head] << ' ' << dp[i] << '\n';
    }
    return ans;
}
// int _n, _k;
// int _s[N];
// int main(){
//     scanf("%d %d", &_n, &_k);
//     for(int i = 0; i < _n; ++i){
//         scanf("%d", _s + i);
//     }
//     printf("%d\n", solve(_n, _k, _s));
//     return 0;
// }
```
