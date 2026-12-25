# 前言
赛时有一个转移推错了，差点场切。
# 思路
首先我们考虑一个弱化版，我们如果是求这个序列中每个子序列的不同子序列的话我们考虑定义 $f_i$ 表示 $1\sim i$ 必选 $i$ 的答案，然后我们考虑转移我们枚举上一个子子序列的位置为 $j$ 然后考虑拆贡献，我们只需要算这个子子序列会对多少个子序列产生贡献即可，因为会有重复的子序列，所以我们的条件就是在外层的子序列中不能在 $i$ 和 $j$ 之间出现和 $a_i$ 一致的值，所以我们直接乘上 $j+1\sim i-1$ 中不能选和 $a_{i}$ 一致的值的子序列个数。

考虑本题，我们发现唯一的不同在于这个题还需要保证外层的子序列也是唯一的，还是考虑刻画这个条件，我们还是考虑定义状态 $f_i$ 为钦定 $i$ 必选的答案，考虑枚举上一个位置为 $j$ 然后计算 $j+1\sim i-1$ 之间选值的方案数，由于内部的子序列要不同所以还是不能选择和 $a_i$ 一样的值，然后考虑外部，我们记录 $j\sim i$ 中最后一次与 $a_i$ 相同的值的位置为 $lst$，然后对于这个位置前后的位置的转移系数分别求解。

- 如果 $j$ 在 $lst$ 之后，我们发现中间的值只需要保证不取 $a_i$ 即可，因为只要 $j$ 之前的序列不同则后面也不会出现相同的情况。
- 然后对于另一种情况，我们发现因为要计算和 $lst$ 之前的数接上的贡献，那么我们还是考虑和之前一样的计算系数，但是我们发现外层的子序列可能会算重，具体而言可能 $j$ 和 $j+1\sim lst-1$ 以及 $lst$ 组成了一个在错误计算中算出过的外部子序列，所以考虑一个去重，我们只需要将 $j+1\sim i-1$ 之中能选出的本质不同的子序列数量（不选和 $a_i$ 相同的值）减去只用 $j+1\sim lst-1$ 能凑出来的，因为每个本质不同的子序列只会被算一遍而且重复的也只会是 $j+1\sim lst-1$ 能组成出来的。

这样我们考虑我们需要算哪些值，$f_{i,j,k}$ 表示区间 $i\sim j$ 不选值为 $k$ 的数能组成出来的本质不同的子序列个数，乍一看不是只能 $n^3$ 吗，但是通过观察我们发现每次需要的值一定会有 $a_j=k$ 那么我们只需要用 $f_{i,j}$ 表示区间 $i\sim j$ 不能选值为 $a_j$ 的即可，求区间本质不同的子序列的话用前缀和优化一下就行了。

但是这种做法常数非常大，所以略有卡常。
# 代码
给一份卡常之前的代码。
```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,x,y) for(register int i=x;i<=(int)y;++i)
#define rep1(i,x,y) for(register int i=x;i>=(int)y;--i)
#define pb push_back
using namespace std;
void in(int &x) {
    x=false;
    char c=getchar();
    int f=1;
    while(c>'9'||c<'0') {
        if(c=='-') f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9') {
        x=x*10+c-'0';
        c=getchar();
    }
    x*=f;
}
int T=1;
const int N=8e3+10,mod=1e9+7;
int f[N];
int n,p[N];
int qmi(int x,int y) {
    int res=1;
    while(y) {
        if(y&1) res=res*x%mod;
        x=x*x%mod;y>>=1;
    }return res;
}
int g[N][N];
int k[N][N];
int sum[N],lst[N];
vector<int>v[N];
void solve() {
    in(n);
    rep(i,1,n) in(p[i]),v[p[i]].pb(i);
    f[0]=1;
    rep(l,1,n) {
        for(auto j:v[l]) {
            g[j+1][j]=1;
            rep(k,1,n) lst[k]=0;
            sum[j+1]=1;
            rep1(i,j,1) {
                if(p[i]==l) {
                    sum[i]=sum[i+1];
                    continue;
                }
                g[i][j]=lst[p[i]]!=0?(sum[i+1]-sum[lst[p[i]]+1]+mod)%mod:sum[i+1];
                sum[i]=(sum[i+1]+g[i][j])%mod;
                lst[p[i]]=i;
            }
            rep1(i,j,1) g[i][j]=(g[i][j]+g[i+1][j])%mod;
        }
    }
    rep(i,1,n) {
        k[i][i-1]=1;
        rep(j,1,n) lst[j]=false;
        sum[i-1]=1;
        rep(j,i,n) {
            k[i][j]=(k[i][j]+sum[j-1]-sum[lst[p[j]]-1])%mod;
            k[i][j]=(k[i][j]+mod)%mod;
            lst[p[j]]=j;
            sum[j]=(sum[j-1]+k[i][j])%mod;
        }
        rep(j,i,n) k[i][j]+=k[i][j-1],k[i][j]%=mod;
    }
    k[n+1][n]=1;
    rep(i,1,n) {
        int fl=0;
        rep1(j,i-1,0) {
            if(!fl) f[i]=(f[i]+f[j]*k[j+1][i-1])%mod;
            else {
                f[i]=(f[i]+f[j]*(g[j+1][i]-g[j+1][fl]+mod)%mod)%mod;
            }
            if(p[i]==p[j]&&!fl) {
                fl=j;
            }
        }
    }
    int res=0;
    rep(i,1,n) res=(res+f[i]*(k[i+1][n])%mod)%mod;
    printf("%lld\n",res);
}
signed main() {
    while(T--) {
        solve();
    }
    return false;
}
```
