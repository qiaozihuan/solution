# P5492 [PKUWC2018] 随机算法

[传送门](https://www.luogu.com.cn/problem/P5492)

## 题意

- 对于一张 $n$ 个点 $m$ 条边的简单无向图，考虑以下的最大独立集算法：
    - 将 $n$ 个点均匀随机排列（认为所有 $n!$ 种排列的出现概率是相等的）得到一个排列 $p_i$。
    - 维护一个集合 $S$，最初为空集，从 $p_1$ 开始遍历排列，假如 $p_i$ 和 $S$ 中所有点都没有连边则加入 $S$。
- 对于给定的图，求这个算法的正确率。我们认为这个算法正确当且仅当求出的 $|S|$ 等于最大独立集大小。
- $1\le n\le 20,0\le m\le \binom{n}{2}$。

## 题解

容易想到对能求出正解的排列计数来算概率。一眼能看出 $O(3^nn)$ 的状压 DP，就是设 $f_{msk}$ 表示得到状态 $msk$ 的方案数，其中 $msk$ 是一个三进制数，每一位表示每个点的三种状态，转移枚举下一个点即可。最终统计答案只需遍历所有状态找到独立集最大的全部加起来。

仔细想想为什么要 $3^n$，因为每个点有三个状态：已经被遍历过了并且在 $S$ 中，已经被遍历过并且不在 $S$ 中，还没被遍历过。这个非常不好优化，因为转移时需要确定每个点的状态才能知道新点是否加入 $S$ 集合。

考虑能不能将一些东西捆绑在一起转移，因为我们统计答案时只关注独立集的大小，不难想到对**没被遍历过的点**做文章，将点分为三种：已经被遍历过（第一类），和 $S$ 有边并且没被遍历过（第二类），和 $S$ 没有边并且没被遍历过（第三类）。

这样有什么用呢？容易发现此时我们加入一个第二类的点时并不关心这个点具体是什么，因为它不会加入集合 $S$，在序列中可以任意排列不产生影响，所以我们只需要记录它的数量就可以转移了！这就做到了我们期望的“捆绑在一起转移”。

于是设 $f_{msk,i}$ 表示一二类点的并集为 $msk$，其中有 $i$ 个二类点的最大独立集大小，$g_{msk,i}$ 表示能得到这个状态的排列数，转移要么消耗一个三类点，要么消耗一个二类点，具体见代码。

初始状态是 $f_{0,0}=0,g_{0,0}=1$，最后合法的排列数就是 $g_{n,0}$。

复杂度 $O(n^22^n)$。

## code

```cpp
#include<bits/stdc++.h>
#define forup(i,s,e) for(int i=(s),E123123123=(e);i<=E123123123;++i)
#define fordown(i,s,e) for(int i=(s),E123123123=(e);i>=E123123123;--i)
#define mem(a,b) memset(a,b,sizeof(a))
#ifdef DEBUG
#define msg(args...) fprintf(stderr,args)
#else
#define msg(...) void();
#endif
using namespace std;
using i64=long long;
using pii=pair<int,int>;
#define fi first
#define se second
#define mkp make_pair
#define gc getchar()
int read(){
    int x=0,f=1;char c;
    while(!isdigit(c=gc)) if(c=='-') f=-1;
    while(isdigit(c)){x=(x<<1)+(x<<3)+(c^48);c=gc;}
    return x*f;
}
#undef gc
const int N=25,mod=998244353;
int ksm(int a,int b){
    int c=1;
    while(b){
        if(b&1) c=1ll*a*c%mod;
        a=1ll*a*a%mod;
        b>>=1;
    }
    return c;
}
int n,m;
int grp[N],f[1<<20][N],g[1<<20][N];
signed main(){
    n=read();m=read();
    forup(i,0,n-1) grp[i]|=1<<i;
    forup(i,1,m){
        int u=read()-1,v=read()-1;//下标从 0 开始方便状态压缩。
        grp[u]|=(1<<v);
        grp[v]|=(1<<u);
    }
    f[0][0]=0;g[0][0]=1;
    forup(msk,0,(1<<n)-1){
        fordown(i,__builtin_popcount(msk),0){
            if(!g[msk][i]) continue;
            if(i){//消耗一个二类点，只影响 i。
                if(f[msk][i]>f[msk][i-1]){
                    f[msk][i-1]=f[msk][i];
                    g[msk][i-1]=1ll*g[msk][i]*i%mod;//注意有 i 种选法。
                }else if(f[msk][i]==f[msk][i-1]){
                    (g[msk][i-1]+=1ll*g[msk][i]*i%mod)%=mod;
                }
            }
            forup(j,0,n-1){//消耗一个三类点，更新 msk 和 i。
                if(msk&(1<<j)) continue;
                int nxt=msk|grp[j],ni=i+__builtin_popcount(nxt^msk)-1;
                if(f[msk][i]+1>f[nxt][ni]){
                    f[nxt][ni]=f[msk][i]+1;
                    g[nxt][ni]=g[msk][i];
                }else if(f[msk][i]+1==f[nxt][ni]){
                    (g[nxt][ni]+=g[msk][i])%=mod;
                }
            }
        }
    }
    int ff=1;
    forup(i,1,n) ff=1ll*ff*i%mod;//计算排列总数，即阶乘，答案记得除以阶乘。
    printf("%lld\n",1ll*g[(1<<n)-1][0]*ksm(ff,mod-2)%mod);
}
```
