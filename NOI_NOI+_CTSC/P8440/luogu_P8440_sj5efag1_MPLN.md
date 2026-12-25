想不到预处理啊，写了个 $O(T\operatorname{log}^2Vk^2)$ 的试图卡常通过但失败了，于是打开题解。

观察一番后，发现原来还可以给数位 dp 预处理，优化后达到 $O(\operatorname{log}^2Vk^3+T\operatorname{log}V\,k)$，怎么爆标了，实测最慢点是洛谷最快（基本都在预处理），且完全跑得了 $T>50000$，代码非常好写。

---

下简记 $\operatorname{popcount}(x)=\operatorname{ppc}(x)$。

观察一下 $f(x)$ 是什么，随便打个表即可得到 $f(x)=x\operatorname{ppc}(x)$。

对于询问的 $r$，我们可以从高到低枚举每一位，相当于 $\log(V)$ 次询问固定高若干位，目前这一位 $r$ 是 $1$ 但是我们取 $0$，后面 $h$ 位随便填。

假设当前是从低到高第 $h$ 位，保留 $\ge h$ 的位数值为 $x$，保留 $\ge h$ 的位有 $c$ 个 $1$，相当于 $\log(V)$ 次询问：

$$
F_{k,h,c}(x)=\sum_{0\le y<2^h}(x+y)^k(c+\operatorname{ppc}(y))^k
$$

因为 $k,h,c$ 都很小，$x$ 可能很大，所以想到看成上面的多项式。

显然多项式次数 $\le k$，我们只要预处理系数，就有：

$$
F_{k,h,c}(x)=\sum_{0\le i\le k}a_ix^i
$$

直接算就可以做到单次询问 $O(\operatorname{log}V\,k)$，注意要加上没算的 $=r$ 的情况（$r^k\operatorname{ppc}(r)^k$）。

$h=0$ 单独讨论，后面有递推 $F_{k,h,c}(x)=F_{k,h-1,c}(x)+F_{k,h-1,c+1}(x+2^{h-1})$，后一项就是 $x^i\rightarrow (x+2^{h-1})^i$，暴力二项式展开即可。

时间复杂度 $O(\operatorname{log}^2Vk^3+T\operatorname{log}V\,k)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int MOD=1000000007;
inline void upd(int &x,int y){x+=y;if(x>=MOD)x-=MOD;}
inline int qpow(int a,int b){int r=1;while(b){if(b&1)r=1LL*r*a%MOD;a=1LL*a*a%MOD,b>>=1;}return r;}
int T,k,fac[31],inv[31],pw[10010],tmp[31]; ll r;
inline int C(int a,int b){return (a<b||b<0)?0:1LL*fac[a]*inv[b]%MOD*inv[a-b]%MOD;}
int f[31][63][64][31];
void init(){
    for(int k=0;k<=30;k++){
        for(int c=0;c<=63;c++) f[k][0][c][k]=qpow(c,k);
        for(int h=1;h<=62;h++)for(int c=0;c<=62;c++){
            for(int i=0;i<=k;i++) f[k][h][c][i]=f[k][h-1][c][i];
            for(int j=0;j<=k;j++){
                int coef=0;
                for(int i=j;i<=k;i++) upd(coef,1LL*f[k][h-1][c+1][i]*C(i,j)%MOD*pw[(h-1)*(i-j)]%MOD);
                upd(f[k][h][c][j],coef);
            }
        }
    }
}
int cal(int *f,int k,ll x){ x%=MOD;
    int res=0;
    for(int i=k;i>=0;i--) res=(1LL*res*x+f[i])%MOD;
    return res;
}
signed main(){
    ios::sync_with_stdio(false); cin.tie(nullptr);
    pw[0]=1;for(int i=1;i<=10000;i++) pw[i]=1LL*pw[i-1]*2%MOD;
    fac[0]=1;for(int i=1;i<=30;i++) fac[i]=1LL*fac[i-1]*i%MOD;
    for(int i=0;i<=30;i++) inv[i]=qpow(fac[i],MOD-2);
    init(),cin>>T;
    while(T--){
        cin>>r>>k; 
        int ans=0,c=0; ll cur=0;
        for(int i=62;i>=0;i--)if(r>>i&1){
            upd(ans,cal(f[k][i][c],k,cur));
            ++c,cur|=(1LL<<i);
        }
        upd(ans,1LL*qpow(r%MOD,k)*qpow(__builtin_popcountll(r),k)%MOD);
        cout<<ans<<'\n';
    }
    return 0;
}
```
