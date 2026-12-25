萌萌题。

考虑行向列连边，相当于规定左边有 $n$ 个点，右边有 $m$ 个点，求满足无重边，且每个点度数在 $[1,2]$ 的方案数。

枚举左边有 $j$ 个二度点，相当于将 $n+j$ 个球分到 $m$ 个盒子里，每个盒子里有 $1/2$ 个球。设 $g_{n,m}$ 为总共 $n$ 个球放到 $m$ 个盒子里的方案数，有 
$$g_{n,m}=n\times g_{n-1,m-1}+\frac{n(n-1)}{2}\times g_{n-2,m-1}$$

那么贡献为 $\frac{g_{n+j,m}}{2^j}$，因为同一左部点代表的球本质相同。

但是这样算可能有重边，考虑枚举重边个数 $i$，那么答案为:

$$\sum_{i=0}^n\binom{n}{i}\binom{m}{i}i!(-1)^i\sum_{j=0}^{n-i}\frac{1}{2^{j+i}}\binom{n-i}{j}g_{n-i+j,m}$$

复杂度 $O(n^2)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
inline int read(){
    char ch=getchar();
    while(!isdigit(ch) && ch!='-') ch=getchar();
    int x=0,ff=1; if(ch=='-') ff=-1,ch=getchar();
    while(isdigit(ch)) x=(x<<3) + (x<<1) + (ch^48),ch=getchar();
    return x*ff;
}
const int N=3e3+5,P=1e9+7,inv2=(P+1)/2;
int n,m,g[N*2][N],C[N][N],pw[N],pw2[N];
inline int F(int n,int m){ int s=0;
    for(int i=0;i<=n;i++) s=(s+1ll*C[n][i]*pw2[i]%P*g[n+i][m])%P;
    return s;
}
int main(){
    pw[0]=pw2[0]=1; for(int i=1;i<N;i++) pw[i]=1ll*pw[i-1]*i%P,pw2[i]=1ll*pw2[i-1]*inv2%P;
    for(int i=0;i<N;i++){
        C[i][0]=C[i][i]=1;
        for(int j=1;j<i;j++) C[i][j]=(C[i-1][j-1]+C[i-1][j])%P;
    }
    n=read(); m=read(); g[0][0]=1; int ans=0;
    for(int i=1;i<=2*n;i++)
        for(int j=1;j<=m;j++){
            int &s=g[i][j]; s=1ll*g[i-1][j-1]*i%P;
            if(i>1) s=(s+1ll*g[i-2][j-1]*(i*(i-1)/2))%P;
        }
    for(int i=0;i<=n && i<=m;i++) ans=(ans+1ll*C[n][i]*C[m][i]%P*pw[i]%P*pw2[i]%P*((i&1)?-1:1)*F(n-i,m-i))%P;
    ans=(ans%P+P)%P; printf("%d\n",ans);
    return 0;
}
```
