# Sol
首先，乘法可以通过对数运算转换为加法。这样可以把这道题变化为一个经典套路。

由于要取模，我们需要保证范围内每个数的对数唯一，显然可以使用原根为底数。找原根暴力判即可。

定义 $ans_{i,j}$ 表示选 $i$ 个和为 $j$ 的答案，不难想到 $ans_i$ 可以由 $ans_{i-1}$ 卷积而来。卷积部分是最基本的，这里就不放多余的公式了。

但 $n$ 有 $10^9$ 欸，所以不能一层一层卷了，考虑倍增法，$ans_{i,j}$ 表示选 $2^i$ 个和为 $j$ 的答案。使用 FFT/NTT 优化卷积转移即可。

最后复杂度 $O(m\log n\log m)$。

# Code
```cpp
const int N=8005,M=8005,T=35;

int n,m,x,s,G;
int tcnt[M],lg[M];
inline bool check(int i){
    repl(i,0,m)tcnt[i]=0;
    mint r(1,m);
    repl(j,0,m-1){
        ++tcnt[r.x];
        if(tcnt[r.x]>1)return 0;
        r*=i;
    }
    return 1;
}
inline void init(){
    repl(i,2,m)if(check(i)){G=i;break;}
    mint r(1,m);
    repl(j,0,m-1)lg[r.x]=j,r*=G;
}

namespace NTT{
    const mint p=0,g=3,gi=334845270;
    typedef vec<mint> poly;
    vec<int> r;
    void ntt(int lim,poly &a,int type){
        a.resize(lim);
        repl(i,0,lim)if(i<r[i])swap(a[i],a[r[i]]);
        for(int mid=1;mid<lim;mid<<=1){
            mint w1=((~type)?g:gi)^((p-1)/(mid<<1));
            for(int j=0;j<lim;j+=(mid<<1)){
                mint w=1;
                repl(k,0,mid){
                    mint x=a[j+k],y=w*a[j+mid+k];
                    a[j+k]=x+y;
                    a[j+mid+k]=x-y;
                    w=w*w1;
                }
            }
        }
    }
    poly operator*(poly a,poly b){
        int lim=1,l=0,len=a.size()+b.size()-1;
        while(lim<a.size()+b.size())lim<<=1,l++;
        r.resize(lim);
        repl(i,0,lim)r[i]=(r[i>>1]>>1)|((i&1)<<(l-1));
        ntt(lim,a,1);ntt(lim,b,1);
        repl(i,0,lim)a[i]=a[i]*b[i];
        ntt(lim,a,-1);
        a.resize(len);
        mint inv=(mint)lim^(p-2);
        repl(i,0,a.size())a[i]*=inv;
        repl(i,m-1,a.size())a[i%(m-1)]+=a[i];
        a.resize(m-1);
        return a;
    }
    poly operator+(poly a,poly b){
        if(a.size()<b.size())a.resize(b.size());
        repl(i,0,b.size())a[i]=a[i]+b[i];
        return a;
    }
    poly operator-(poly a,poly b){
        if(a.size()<b.size())a.resize(b.size());
        repl(i,0,b.size())a[i]=a[i]-b[i]+p;
        return a;
    }
}
using namespace NTT;


int tt;
poly v[T];
poly ans;

inline void Main(){
    read(n,m,x,s);
    init();
    tt=__lg(n);
    v[0].resize(m-1);
    rep(i,1,s){
        int a;read(a);if(!a)continue;
        a=lg[a];
        ++v[0][a];
    }
    rep(t,1,tt)v[t]=v[t-1]*v[t-1];
    ans.resize(m-1);ans[0]=1;
    rep(t,0,tt)if(n&1<<t)ans=ans*v[t];
    put(ans[lg[x]]);
}
```
