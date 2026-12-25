考虑计算一个 $f_B(N)$，由于后面要做复杂操作所以我们猜测计算方式很简单，从低位往高位考虑，由于你的目标第一位是尽可能减少位数所以我们猜测能合并就合并即可，写一发发现可以过样例。

由于可以差分，下面认为只要计算 $<R$ 的贡献和。

考虑对这个东西计数，由于不太好用计数的各种技巧所以考虑直接 dp，从低位往高位 dp 过程中你发现要记录最后一位的取值，前面的部分与 $R$ 的大小关系与前面的位数，你发现状态太大了爆了。

考虑优化一下，位数占了状态大头，考虑优化掉，你发现记位数只是方便计算后面加入的数字的贡献，考虑优化 dp 状态的重要技巧，将状态记入 dp 数组中。记一个方案中的位数是 $cnt$ 位，我们不妨设计一个辅助 dp 数组表示最后一位是 $i$ 大小关系是 $j$ 的情况下的所有方案中 $\sum B^{cnt}$ 之和，不难发现这样子让转移时加入的数乘上这个辅助数组即可。直接做是 $O(\sum n_R \times B^2)$ 的。

虽然转移长得像个卷积，但是系数形式及其简单，稍微分讨一下情况后就可以发现转移其实是若干个带系数的前缀和，预处理即可做到 $O(\sum n_R \times B)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod = 998244353;
int B;
vector<int> L,R;
int ask(vector<int> dight){
    int base=1;
    int sum=0;
    int res=0;
    for(int x:dight){
        if(sum+x>=B){
            res=(res+1ll*base*sum)%mod;
            base=1ll*base*B%mod;
            sum=0;
        }
        sum+=x;
    }
    res=(res+1ll*base*sum)%mod;
    return res;
}
int n;
const int maxn = 1e6+4;
const int maxB = 11;
//[0,i]
vector< vector< array<int,2> > > f,F;
int suf[maxn],Suf[maxn];
int pre[maxn],Pre[maxn];
int sol(vector<int> &lim){
    //<lim 的贡献
    f.resize(n);
    F.resize(n);
    for(int i=0;i<n;i++){
        f[i].resize(B);
        F[i].resize(B);
    }
    for(int i=0;i<B;i++){
        f[0][i][(i<lim[0])]=i;
        F[0][i][(i<lim[0])]=1;
    }
    for(int i=1;i<n;i++){
        //k=lim[i]
            for(int j=0;j<B;j++){
                for(int t=0;t<2;t++){
                    int k=lim[i];
                    if(j+k>=B){
                        f[i][k][t]=(1ll*f[i][k][t]+f[i-1][j][t]+1ll*k*F[i-1][j][t]%mod*B)%mod;
                        F[i][k][t]=(1ll*F[i][k][t]+1ll*F[i-1][j][t]*B)%mod;
                    }else{
                        f[i][j+k][t]=(1ll*f[i][j+k][t]+f[i-1][j][t]+1ll*k*F[i-1][j][t])%mod;
                        F[i][j+k][t]=(1ll*F[i][j+k][t]+F[i-1][j][t])%mod;
                    }
                }
            }
        //k<lim[i]
            //j+k>=B -> j>=B-k
                //f[i][k][1]<-f[i-1][j][t]+k*F[i-1][j][t]*B
                //F[i][k][1]<-F[i-1][j][t]*B
                for(int j=B-1;j>=0;j--){
                    suf[j]=(1ll*suf[j+1]+f[i-1][j][0]+f[i-1][j][1])%mod;
                    Suf[j]=(1ll*Suf[j+1]+1ll*F[i-1][j][0]*B%mod+1ll*F[i-1][j][1]*B%mod)%mod;
                }
                for(int k=0;k<lim[i];k++){
                    f[i][k][1]=(1ll*f[i][k][1]+suf[B-k]+1ll*k*Suf[B-k]%mod)%mod;
                    F[i][k][1]=(1ll*F[i][k][1]+Suf[B-k]%mod)%mod;
                }
            //j+k<B
                //f[i][j+k][1]<-f[i-1][j][t]+F[i-1][j][t]*k
                //F[i][j+k][1]<-F[i-1][j][t];
                //z=j+k
                for(int j=B-1;j>=0;j--){
                    suf[j]=(1ll*suf[j+1]+f[i-1][j][0]+f[i-1][j][1]+1ll*2*mod-1ll*F[i-1][j][0]*j%mod-1ll*F[i-1][j][1]*j%mod)%mod;
                    Suf[j]=(1ll*Suf[j+1]+F[i-1][j][0]+F[i-1][j][1])%mod;
                }
                for(int z=0;z<B;z++){
                    //f[i][z][1]<-f[i-1][j][t]+F[i-1][j][t]*(z-j)
                    //F[i][z][1]<-F[i-1][j][t]
                    //k<lim[i] k+j=z
                    //j>z-lim[i]
                    f[i][z][1]=(1ll*f[i][z][1]+suf[max(0,z-lim[i]+1)]+1ll*Suf[max(0,z-lim[i]+1)]*z%mod)%mod;
                    F[i][z][1]=(1ll*F[i][z][1]+Suf[max(0,z-lim[i]+1)])%mod;
                    //j<=z 容斥掉 >z 的贡献
                    f[i][z][1]=(1ll*f[i][z][1]+1ll*2*mod-suf[z+1]-1ll*Suf[z+1]*z%mod)%mod;
                    F[i][z][1]=(1ll*F[i][z][1]+mod-Suf[z+1])%mod;
                }
        //k>lim[i]
            //j+k>=B -> j>=B-k
                //f[i][k][0]<-f[i-1][j][t]+k*F[i-1][j][t]*B
                //F[i][k][0]<-F[i-1][j][t]*B
                for(int j=B-1;j>=0;j--){
                    suf[j]=(1ll*suf[j+1]+f[i-1][j][0]+f[i-1][j][1])%mod;
                    Suf[j]=(1ll*Suf[j+1]+1ll*F[i-1][j][0]*B%mod+1ll*F[i-1][j][1]*B%mod)%mod;
                }
                for(int k=lim[i]+1;k<B;k++){
                    f[i][k][0]=(1ll*f[i][k][0]+suf[B-k]+1ll*k*Suf[B-k]%mod)%mod;
                    F[i][k][0]=(1ll*F[i][k][0]+Suf[B-k])%mod;
                }
            //j+k<B
                //f[i][j+k][0]<-f[i-1][j][t]+F[i-1][j][t]*k
                //F[i][j+k][0]<-F[i-1][j][t]
                //z=j+k
                for(int j=0;j<B;j++){
                    pre[j]=(1ll*f[i-1][j][0]+f[i-1][j][1]+1ll*2*mod-1ll*F[i-1][j][0]*j%mod-1ll*F[i-1][j][1]*j%mod)%mod;
                    Pre[j]=(1ll*F[i-1][j][0]+F[i-1][j][1])%mod;
                    if(j>0) pre[j]=(1ll*pre[j]+pre[j-1])%mod,Pre[j]=(1ll*Pre[j]+Pre[j-1])%mod;
                }
                for(int z=lim[i]+1;z<B;z++){
                    //f[i][z][0]<-f[i-1][j][t]+F[i-1][j][t]*(z-j)
                    //k>lim[i] k+j=z
                    //j<z-lim[i]
                    f[i][z][0]=(1ll*f[i][z][0]+pre[z-lim[i]-1]+1ll*Pre[z-lim[i]-1]*z%mod)%mod;
                    F[i][z][0]=(1ll*F[i][z][0]+Pre[z-lim[i]-1])%mod;
                }
    }
    int res=0;
    for(int i=0;i<B;i++){
        res=(1ll*res+f[n-1][i][1])%mod;
    }
    f.clear();
    F.clear();
    for(int i=0;i<=B;i++) suf[i]=Suf[i]=pre[i]=Pre[i]=0;
    return res;
}
void work(){
    cin>>B;
    int nl;
    cin>>nl;
    L.resize(nl);
    for(int i=0;i<nl;i++) cin>>L[i];
    int nr;
    cin>>nr;
    R.resize(nr);
    for(int i=0;i<nr;i++) cin>>R[i];
    n=max(nl,nr);
    L.resize(n);
    R.resize(n);
    if(L==R){
        cout<<ask(R)<<"\n";
    }else cout<<(1ll*sol(R)+mod-sol(L)+ask(R))%mod<<"\n";
    L.clear(),R.clear();
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int t;
    cin>>t;
    while(t--) work();
    return 0;
}
```
