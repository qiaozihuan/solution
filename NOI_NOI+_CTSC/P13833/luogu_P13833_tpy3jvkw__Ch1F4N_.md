考虑拆贡献，显然答案是 $\sum c_i$ 之和，其中 $c_i$ 表是 $f(a)>i$ 的序列数目。

不妨枚举 $i$，然后考察如何计算 $c_i$，经典结论指出 $f(a)$ 即是序列排序后相邻异或的 $\min$，所以不妨对排序后的序列做 dp，进一步地由于计算的都是 $f(a)>0$ 的情况，所以这个序列中必定没有相同的数也就是这个序列是一个递增序列 $b_1<b_2<\dots<b_n$。

考虑确定了 $b$ 怎么计算回填 $a$ 的方案，从前往后考虑不好算，**不妨倒过来考虑 $b$ 中的元素**，填入 $b_i$ 时只能占据 $l_j \geq b_i$ 的 $j$，同时这些 $j$ 一定被 $b_{i+1} \sim b_n$ 选去了 $n-i$ 个，那么选 $b_i$ 对应的 $j$ 的方案数就直接出来了。

所以设 $dp_{i,j}$ 表示填完了 $b_i \sim b_n$ 并且 $b_i=j$ 的方案数，假设我们能做到均摊 $O(1)$ 地转移也就是 $O(nV)$ 算一次，那么就可以做到 $O(nV^2)$ 吗？

容易发现当 $n$ 很大时 $f(a)$ 就不会太大，可以用虚树理解这一点：$f(a)$ 应当是 $O(\frac{V}{n})$ 的，所以如果能 $O(nV)$ 做一次就直接做到 $O(V^2)$ 了。

考虑怎么做到均摊 $O(1)$ 地转移，考察经典问题求出 $x \oplus y > c$ 的 $y$ 关于 $x$ 的取值范围的**本质**：我们在 trie 上将 $>c$ 的数拆解为若干个子树 $s_1,s_2,\dots,s_k$，将 $s_1 \sim s_k$ 异或上 $x$ 得到（将子树的根路径进行异或，子树内不管）新的 $k$ 个子树 $t_1,t_2,\dots,t_k$，那么合法的 $y$ 即是这些子树的并集。

**注意不要漏限制了**，转移时还要求 $y<x$，不过这个是简单的，我们只需要检查是否有 $t_i$ 内所有点是否均比 $x$ 小即可（由于 $x$ 不在 $t_i$ 内，所以 $t_i$ 内所有点和 $x$ 的大小关系是**一致**的，你也可以通过对 $s_i$ 的根路径分析得出这一点）。

现在考虑如何快速地转移所有 $x$，依然把 $>c$ 的数拆分为若干子树 $s_1,s_2,\dots,s_k$，对于每个子树 $s_i$ 我们直接考察不同的 $x$ 贡献过来形式如何，注意到固定了 $t_i$ 后能贡献到的 $x$ 也是一个 trie 上的子树（这里依然要特判一下 $y<x$ 的问题，不过是简单的），所以我们可以处理 trie 上的子树和然后枚举 $t_i$ 做 trie 上的子树加，容易发现枚举的复杂度是 $O(\sum_{i=0}^{\log_2 V}2^i)=O(V)$ 的，故可以做到 $O(V)$ 单轮转移，整个题总时间复杂度做到 $O(V^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 998244353;
const int maxv = 1<<13;
int dp[maxv];
int l[maxv];
int f[13][maxv];
int g[13][maxv];
int st[13];
void Get(int c){
    for(int i=12;i>=0;i--) st[i]=-1;
    int S=0;
    for(int i=12;i>=0;i--){
        if((1<<i)&c){
            S=(S<<1)|1;
        }else{
            S<<=1;
            st[i]=(S|1);
        }
    }
}
void pushup(){
    for(int S=0;S<maxv;S++) f[0][S]=dp[S];
    for(int h=1;h<=12;h++){
        for(int S=0;S<(1<<(13-h));S++) f[h][S]=(f[h-1][S<<1]+f[h-1][S<<1|1])%mod;
    }
}
void pushdown(){
    for(int h=12;h>=1;h--){
        for(int S=0;S<(1<<(13-h));S++){
            g[h-1][S<<1]=(g[h-1][S<<1]+g[h][S])%mod;
            g[h-1][S<<1|1]=(g[h-1][S<<1|1]+g[h][S])%mod;
            g[h][S]=0;
        }
    }
    for(int S=0;S<maxv;S++){
        dp[S]=g[0][S];
        g[0][S]=0;
    }
}
int suf[maxv];
int n;
int cst(int c){
    for(int S=0;S<maxv;S++) dp[S]=1;
    for(int i=1;i<=n;i++){
        for(int S=0;S<maxv;S++){
            if(suf[S]<=(i-1)) dp[S]=0;
            else dp[S]=dp[S]*(suf[S]-(i-1))%mod;
        }
        if(i==n) break;
        Get(c);
        pushup();
        for(int j=12;j>=0;j--){
            if(st[j]!=-1){
                for(int S=0;S<(1<<(13-j));S++){
                    if((S^st[j])<S) g[j][S^st[j]]=f[j][S];
                }
            }
        }
        pushdown();
    }
    int res=0;
    for(int S=0;S<maxv;S++) res=(res+dp[S])%mod;
    return res;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>l[i];
        suf[l[i]]++;
    }
    for(int S=maxv-1;S>0;S--){
        suf[S-1]=(suf[S-1]+suf[S])%mod;
    }
    int ans=0;
    for(int i=0;;i++){
        int d=cst(i);
        if(d==0) break;
        ans=(ans+d)%mod;
    }
    cout<<ans<<"\n";
    return 0;
}
```
