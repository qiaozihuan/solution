容斥好题。

转化为计数一个 $n\times n$ 的 $01$ 矩阵，每行每列之和恰好为 $2$，且对角线为 $0$。

对角线不好处理，对其容斥，钦定 $i$ 个位置为 $1$，容斥系数为 $(-1)^i\binom{n}{i}$。将其放到前 $i$ 行 $i$ 列。

此时要求前 $i$ 行 $i$ 列要求每行每列之和恰好为 $1$，后 $n-i$ 行 $n-i$ 列要求每行每列之和恰好为 $1$，且对角线为 $0$。

类似地再次对对角线容斥，钦定 $j$ 个位置为 $1$，容斥系数为 $(-1)^j\binom{i}{j}$。

此时要求前 $i-j$ 行 $i-j$ 列要求每行每列之和恰好为 $1$，后 $n-i$ 行 $n-i$ 列要求每行每列之和恰好为 $1$。

令 $a=i-j,b=n-i$，将其视为 $a+2b$ 个球放进 $a+b$ 个盒子，其中 $b$ 对球等价，$b$ 个盒子内部无标号，且不能同时选一对等价的球。

容斥选了 $k$ 对球放进 $k$ 个盒子，容斥系数为 $(-1)^k\binom{b}{k}^2k!$。

此时要求 $a+2(b-k)$ 个球任意放进 $a+(b-k)$ 个盒子内，答案为 $(a+2(b-k))!\times 2^{-(b-k)}\times 2^{-b}$。

时间复杂度 $O(n^3)$，空间复杂度 $O(n)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define N 1000
#define MAXN (N+5)
int n,Mod;
namespace Math{
    inline int md(int x){
        return x>=Mod?x-Mod:x;
    }
    inline void add(int &x,int k){
        x=md(x+k);
    }
    int Pow(int x,int y){
        int ans=1;
        while(y){
            if(y&1){
                ans=1ll*ans*x%Mod;
            }
            x=1ll*x*x%Mod;
            y>>=1;
        }
        return ans;
    }
    int fac[MAXN],ifac[MAXN];
    void init(){
        fac[0]=1;
        For(i,1,N){
            fac[i]=1ll*fac[i-1]*i%Mod;
        }
        ifac[N]=Pow(fac[N],Mod-2);
        dFor(i,N-1,0){
            ifac[i]=1ll*ifac[i+1]*(i+1)%Mod;
        }
    }
    inline int C(int n,int m){
        if(m>n||m<0||n<0) return 0;
        else return 1ll*fac[n]*ifac[m]%Mod*ifac[n-m]%Mod;
    }
}
using namespace Math;
int pw[MAXN];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>Mod;
    init();
    pw[0]=1;
    int I2=Pow(2,Mod-2);
    For(i,1,n){
        pw[i]=1ll*pw[i-1]*I2%Mod;
    }
    int ans=0;
    For(i,0,n){
        int sumj=0;
        For(j,0,i){
            int sumk=0;
            For(k,0,n-i){
                int now=1ll*C(n-i,k)%Mod*C(n-i,k)%Mod*fac[k]%Mod*
                    fac[i-j+2*(n-i-k)]%Mod*pw[n-i-k]%Mod;
                if(k&1) add(sumk,Mod-now);
                else add(sumk,now);
            }
            int now=1ll*sumk*pw[n-i]%Mod*C(i,j)%Mod;
            if(j&1) add(sumj,Mod-now);
            else add(sumj,now);
        }
        int now=1ll*sumj*C(n,i)%Mod;
        if(i&1) add(ans,Mod-now);
        else add(ans,now);
    }
    cout<<ans<<'\n';
    return 0;
}
```

:::
