怎么没想到这样容斥，高妙。

原题相当于：

> 求大小 $n\times n$，每行每列都恰好两个 $1$ 的 $0/1$ 矩阵，且 $A_{x,x}=0$。

第一步容斥不难，对 $A_{x,x}=0$ 的条件容斥，设有 $i$ 个 $x$ 满足 $A_{x,x}=1$，剩下可以任意。容斥+钦定的系数为 $(-1)^i\binom{n}{i}$。此时题目变成：

> 求大小 $n\times n$，前 $i$ 行、$i$ 列都恰好一个 $1$，后 $n-i$ 行、$n-i$ 列都恰好两个 $1$，且 $\forall 1\le x\le i$ 有 $A_{x,x}=0$ 的 $0/1$ 矩阵方案数。

坏了，怎么更复杂了。

于是第二步容斥，对“$\forall 1\le x\le i$ 有 $A_{x,x}=0$ ”容斥，钦定其中 $j$ 个填了 $1$，容斥+钦定的系数为 $(-1)^j\binom{i}{j}$。此时发现这 $j$ 个行列都没用了！令 $a=i-j,b=n-i$，此时题目变成：

> 求大小 $(a+b)\times (a+b)$，前 $a$ 行、$a$ 列都恰好一个 $1$，后 $b$ 行、$b$ 列都恰好两个 $1$ 的 $0/1$ 矩阵方案数。

把列下面的元素看成球，每行看成箱子，则进一步转化：

> 有 $a+2b$ 个球（其中恰 $b$ 对互不区分），放到 $a+b$ 个有标号箱子，前 $a$ 个箱子各放一个球，后 $b$ 个箱子各放两个球。条件：互不区分的 $b$ 对不能同时在一个箱子。

因为后 $b$ 个箱子内部的球没有顺序，所以乘上 $\frac{1}{2^b}$ 的系数，直接变成给所有球排个顺序挨个放入了。考虑转化后的问题：

第三步容斥，对于“互不区分的 $b$ 对不能同时在一个箱子”容斥，钦定 $k$ 对放在了一个箱子。选取这些球对、箱子，然后配对，系数为 $(-1)^k\binom{b}{k}^2k!$。

然后删掉他们，剩下所有球可以随便排，剩下的每对内部无顺序，方案数 $(a+2(b-k))!\frac{1}{2^{b-k}}$。

将上述所有枚举连在一起得到答案，时间复杂度 $O(n^3)$。

::::info[code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,MOD,C[1505][1505],fac[1505],pw[1505];
int calc(int a,int b){
    int res=0;
    for(int i=0,op=1;i<=b;i++,op=MOD-op) res=(res+C[b][i]*C[b][i]%MOD*fac[i]%MOD*op%MOD*pw[b-i]%MOD*fac[a+2*(b-i)])%MOD;
    return res*pw[b]%MOD;
}
signed main(){
    cin>>n>>MOD;
    pw[0]=1,pw[1]=(MOD+1)/2;for(int i=2;i<=3*n;i++) pw[i]=pw[i-1]*pw[1]%MOD;
    fac[0]=1;for(int i=1;i<=3*n;i++) fac[i]=fac[i-1]*i%MOD;
    for(int i=0;i<=3*n;i++){
        C[i][0]=1;
        for(int j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%MOD;
    }
    int ans=0;
    for(int i=0,opi=1;i<=n;i++,opi=MOD-opi)for(int j=0,opj=1;j<=i;j++,opj=MOD-opj)
        ans=(ans+C[n][i]*C[i][j]%MOD*opi%MOD*opj%MOD*calc(i-j,n-i))%MOD;
    cout<<ans;
    return 0;
}
```

::::
