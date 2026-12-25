### 鲜花

题解通道居然没有关，那我来水一发（

## 分析

首先，这一题的最大值在 $10^{23}$ 左右，因此可以暴力 CRT 合并，但是这种方法一共要做 9 次 NTT，效率是极低的。但是 FFT 精度又不够，因此我们可以拆系数，具体的，假设我们需要计算 $A(x)\times B(x)$，令 $m=\sqrt{p}$，构造多项式：
$$
A(x)=F_0(x)\cdot m+F_1(x)\\
B(x)=G_0(x)\cdot m+G_1(x)
$$
所以，
$$
A(x)\times B(x)=F_0(x)G_0(x)\cdot m^2+(F_0(x)G_1(x)+F_1(x)G_0(x))\cdot m+F_1(x)G_1(x)
$$
因此我们只需要算这四个东西的卷积就可以啦！

~~什么叫算四次卷积要 12 次 FFT~~

认真看一下好像并不需要算这么多，$F_0(x),G_0(x),F_1(x),G_1(x)$ 的点值我们只需要算一次就好了，然后我们将他们两两相乘，这样只需要 8 次 FFT 就可以啦！

但是这样还没有结束，我们发现上述多项式的系数都是实数，虚数部分是没有用到的，因此这启发我们将两次 FFT 变成一次。具体的，我们令：
$$
P(x)=F_0(x)+iF_1(x)\\
Q(x)=F_0(x)-iF_1(x)
$$
将 $P(x)$ 变为点值表示之后，我们可以 $O(n)$ 的得到 $Q(x)$ 的点值表示，简单推一下式子，设：
$$
F_0(a+bi)=\alpha_0+i\alpha_1\\
F_1(a+bi)=\beta_0+i\beta_1
$$
于是：
$$
F_0(a-bi)=\alpha_0-i\alpha_1\\
F_1(a-bi)=\beta_0-i\beta_1\\
Q(a+bi)=\alpha_0+\beta_1+i(\alpha_1-\beta_0)\\
P(a-bi)=\alpha_0-\beta_1-i(\alpha_1+\beta_0)\\
$$

~~这么简单的式子有必要推吗。~~

现在我们用了两次 FFT 得到了 $F_0(x),F_1(x),G_0(x),G_1(x)$ 的点值表示，考虑到多项式的卷积虚部为 $0$，我们再次使用上述操作，令：
$$
P(x)=F_0(x)G_0(x)+iF_0(x)G_1(x)\\
Q(x)=F_1(x)G_0(x)-iF_1(x)G_1(x)
$$
对 $P(x),Q(x)$ 各做一次 FFT，我们就得到了 4 个多项式的卷积。

## 代码

```cpp
#include "complex"
#include "cmath"
#include "iostream"
#include "vector"
#include "algorithm"
using namespace std;
typedef complex<double> cmpx;
const int maxn=4e5+5;
inline long long In(cmpx y) {
    double x=y.real();
    return x<0?(x-0.5):(x+0.5);
}
struct Poly {
    static int R[maxn],N;
    static cmpx Wn[maxn];
    vector<cmpx> F; int n;
    cmpx& operator [](const int x) {return F[x];} 
    inline void resize(const int n) {this->n=n; F.resize(n); F.shrink_to_fit();}
    inline void setN(const int n) {
        N=1; int pw=0;
        for(;N<n;N<<=1) ++pw;
        for(int i=0;i<N;++i) {
            Wn[i]=cmpx(cos(2*M_PI/N*i),sin(2*M_PI/N*i));
            R[i]=R[i>>1]>>1|(i&1)<<(pw-1);
        }
    } 
    inline void FFT(bool op) {
        for(int i=0;i<N;++i) if(R[i]>i) swap(F[R[i]],F[i]);
        for(int l=2;l<=N;l<<=1) {
            int g=(op?N/l:N-N/l);
            for(int i=0;i<N;i+=l) {
                for(int j=0,gn=0;j<l/2;++j,gn=(gn+g)%N) {
                    cmpx x=F[i+j],y=Wn[gn]*F[i+j+l/2];
                    F[i+j]=x+y;
                    F[i+j+l/2]=x-y;
                }
            }
        }
        if(op) for(cmpx& x:this->F) x/=N;
    }
    friend inline void chan(Poly& a,Poly& b) {
        a.FFT(0);
        b[0]=conj(a[0]);
        for(int i=1;i<N;++i) b[i]=conj(a[N-i]);
        for(int i=0;i<N;++i) {
            cmpx x=a[i]+b[i],y=a[i]-b[i];
            a[i]=cmpx(x.real()/2,x.imag()/2);
            b[i]=cmpx(y.imag()/2,y.real()/-2);
        }
    }
    friend Poly mul(Poly F,Poly G,const int P) {
        Poly F0,G0;
        int u=sqrt(P)+1;
        for(int i=0;i<F.n;++i) {
            int x=F[i].real();
            F[i]=cmpx(x/u,x%u);
            // F[i]=cmpx(x>>15,x&(1<<16)-1);
        }
        for(int i=0;i<G.n;++i) {
            int x=G[i].real();
            G[i]=cmpx(x/u,x%u);
            // G[i]=cmpx(x>>15,x&(1<<16)-1);
        }
        int len=F.n+G.n-1;
        F.setN(len); F.resize(N); G.resize(N);
        F0.resize(N); G0.resize(N);
        chan(F,F0); chan(G,G0);
        for(int i=0;i<N;++i) {
            F[i]=F[i]*G[i]+cmpx(0,1)*F[i]*G0[i];
            F0[i]=F0[i]*G[i]+cmpx(0,1)*F0[i]*G0[i];
        }
        F.FFT(1); F0.FFT(1);
        for(int i=0;i<N;++i) {
            long long a=In(F[i].real())%P+P,b=In(F[i].imag())%P+P,
            c=In(F0[i].real())%P+P,d=In(F0[i].imag())%P+P;
            F[i]=(u*u*a%P+u*(b+c)%P+d)%P;
        }
        F.resize(len);
        return F;
    }
}f,g;
int Poly::R[maxn]={0},Poly::N=0;
cmpx Poly::Wn[maxn]={0};
int main() {
    // freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    int n,m,p; cin>>n>>m>>p; ++n,++m;
    f.resize(n); g.resize(m);
    for(int i=0,x;i<n;++i) {
        cin>>x;
        f[i]=cmpx(x%p,0);
    }
    for(int i=0,x;i<m;++i) {
        cin>>x;
        g[i]=cmpx(x%p,0);
    }
    f=mul(f,g,p);
    for(int i=0;i<f.n;++i) cout<<int(f[i].real())<<" ";
    return 0;
}
```
