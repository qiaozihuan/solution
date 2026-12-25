可以分成 $2$ 个部分：

- 分别对于 $m=2$ 以及 $m=3$ 求出关于 $n$ 的通项：$f_n=A\alpha^n + B\alpha^n$，也就是写出递推式，求出这四个未知数。
- 已知通项，进一步化简代数式子，直到复杂度可以接受。

先看 $m=2$，也就是拿 $1 \times 2$ 的长方形密铺 $2 \times n$ 的网格。

仅需要考虑 $2$ 种情况：在上下添加 $2$ 个 $\begin{bmatrix} X & X\end{bmatrix}$ 或者添加一个 $\begin{bmatrix} X \\ X\end{bmatrix}$ 就行。
不可能出现错位的情况，否则上下的奇偶性不同，也就无解。

递推式可以写成 $f_0=1,f_1=1,f_i=f_{i-1}+f_{i-2}$，是斐波那契数列。

写出特征方程：$1-x-x^2=0$，解得 $\begin{cases}x_1= \frac{1+\sqrt 5}{2}\\ x_2 = \frac{1-\sqrt 5}{2}\end{cases}$。

设通项为 $f_n=Ax_1^n+Bx_2^n$，代入 $f_0=f_1=1$ 可得通项为：
        
$$f_n=\frac{5+\sqrt 5}{10}\left(\frac{1+\sqrt 5}{2}\right)^n+\frac{5-\sqrt 5}{10}\left(\frac{1-\sqrt 5}{2}\right)^n$$

因此四个未知数可以得出。但是 $\sqrt 5$ 在模 $998244353$ 意义下不存在，所以我们需要定义一个 $a+b\sqrt 5$ 的结构体，就跟复数一样。

接下来看 $m=3$。首先如果 $n$ 是奇数一定无解，因为网格总数是奇数。因此可以先令 $n \leftarrow \frac{n}{2}$。

首先有 $3$ 种结构比较基础，它们可以填充 $2 \times 3$ 的网格。

$\begin{bmatrix}
            a & a \\ b & b \\ c & c
        \end{bmatrix}$，$\begin{bmatrix}
            a & b \\ a & b \\ c & c
        \end{bmatrix}$，$\begin{bmatrix}
            a & a \\ b & c \\ b & c
        \end{bmatrix}$。

其次存在如图所示的不断错位延伸的结构，我们称其为**特殊结构**。这种结构共有 $2$ 种，如图所示：

$\begin{bmatrix} a_1 & a_1 & a_2 & a_2 & a_3 & \cdots & a_k & a_k \\
                         b   & p_1 & p_1 & p_2 & p_2 & \cdots & p_{k-1} & c \\
                         b   & q_1 & q_1 & q_2 & q_2 & \cdots & q_{k-1} & c\end{bmatrix}$。其中 $a_1,a_1,a_2,a_2,\cdots,a_k,a_k$ 链在下方的还对应一种情况。

现在我们想要求 $g_n$ 表示通项，考虑枚举“特殊结构”的起始位置，有：$g_n = 3g_{n-1}+2\sum\limits_{j=0}^{n-2}g_{n-2}$，因此四个未知数都可以得到了。

接下来求 $g_n = 3g_{n-1}+2\sum\limits_{j=0}^{n-2}g_{j}$ 的通项。从这个递推式可以知道 $g_{n-1}=3g_{n-2}+2\sum\limits_{j=0}^{n-3}g_j$。

两个式子作差，可以得到 $g_n-g_{n-1}=3g_{n-1}+2g_{n-2}-3g_{n-2}$，因此有 $g_n=4g_{n-1}-g_{n-2}$，边界为 $g_0=1,g_1=3$。
    
特征方程为 $x^2-4x+1=0$，特征根为 $\begin{cases} x_1=2+\sqrt 3 \\ x_2 = 2 -\sqrt 3\end{cases}$。

通项为 $g_n=Ax_1^n+Bx_2^n$，代入 $g_0=1,g_1=3$ 得 $\begin{cases} A=\frac{3 + \sqrt 3}{6} \\ B= \frac{3 - \sqrt 3}{6}\end{cases}$。

所以 $g_n=\frac{3+\sqrt 3}{6}(2 +\sqrt 3)^n+\frac{3 -\sqrt 3}{6}(2 - \sqrt 3)^n$。

现在考虑化简所求式子，设 $f_n=A\alpha^n+B\beta^n$。

$$\begin{aligned}
            \sum_{n=l}^r \binom{f_n}{k} &= \sum_{n=l}^r \frac{f_n!}{(f_n-k)!k!}
            =\frac{1}{k!}\sum_{n=l}^r f_n^{\underline{k}}
            \\&= \frac{1}{k!} \sum_{n=l}^r \sum_{i=0}^k \begin{bmatrix}k \\ i\end{bmatrix}(-1)^{k-i} (A \alpha^n + B \beta^n)^i \text{   (下降幂转普通幂)}
            \\&= \frac{1}{k!} \sum_{n=l}^r \sum_{i=0}^k \begin{bmatrix}k \\ i\end{bmatrix}(-1)^{k-i} \sum_{j=0}^i \binom{i}{j} (A \alpha^n)^j(B \beta^n)^{i-j}
            \\&=\frac{1}{k!} \sum_{i=0}^k \begin{bmatrix}k \\ i\end{bmatrix}(-1)^{k-i} \sum_{j=0}^i \binom{i}{j} A^jB^{i-j} \sum_{n=l}^r (\alpha^j \beta^{i-j})^n
\end{aligned}$$

发现最后一个和式就是一个等比数列求和，**注意特判公比为 $1$ 的情况！**，预处理第一类斯特林数，时间复杂度 $O(k^2 \log n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
constexpr ll modd=998244353;
ll I,T,m,S[505][505],C[505][505];
struct sqr{
    ll a,b;
    //a+b\sqrt{I}
    sqr(){
        a=b=0;
    }
    sqr(ll x,ll y){
        a=x,b=y;
    }
}A[505],B[505],alp[505],bet[505];
inline ll ksm(ll a,ll b){
    ll ret=1;
    while(b){
        if(b&1)ret=(ret*a)%modd;
        a=(a*a)%modd;
        b>>=1;
    }
    return ret%modd;
}
inline sqr operator +(sqr x,sqr y){
    return {(x.a+y.a)%modd,(x.b+y.b)%modd};
}
inline sqr operator -(sqr x,sqr y){
    return {(x.a-y.a)%modd,(x.b-y.b)%modd};
}
inline sqr operator *(sqr x,ll y){
    return {(x.a*y)%modd,(x.b*y)%modd};
}
inline sqr operator *(sqr x,sqr y){
    return {(x.a*y.a%modd+x.b*y.b*I%modd)%modd,(x.a*y.b+x.b*y.a)%modd};
}
inline sqr operator /(sqr x,ll y){
    return x*ksm(y%modd,modd-2);
}
inline sqr operator /(sqr x,sqr y){
    return x*((sqr){y.a,-y.b})/(y.a*y.a%modd-I*y.b%modd*y.b%modd);
}
inline sqr qpow(sqr a,ll b){
    sqr ret=(sqr){1,0};
    while(b){
        if(b&1)ret=(ret*a);
        a=(a*a);
        b>>=1;
    }
    return ret;
}
void init(){
    A[0]=(sqr){1,0};
    B[0]=(sqr){1,0};
    alp[0]=(sqr){1,0};
    bet[0]=(sqr){1,0};
    if(m==2){
        I=5;
        A[1]=((sqr){5,1})/10;
        B[1]=((sqr){5,-1})/10;
        alp[1]=((sqr){1,1})/2;
        bet[1]=((sqr){1,-1})/2;
    }else{
        I=3;
        A[1]=((sqr){3,1})/6;
        B[1]=((sqr){3,-1})/6;
        alp[1]=((sqr){2,1});
        bet[1]=((sqr){2,-1});
    }
    for(int i=2;i<505;i++){
        A[i]=A[i-1]*A[1];
        B[i]=B[i-1]*B[1];
        alp[i]=alp[i-1]*alp[1];
        bet[i]=bet[i-1]*bet[1];
    }
    S[0][0]=C[0][0]=1;
    for(ll i=1;i<505;i++){
        S[i][0]=0;
        C[i][0]=1;
        for(ll j=1;j<505;j++){
            S[i][j]=(i-1)*S[i-1][j]%modd+S[i-1][j-1];
            if(S[i][j]>=modd)S[i][j]-=modd;
            C[i][j]=C[i-1][j]+C[i-1][j-1];
            if(C[i][j]>=modd)C[i][j]-=modd;
        }
    }
}
sqr calsum(ll l,ll r,sqr x){
    if(x.a==1 && x.b==0){
        //注意原本的数列可能不是等比数列
        return (sqr){(r-l+1)%modd,0};
    }else{
        return (qpow(x,r+1)-qpow(x,l))/(x-((sqr){1,0}));   
    }
}
void solve(){
    ll l,r,k,fac=1,L,R;
    cin>>l>>r>>k;
    if(m==3){
        L=(l>>1)+(l&1);
        R=(r>>1);
    }else{
        L=l,R=r;
    }
    sqr ans={0,0};
    for(ll i=0;i<=k;i++){
        sqr add={0,0};
        for(int j=0;j<=i;j++){
            add=add+(A[j]*B[i-j]*calsum(L,R,alp[j]*bet[i-j])*C[i][j]);
        }
        ans=ans+(add*S[k][i])*(((k-i)&1)?modd-1:1);
        if(i!=0)fac=(fac*i)%modd;
    }
    cout<<((ans.a*ksm(((r-l+1)%modd*fac)%modd,modd-2)%modd+modd)%modd)<<"\n";
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>T>>m;
    init();
    while(T--){
        solve();
    }
    return 0;
}
```
