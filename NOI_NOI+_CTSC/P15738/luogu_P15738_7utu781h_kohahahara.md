考虑用二分查找的过程建立一棵二叉树，假设我们钦定一个深度为 $d$ 的节点是编号为 $k$ 的，枚举它到根走了 $a$ 次右儿子，则说明这 $a$ 个位置要填比 $k$ 编号小的数，另外 $d-a$ 个位置要填比 $k$ 编号大的数，那全局就还有 $n-1-d$ 个位置任意填，我们在其中选出 $k-1-a$ 个位置填较小的数，所以说这个节点的方案数就是 $(k-1)!(n-k)!\sum_{a=0}^d\binom{n-1-d}{k-1-a}$。

因为一个满的第 $d$ 层，向右走 $a$ 次能走到的节点有 $\binom{d}{a}$ 个，所以这一层的方案数为 $(k-1)!(n-k)!\sum_{a=0}^d\binom{d}{a}\binom{n-1-d}{k-1-a}$，由范德蒙德恒等式可知该式等于 $(k-1)!(n-k)!\binom{n-1}{k-1}$，所以前 $h$ 层的方案数总和就是 $h\times (k-1)!(n-k)!\binom{n-1}{k-1}$。

问题是最深层可能不是满的，所以不能用这个式子。我们考虑算出最深层向右走 $a$ 次的有几个节点，设 $f_{i,a}$ 表示目前子树大小为 $\frac{n}{2^d}-i$，向右儿子走了 $a$ 次的节点个数，$i\in [0,1]$。每次分裂大小为 $s$ 的子树时，左子树含 $\lfloor\frac{s-1}{2}\rfloor$ 个点，右子树含 $\lfloor\frac{s}{2}\rfloor$ 个点，可以依据这个转移。最后最深层向右走 $a$ 次的节点的方案数之和为 $(f_{0,a}+f_{1,a})\times (k-1)!(n-k)!\binom{n-1-d}{k-1-a}$。

DP 的转移复杂度是 $O(\log^2 n)$ 的，总时间复杂度 $O(T\log^2 n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define _int __int128
#define ull unsigned long long
#define pii pair<int,int>
#define fst first
#define scd second
#define pq priority_queue
#define mkp make_pair
#define popcount(x) __builtin_popcount(x)
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define rof(i,r,l) for(int i=r;i>=l;i--)
#define endl '\n'
int T,n,m,k;
const int N = 1e6+10,mod=998244353,inf=1e18;
int qpow(int a,int b){
    int res=1;
    while(b){
        if(b&1)res=(res*a)%mod;
        a=(a*a)%mod;
        b>>=1;
    }
    return res;
}
int fac[N],inv[N],f[2][22],g[2][22];
int C(int n,int m){
    if(n<m||m<0)return 0;
    return (fac[n]*inv[m]%mod*inv[n-m]%mod)%mod;
}
inline void add(int &x,int y){
    x=(x+y>=mod)?x+y-mod:x+y;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>T;
    fac[0]=1;
    fo(i,1,N-10){
        fac[i]=(fac[i-1]*i)%mod;
    }
    inv[N-10]=qpow(fac[N-10],mod-2);
    rof(i,N-11,0)inv[i]=(inv[i+1]*(i+1))%mod;
    while(T--){
        cin>>n>>k;
        int h=__lg(n);
        int val=h*C(n-1,k-1)%mod;
        int ans=0;add(ans,val);
        fo(i,0,1)fo(j,0,21)f[i][j]=0;
        f[0][0]=1;
        fo(d,0,h-1){
            int q=n>>d,nq=n>>(d+1);
            fo(i,0,1){
                fo(j,0,d){
                    g[i][j]=f[i][j];
                    f[i][j]=0;
                }
            }
            fo(i,0,1){
                int siz=q-i;
                if(siz<=0)continue;
                int ls=(siz-1)>>1,rs=siz>>1;
                fo(j,0,d){
                    if(!g[i][j])continue;
                    if(ls>0)add(f[nq-ls][j],g[i][j]);
                    if(rs>0)add(f[nq-rs][j+1],g[i][j]);
                }
            }
        }
        fo(i,0,h){
            int cnt=(f[0][i]+f[1][i])%mod;
            add(ans,cnt*C(n-1-h,k-1-i)%mod);
        }
        ans=(ans*fac[k-1]%mod)%mod;
        ans=(ans*fac[n-k]%mod)%mod;
        cout<<ans<<endl;
    }
    return 0;
}
```
