昨天写了个 P9074 的神人调整法，本来以为已经够神人了结果第二天就自己手搓出来更神人的东西。

本文 $n,m$ 与题意相反。对于单个 $a$，考虑选其的 $x$ 的贡献系数，易知倒数第 $i$ 个的贡献系数是 $(-1)^{i+1}$。考虑 dp，经过一系列转化后变为：在数轴 $0\sim m$ 整点范围内移动，起点任意，每一步必须向左或向右走 $1$，第 $i$ 步向左走贡献 $a_i$ 向右走贡献 $-a_i$，求走到 $0$ 的路径贡献和最大值。

可以用脚写出来一个 $O(nm)$ 暴力 dp，考虑优化。由于位移一定在步数范围内，考虑每 $B$ 个分一块，快速完成单块的转移。对于前后 $2B$ 个直接跑暴力。对于中间的无需考虑范围限制，容易求出位移为 $q$ 时的贡献 $g_q$，转移为 $f_{p-q}+g_q\rightarrow f'_p$。

打表发现 $q$ 疑似有决策单调性，$B=5$ 的时候随机数据拍出来错了，但开大之后没拍出来。取一个合理一点的 $B$ 即可，洛谷 qoj loj 都过了，cf 卡不过去。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
namespace ax_by_c{
typedef long long ll;
constexpr ll llinf=1e18;
constexpr int N=3e5+5;
constexpr int B=1314;
inline ll frll(){ll f=1,n=0;char c=getchar();while(c<'0'||'9'<c){if(c=='-')f=-1;c=getchar();}while('0'<=c&&c<='9')n=n*10+c-48,c=getchar();return f*n;}
void wrll(ll x){if(x<0)return (void)(putchar('-'),wrll(-x));if(x>9)wrll(x/10);putchar(x%10+48);}
inline void chkmax(ll &x,ll y){x=x>y?x:y;}
int n,m;ll a[N];
ll f[N],ff[N];
ll g[N],gg[N];inline void BF(int il,int ir,int jl,int jr){
    rep(j,jl,jr)g[j]=f[j];g[jr+1]=-llinf;
    rep(i,il,ir){gg[jl]=g[jl+1]+a[i];rep(j,jl+1,jr)gg[j]=max(g[j+1]+a[i],g[j-1]-a[i]);rep(j,jl,jr)g[j]=gg[j];}
    rep(j,jl,jr)chkmax(ff[j],g[j]);
}
int len;ll aa[B+5],w[(B+5)*2];
void cdq(int l,int r,int lo,int ro){
    if(l>r||lo>ro)return ;
    int p=l+((r-l)>>1),mo=lo;
    rep(q,lo,ro)if(f[p-q]+w[q+B]>ff[p])ff[p]=f[p-q]+w[q+B],mo=q;
    cdq(l,p-1,lo,mo),cdq(p+1,r,mo,ro);
}
void slv(){
    m=frll(),n=frll();rep(i,1,n)a[i]=frll();
    rep(j,0,m)f[j]=0;
    for(int cl=1,cr=min(cl+B-1,n);cl<=n;cl=cr+1,cr=min(cl+B-1,n)){
        len=cr-cl+1;rep(i,cl,cr)aa[i-cl+1]=a[i];sort(aa+1,aa+1+len);
        w[-len+B]=0;rep(i,1,len)w[-len+B]+=aa[i];
        for(int p=-len,i=1;p<len;p+=2,i++)w[p+1+B]=-llinf,w[p+2+B]=w[p+B]-aa[i]*2;
        rep(j,0,m)ff[j]=-llinf;
        cdq(len,m-len,-len,len);
        BF(cl,cr,0,min(len*2,m)),BF(cl,cr,max(m-len*2,0),m);
        rep(j,0,m)f[j]=ff[j];
    }
    wrll(f[0]),putchar('\n');
}
void main(){
    int T;T=frll();
    while(T--)slv();
}
}
int main(){
    auto _Tst=TIME;
    ax_by_c::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tst<<'\n';
    return 0;
}
/*
ulimit -s 262144
g++ -O2 -std=c++14 -static A.cpp -o A.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o A.exe
./A.exe
*/
```
:::
