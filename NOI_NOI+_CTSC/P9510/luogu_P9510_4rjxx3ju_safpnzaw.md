### 引理

$\sum\limits^n_{i=1}\operatorname{fib}^2(i)=\operatorname{fib}(n)\operatorname{fib}(n+1)$，数学归纳法经典。

假设该式成立，则该式在 $n-1$ 时均成立，故 $\sum\limits^n_{i=1}\operatorname{fib}^2(i)=\left(\sum\limits^{n-1}_{i=1}\operatorname{fib}^2(i)\right)+\operatorname{fib}^2(n)=\operatorname{fib}(n-1)\operatorname{fib}(n)+\operatorname{fib}^2(n)=\operatorname{fib}(n)\cdot(\operatorname{fib}(n)+\operatorname{fib}(n-1))=\operatorname{fib}(n)\operatorname{fib}(n+1)$。

可推导出假设该式在 $n-1$ 时成立，在 $n$ 时也成立。

当 $n=2$ 时显然成立。

### 分析

把求的式子整理一下，得 $\sum\limits_{i=1}^n\operatorname{fib}(i)\cdot(f(i-2)+\operatorname{fib}^2(i)+\operatorname{fib}(i))=\sum\limits_{i=1}^n\operatorname{fib}(i)\cdot(\operatorname{fib}(i-2)\operatorname{fib}(i-1)+\operatorname{fib}^2(i)+\operatorname{fib}(i))=\sum\limits_{i=1}^n\operatorname{fib}(i)\operatorname{fib}(i-1)\operatorname{fib}(i-2)+\operatorname{fib}^3(i)+\operatorname{fib}^2(i)$。

把 $\operatorname{fib}(i-2)$ 用 $\operatorname{fib}(i)-\operatorname{fib}(i-1)$ 表示出来，得 $\sum\limits_{i=1}^n\operatorname{fib}(i)\operatorname{fib}(i-1)(\operatorname{fib}(i)-\operatorname{fib}(i-1))+\operatorname{fib}^3(i)+\operatorname{fib}^2(i)$。

把里面的展开，得 $\sum\limits_{i=1}^n\operatorname{fib}^2(i)\operatorname{fib}(i-1)-\operatorname{fib}(i)\operatorname{fib}^2(i-1)+\operatorname{fib}^3(i)+\operatorname{fib}^2(i)$。

提 $\operatorname{fib}^2(i)$，得 $\sum\limits_{i=1}^n\operatorname{fib}^2(i)\cdot(\operatorname{fib}(i-1)+\operatorname{fib}(i))-\operatorname{fib}(i)\operatorname{fib}^2(i-1)+\operatorname{fib}^2(i)$。

由斐波那契的定义，可得 $\sum\limits_{i=1}^n\operatorname{fib}^2(i)\operatorname{fib}(i+1)-\operatorname{fib}(i)\operatorname{fib}^2(i-1)+\operatorname{fib}^2(i)$。

把求和符号展开发现可以消除，得 $\operatorname{fib}^2(1)\operatorname{fib}(2)-\operatorname{fib}(1)\operatorname{fib}^2(0)+\operatorname{fib}^2(2)\operatorname{fib}(3)-\operatorname{fib}(2)\operatorname{fib}^2(1)+\dots+\operatorname{fib}^2(n)\operatorname{fib}(n+1)-\operatorname{fib}(n)\operatorname{fib}^2(n-1)+\sum\limits^n_{i=1}\operatorname{fib}^2(i)$。

中间相消，并把前面的 $\sum\limits^n_{i=1}\operatorname{fib}^2(i)=\operatorname{fib}(n)\operatorname{fib}(n+1)$ 代入，得 $\operatorname{fib}(1)\operatorname{fib}^2(0)+\operatorname{fib}^2(n)\operatorname{fib}(n+1)+\operatorname{fib}(n)\operatorname{fib}(n+1)$。

而题目中规定了当 $n<1$ 时，$\operatorname{fib}(n)=0$，故所求即为 $\operatorname{fib}^2(n)\operatorname{fib}(n+1)+\operatorname{fib}(n)\operatorname{fib}(n+1)=\operatorname{fib}(n)\operatorname{fib}(n+1)(\operatorname{fib}(n)+1)$。

这个式子用矩阵快速幂求斐波那契第 $n+1$ 项即可。

记得要循环展开，会快很多。

### 代码

```cpp
#include<bits/stdc++.h>
namespace fastIO{
    inline bool digit(register char c){return c>=48&&c<=57;}
    static char BUF[1000000],*P1=BUF,*P2=BUF,OBUF[1000000],*P3=OBUF;
    inline char gc(){return P1==P2&&(P2=(P1=BUF)+fread(BUF,1,1000000,stdin),P1==P2)?EOF:*P1++;}
    inline void pc(register char x){(P3-OBUF<1000000)?(*P3++=x):(fwrite(OBUF,P3-OBUF,1,stdout),P3=OBUF,*P3++=x);}
    template<typename item>inline void uread(register item&x){
        register char c;
        for(;!digit(c=gc()););
        for(x=c^48;digit(c=gc());)x=(x<<3)+(x<<1)+(c^48);
    }template<typename item>inline void read(register item&x){
        register char c;register bool f=0;
        for(;!digit(c=gc());)if(c==45)f=1;
        for(x=c^48;digit(c=gc());)x=(x<<3)+(x<<1)+(c^48);
        f&&(x=-x);
    }static char STACK[20];
    template<typename item>inline void uwrite(register item x){
        if(!x)return pc(48);
        register unsigned short len=0;
        for(;x;x/=10)STACK[len++]=x%10|48;
        for(;len--;)pc(STACK[len]);
    }template<typename item>inline void write(register item x){
        if(!x)return pc(48);
        if(x<0)pc(45),x=-x;
        register unsigned short len=0;
        for(;x;x/=10)STACK[len++]=x%10|48;
        for(;len--;)pc(STACK[len]);
    }inline void endl(){pc(10);}
    inline void space(){pc(32);}
    inline void close(){fwrite(OBUF,P3-OBUF,1,stdout);}
}using namespace fastIO;
using namespace std;
#define ll long long
int T,mod;ll n;
inline int MOD(int x){return x>=mod?x-mod:x;}
struct Matrix{int a[10][10];}qwq,base;
inline Matrix operator*(const Matrix&a,const Matrix&b){
    Matrix ret;memset(ret.a,0,sizeof ret.a);
    ret.a[0][0]=MOD(1ll*a.a[0][0]*b.a[0][0]%mod+1ll*a.a[0][1]*b.a[1][0]%mod);
    ret.a[0][1]=MOD(1ll*a.a[0][0]*b.a[0][1]%mod+1ll*a.a[0][1]*b.a[1][1]%mod);
    ret.a[1][0]=MOD(1ll*a.a[1][0]*b.a[0][0]%mod+1ll*a.a[1][1]*b.a[1][0]%mod);
    ret.a[1][1]=MOD(1ll*a.a[1][0]*b.a[0][1]%mod+1ll*a.a[1][1]*b.a[1][1]%mod);
    return ret;
}inline Matrix qpow(Matrix ret,Matrix a,ll b){
    for(;b;b>>=1,a=a*a)if(b&1)ret=ret*a;
    return ret;
}int main(){
    qwq.a[0][0]=qwq.a[0][1]=1,base.a[0][0]=base.a[0][1]=base.a[1][0]=1;
	read(T);
    while(T--){
        read(n),read(mod);
        Matrix ans=qpow(qwq,base,n-1);
        write(1ll*ans.a[0][0]*ans.a[0][1]%mod*(ans.a[0][1]+1)%mod),endl();
    }return close(),0;
}
```
