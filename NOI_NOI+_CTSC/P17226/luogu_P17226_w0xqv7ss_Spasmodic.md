方便起见，下文称 $\text{QR}$ 为 $\bmod\, p$ 的非零二次剩余；$\text{NQR}$ 为 $\bmod\, p$ 的非零非二次剩余。下文中，一切 $(\frac{x}{p})$ 均表示 Legendre 符号。（底数不是 $p$ 的都是分数）

定义
$$
f(x)=\sum_{k\text{ is QR}}x^k=\sum_{k=1}^{p-1}\left(\frac{(\frac{k}{p})+1}{2}\right)x^k
$$
显然题目所求即为 $[x^n]f^k(x)\bmod(x^p-1)$。

不难想到 DFT，记 $p$ 次单位根 $\zeta$，因此上述即为
$$
\frac{1}{p}\sum_{x=0}^{p-1}f^k(\zeta^x)\zeta^{-nx}
$$
下考虑计算 $f(\zeta^y)$，而我们有
$$
\begin{aligned}
f(\zeta^y)&=\frac{1}{2}\sum_{x=1}^{p-1}\zeta^{xy}+\frac{1}{2}\sum_{x=0}^{p-1}\left(\frac{x}{p}\right)\zeta^{xy}\\
&=\begin{cases}\frac{p-1}{2}&y=0\\-\frac{1-G(y)}{2}&y>0
\end{cases}
\end{aligned}
$$
其中 $G(y)$ 即为著名的 Gauss 和：
$$
G(y)=\sum_{x=0}^{p-1}\left(\frac{x}{p}\right)\zeta^{xy}=\left(\frac{y}{p}\right)\sum_{x=0}^{p-1}\left(\frac{xy}{p}\right)\zeta^{xy}=\left(\frac{y}{p}\right)G(1)
$$
一个著名的性质是
$$G(1)^2=\left(\frac{-1}{p}\right)p$$
:::info[Proof]
$$
\begin{aligned}
G(1)^2&=\sum_{i,j}\left(\frac{ij}{p}\right)\zeta^{i+j}\\&=\sum_{i,j}\left(\frac{i/j}{p}\right)\zeta^{i+j}\\&=\sum_t\left(\frac{t}{p}\right)\sum_{j=1}^{p-1}\zeta^{j(1+t)}\\&=\sum_t\left(\frac{t}{p}\right)\sum_{j=0}^{p-1}\zeta^{j(1+t)}
\end{aligned}
$$
以上角标未注明的均为遍历 $1\sim p-1$。第三步利用交换求和号，将 $i/j$ 代换为了 $t$。

现在再固定 $t$，不难注意到只有在 $t=p-1$ 时关于 $j$ 的求和式表示为 $(\frac{-1}{p})p$，其余均为 $0$（因 $\zeta^{1+t}$ 为 $p$ 次单位根），因此有
$$
G(1)^2=\left(\frac{-1}{p}\right)p
$$
:::align{right}
$\square$
:::
因此我们有
$$
f(\zeta^j)=\begin{cases}\frac{p-1}{2}&j=0\\-\dfrac{1-(\frac{j}{p})G(1)}{2}&j>0
\end{cases}
$$
由此不难将所求化简为：
$$
\text{ans}=\frac{1}{p}\left[\left(\frac{p-1}{2}\right)^k+\sum_{x=1}^{p-1}\left(-\dfrac{1-(\frac{x}{p})G(1)}{2}\right)^k\zeta^{-nx}\right]
$$
令
$$
A=\frac{-1+G(1)}{2},B=\frac{-1-G(1)}{2}
$$
则
$$
\text{ans}=\frac{1}{p}\left[\left(\frac{p-1}{2}\right)^k+A^k\sum_{x\text{ is QR}}\zeta^{-nx}+B^k\sum_{x\text{ is NQR}}\zeta^{-nx}\right]
$$
如此分类后又变成关于二次剩余分类的两个多项式，因此想到故技重施。
+ Case 1.$n=0$

此时即有
$$
\text{ans}=\frac{1}{p}\left[\left(\frac{p-1}{2}\right)^k+A^k\frac{p-1}{2}+B^k\frac{p-1}{2}\right]
$$
+ Case 2.$n\neq 0$

此时即有
$$
\begin{aligned}
\text{ans}&=\frac{1}{p}\left[\left(\frac{p-1}{2}\right)^k+A^k\sum_{x}\frac{(\frac{x}{p})+1}{2}\zeta^{-nx}+B^k\sum_{x}\frac{1-(\frac{x}{p})}{2}\zeta^{-nx}\right]\\
&=\frac{1}{p}\left[\left(\frac{p-1}{2}\right)^k+A^k\frac{-1+(\frac{-n}{p})G(1)}{2}+B^k\frac{-1-(\frac{-n}{p})G(1)}{2}\right]
\end{aligned}
$$
注意到答案一定是个整数，所以我们实际上不关心 $G(1)$ 取正还是负，只需维护一个扩域就可以了。

于是这样就做完了……吗？

并不！事实上，该做法适用于 $p\neq 998244353$ 的情形，对于 $p=998244353$ 时，不能直接计算上式（因为显而易见的，出现了 $\frac{1}{p}$），我们需要进行特判。

此时有 $p\equiv 1\pmod 4$，因此 $G=\pm\sqrt p$，因此 $A,B=\dfrac{-1\pm\sqrt p}{2}$，现在计算 $A^k+B^k$：（后面将会看到意义）
$$
A^k+B^k=2\left(-\frac{1}{2}\right)^k\sum_j p^j\dbinom{k}{2j}\equiv 2\left(-\frac{1}{2}\right)^k\left[1+\dbinom{k}{2}p\right]\pmod {p^2}
$$
回到原题，下进行分类：
+ Case 1. $n=0$

此时即有
$$
\begin{aligned}
\text{ans}&=\frac{1}{p}\left[\left(\frac{p-1}{2}\right)^k+A^k\frac{p-1}{2}+B^k\frac{p-1}{2}\right]\\
&\equiv\frac{1}{p}\left(-\frac{1}{2}\right)^k\left[1-kp+(p-1)\left(1+\dbinom{k}{2}p\right)\right]\\
&\equiv \left(-\frac{1}{2}\right)^{k+1}(k+2)(k-1)\pmod p
\end{aligned}
$$
最后一步只需简单展开即可。
+ Case 2. $n\text{ is QR}$

此时 $(\frac{-n}{p})=1$，有：
$$
\begin{aligned}
\text{ans}&=\frac{1}{p}\left[\left(\frac{p-1}{2}\right)^k+A^{k+1}+B^{k+1}\right]\\
&\equiv\frac{1}{p}\left(-\frac{1}{2}\right)^k\left[1-kp-1-\dbinom{k}{2}p\right]\\
&=\frac{1}{p}\left(-\frac{1}{2}\right)^{k+1}k(k+3)\pmod p
\end{aligned}
$$
+ Case 3. $n\text{ is NQR}$

此时 $(\frac{-n}{p})=-1$，有：
$$
\begin{aligned}
\text{ans}&=\frac{1}{p}\left[\left(\frac{p-1}{2}\right)^k+A^kB+B^kA\right]\\
&=\frac{1}{p}\left[\left(\frac{p-1}{2}\right)^k+\frac{1-p}{4}(A^{k-1}+B^{k-1})\right]\\
&\equiv\frac{1}{p}\left(-\frac{1}{2}\right)^{k}\left[1-kp-(1-p)\left(1-\dbinom{k-1}{2}p\right)\right]\\
&=\frac{1}{p}\left(-\frac{1}{2}\right)^{k+1}(k-1)k\pmod p
\end{aligned}
$$
其中用到了
$$
A^kB+B^kA=AB(A^{k-1}+B^{k-1})=\frac{1-p}{4}(A^{k-1}+B^{k-1})
$$
综上所述，我们终于完成了本题的理论推导。但由于 $Q\log k$ 被卡掉了，因此对于 $A,B$ 的幂次计算，可以用光速幂预处理。但由于二次剩余不能 $o(p)-O(1)$ 的做（起码我不会），因此 $p$ 上的 $\log$ 是省不掉的。设光速幂块长设计为 $\sqrt[t]k$，则总复杂度为
$O(t\sqrt[t]k+Q(t+\log p))$。
```cpp
#include<bits/stdc++.h>
#include<cassert>
#define rep(i,a,b) for(int i=a;i<=b;i++)
#define Rep(i,a,b) for(int i=a;i>=b;i--)
using namespace std;
typedef long long ll;
const unsigned P=998244353;
void add(int &x,int y){
    x+=y;
    if(x>=P) x-=P;
}
int inc(int x){
    if(x>=P) x-=P;
    return x;
}
int dec(int x){
    if(x<0) x+=P;
    return x;
}
int qpow(int a,int b,int p=P){
    int res=1;
    while(b){
        if(b&1) res=1ll*res*a%p;
        a=1ll*a*a%p;
        b>>=1;
    }
    return res;
}
int legendre(int a,int p){
    return qpow(a,(p-1)/2,p);
}
int q,p,n,G;
ll k;
//ans=\frac{1}{p}[(\frac{p-1}{2})^k+\sum_{x=1}^{p-1}(\frac{-1+(x/p)G}{2})^k\zeta^{-xn}]
//G^2=(-1)^{(p-1)/2}p
//define A ((-1+G)/2) B ((-1-G)/2)
//n=0:ans=\frac{1}{p}[(\frac{p-1}{2})^k+\sum_{x=1}^{p-1}(\frac{-1+(x/p)G}{2})^k]=\frac{1}{p}[(\frac{p-1}{2})^k+(p-1)/2*(A^k+B^k)]
//n neq 0:ans=\frac{1}{p}[((p-1)/2)^k+A^k*\frac{-1+(-n/p)G}{2}+B^k*\frac{-1-(-n/p)G}{2}]
struct cp{
    int x,y;
    cp(int x=0,int y=0):x(x),y(y) {}
};
cp operator+(cp a,cp b){
    return {inc(a.x+b.x),inc(a.y+b.y)};
}
cp operator-(cp a,cp b){
    return {dec(a.x-b.x),dec(a.y-b.y)};
}
cp operator*(cp a,int b){  
    return {1ll*a.x*b%P,1ll*a.y*b%P};
}
cp operator*(cp a,cp b){
    return {inc(1ll*a.x*b.x%P+1ll*G*a.y%P*b.y%P),inc(1ll*a.x*b.y%P+1ll*a.y*b.x%P)};
}
const int S=1<<15;
cp pwA[4][S+5],pwB[4][S+5];
int pw[4][S+5];
int qpow(ll k){
    int res=1;
    rep(i,0,3){
        res=1ll*res*pw[i][k%S]%P;
        k/=S;
    }
    return res;
}
cp qpowA(ll k){
    cp res=cp(1,0);
    rep(i,0,3){
        res=res*pwA[i][k%S];
        k/=S;
    }
    return res;
}
cp qpowB(ll k){
    cp res=cp(1,0);
    rep(i,0,3){
        res=res*pwB[i][k%S];
        k/=S;
    }
    return res;
}

//recall ans=\frac{1}{p}[(\frac{p-1}{2})^k+\sum_{x=1}^{p-1}(\frac{-1+(x/p)G}{2})^k\zeta^{-xn}] G^2=(-1)^{(p-1)/2}p
//now p=P then G^2=p
//A=(-1+sqrtP)/2 B=(-1-sqrtP)/2
//A^k+B^k=2/2^k*\sum_j C(k,2j)*(-1)^{k-2j}*p^j\equiv 2*(-1/2)^k*(C(k,0)+C(k,2)*p+p^2*...)
//ask ans mod p
//n=0:ans=\frac{1}{p}[((p-1)/2)^k+(p-1)/2*(A^k+B^k)]=(-1/2)^(k+1)*(k-1)(k+2)
//n neq 0:ans=\frac{1}{p}[((p-1)/2)^k+A^k*\frac{-1+(-n/p)sqrtp}{2}+B^k*\frac{-1-(-n/p)sqrtp}{2}]
//n is qr:ans=\frac{1}{p}[((p-1)/2)^k+A^{k+1}+B^{k+1}]=
int main(){
    cin>>q>>p;
    if(p==998244353){
        int res=0;
        while(q--){
            cin>>k>>n;
            long long ans=qpow((p-1)/2,(k+1)%(P-1));
            if(n==0){
                ans=1ll*ans*(k%P-1)%P*(k%P+2)%P;
            }else if(legendre(n,p)==1){
                ans=1ll*ans*(k%P)%P*(k%P+3)%P;
            }else{
                ans=1ll*ans*(k%P)%P*((k+P-1)%P)%P;
            }
            ans=(ans%P+P)%P;
            res^=ans;
        }
        cout<<res<<endl;
        return 0;
    }
    int invp=qpow(p,P-2,P);
    G=(p%4==1?p%P:P-p%P);
    cp A=cp((P-1)/2,(P+1)/2),B=cp((P-1)/2,(P-1)/2);
    //光速幂
    
    pw[0][0]=1;
    rep(i,1,S)pw[0][i]=1ll*pw[0][i-1]*((p-1)/2)%P;
    int x=pw[0][S];
    pw[1][0]=1;
    rep(i,1,S)pw[1][i]=1ll*pw[1][i-1]*x%P;
    x=pw[1][S];
    pw[2][0]=1;
    rep(i,1,S)pw[2][i]=1ll*pw[2][i-1]*x%P;
    x=pw[2][S];
    pw[3][0]=1;
    rep(i,1,S)pw[3][i]=1ll*pw[3][i-1]*x%P;

    pwA[0][0]=pwB[0][0]={1,0};
    rep(i,1,S)pwA[0][i]=pwA[0][i-1]*A;
    rep(i,1,S)pwB[0][i]=pwB[0][i-1]*B;
    pwA[1][0]=pwB[1][0]=cp(1,0);
    A=pwA[0][S];
    B=pwB[0][S];
    rep(i,1,S)pwA[1][i]=pwA[1][i-1]*A;
    rep(i,1,S)pwB[1][i]=pwB[1][i-1]*B;
    A=pwA[1][S];
    B=pwB[1][S];
    pwA[2][0]=pwB[2][0]=cp(1,0);
    rep(i,1,S)pwA[2][i]=pwA[2][i-1]*A;
    rep(i,1,S)pwB[2][i]=pwB[2][i-1]*B;
    A=pwA[2][S];
    B=pwB[2][S];
    pwA[3][0]=pwB[3][0]=cp(1,0);
    rep(i,1,S)pwA[3][i]=pwA[3][i-1]*A;
    rep(i,1,S)pwB[3][i]=pwB[3][i-1]*B;
    int res=0;
    while(q--){
        cin>>k>>n;
        int ans;
        if(n==0){
            ans=(qpowA(k)+qpowB(k)).x;
            ans=1ll*ans*((p-1)/2)%P;
        }else{
            int f=legendre(p-n,p);
            if(f==p-1) f=-1;
            cp X=qpowA(k)*(cp){(P-1)/2,(P+f)/2}+qpowB(k)*(cp){(P-1)/2,(P-f)/2};
            ans=X.x;
        }
        add(ans,qpow(k));
        ans=1ll*ans*invp%P;
//          cout<<ans<<endl;
        res^=ans;
    }
    cout<<res<<"\n";
    return 0;
}
```
