# Sol
我们考虑拆贡献，把贡献拆到每个点上。

首先 $(1,1)$ 点是没有贡献的。

常数 $c$ 略为复杂，我们先暂时忽略 $c$ 的影响，只考虑 $a,b$。

我们只对边界点进行分析即可（不考虑 $c$ 时非边界点无额外贡献），这里以左边界为例：

令当前点为 $(x,1)$，那么当前点产生贡献的路径其实就是 $(x,2)$ 到 $(n,n)$ 的路径。在一条路径上，会产生 $a^{n-1}b^{n-x}$ 的贡献，因为其必然右移 $n-1$ 次且必然下移 $n-x$ 次。路径的数量为 $\binom{2n-x-2}{n-2}$。你可以这么理解：共移动 $2n-x-2$ 次，在其中选 $n-2$ 次执行右移操作。不要忘了其初始贡献 $l_x$。

因此左边界点的贡献为：
$$
\sum_{i=2}^n l_i\binom{2n-i-2}{n-2}a^{n-1}b^{n-i}
$$

同理，上边界点的贡献为：
$$
\sum_{i=2}^n t_i\binom{2n-i-2}{n-2}a^{n-i}b^{n-1}
$$

接下来考虑 $c$，我们将 $c$ 的贡献拆分到各个非边界点上计算。通过类似的路径预算贡献思路，我们可以写出贡献：
$$
\sum_{i=2}^n\sum_{j=2}^nc\binom{2n-i-j}{n-i}a^{n-j}b^{n-i}
$$
值得注意的是，此处 $i,j$ 视具体实现而定，这里将 $j$ 视作横坐标的枚举，否则应互换 $a,b$ 的指数。

拆式子得：
$$
\begin{align*}
&\sum_{i=2}^n\sum_{j=2}^nc\frac{(2n-i-j)!}{(n-i)!(n-j)!}a^{n-j}b^{n-i}\\
=&\sum_{i=2}^n\sum_{j=2}^nc(2n-i-j)!\frac{b^{n-i}}{(n-i)!}\cdot\frac{a^{n-j}}{(n-j)!}
\end{align*}
$$

发现贡献中存在 $i+j$ 部分与 $i,j$ 独立部分，我们可以考虑将其转化为卷积形式：
$$
\sum_{x=4}^n\sum_{i=2}^n\sum_{j=2}^n\left[i+j=x\right]c(2n-x)!\frac{b^{n-i}}{(n-i)!}\cdot\frac{a^{n-j}}{(n-j)!}
$$

对 $\frac{b^{n-i}}{(n-i)!}$ 和 $\frac{a^{n-j}}{(n-j)!}$ 卷积即可。此处模数并不满足特殊性质，故使用 MTT。

这样我们就统计出了 $c$ 的贡献，将我们计算出的所有贡献相加即为答案。

# Code
```cpp
namespace MTT{
    int P=1e6+3;
    struct clx{
        flt x,y;
        clx(flt a=0,flt b=0){x=a,y=b;}
        inline clx operator+=(const clx &b){return x+=b.x,y+=b.y,*this;}
        friend inline clx operator+(clx a,clx b){return a+=b;}
        inline clx operator-=(const clx &b){return x-=b.x,y-=b.y,*this;}
        friend inline clx operator-(clx a,clx b){return a-=b;}
        inline clx operator*=(const clx &b){return *this=clx(x*b.x-y*b.y,x*b.y+y*b.x);}
        friend inline clx operator*(clx a,clx b){return a*=b;}
        inline clx operator!(){return clx(x,-y);}
    };
    typedef vec<ll> poly;
    typedef vec<clx> Poly;
    const flt Pi=acos(-1);
    vec<int> Rt;
    inline void fft(int lim,Poly &a,int type){
        repl(i,0,lim)if(i<Rt[i])swap(a[i],a[Rt[i]]);
        for(int mid=1;mid<lim;mid<<=1){
            clx w1(cos(Pi/mid),type*sin(Pi/mid));
            for(int j=0;j<lim;j+=(mid<<1)){
                clx w(1,0);
                repl(k,0,mid){
                    clx x=a[j+k],y=w*a[j+mid+k];
                    a[j+k]=x+y;
                    a[j+mid+k]=x-y;
                    w=w*w1;
                }
            }
        }
    }
    inline void operator*=(poly &x,poly y){
        int n=x.size(),m=y.size(),M=ceil(sqrt(P));
        int lim=1,l=0,len=n+m-1;
        while(lim<len)lim<<=1,l++;
        Rt.resize(lim);
        repl(i,0,lim)Rt[i]=(Rt[i>>1]>>1)|((i&1)<<(l-1));
        Poly p(lim),q(lim),s(lim),t(lim);
        x.resize(lim),y.resize(lim);
        repl(i,0,lim)p[i]=clx(x[i]/M,x[i]%M),q[i]=clx(y[i]/M,y[i]%M);
        fft(lim,p,1);fft(lim,q,1);
        repl(i,0,lim){
            clx ka=(p[i]+!p[i?lim-i:i])*clx(0.5,0);
            clx ba=(p[i]-!p[i?lim-i:i])*clx(0,-0.5);
            clx kb=(q[i]+!q[i?lim-i:i])*clx(0.5,0);
            clx bb=(q[i]-!q[i?lim-i:i])*clx(0,-0.5);
            s[i]=ka*kb+ka*bb*clx(0,1);
            t[i]=ba*kb+ba*bb*clx(0,1);
        }
        fft(lim,s,-1);fft(lim,t,-1);
        repl(i,0,lim){
            ll a=(ll)(s[i].x/lim+0.5)%P;
            ll b=(ll)(s[i].y/lim+0.5)%P;
            ll c=(ll)(t[i].x/lim+0.5)%P;
            ll d=(ll)(t[i].y/lim+0.5)%P;
            x[i]=a*M*M%P+(b+c)*M%P+d,x[i]%=P;
        }
        x.resize(len);
        for(auto &i:x)i=(i+P)%P;
    }
    inline void operator+=(poly &a,poly b){
        if(a.size()<b.size())a.resize(b.size());
        repl(i,0,b.size())a[i]=a[i]+b[i],a[i]%=P;
    }
    inline void operator-=(poly &a,poly b){
        if(a.size()<b.size())a.resize(b.size());
        repl(i,0,b.size())a[i]=a[i]-b[i]+P,a[i]%=P;
    }
    poly operator*(poly a,poly b){return a*=b,a;}
    poly operator+(poly a,poly b){return a+=b,a;}
    poly operator-(poly a,poly b){return a-=b,a;}
}using namespace MTT;

int n;
mint ans;
mint a,b,c,l[N],t[N];
mint jc[N<<1],iv[N<<1];
mint ma[N],mb[N];
#define C(n,m) (jc[n]*iv[m]*iv[(n)-(m)])

inline void Main(){
	read(n,a,b,c);
	rep(i,1,n)read(l[i]);
	rep(i,1,n)read(t[i]);
	jc[0]=1;
	rep(i,1,n<<1)jc[i]=jc[i-1]*i;
	iv[n<<1]=1/jc[n<<1];
	per(i,n<<1,1)iv[i-1]=iv[i]*i;
	ma[0]=mb[0]=1;
	rep(i,1,n)ma[i]=ma[i-1]*a,mb[i]=mb[i-1]*b;
	rep(i,2,n)ans+=l[i]*C(n-2+n-i,n-2)*ma[n-1]*mb[n-i];
	rep(i,2,n)ans+=t[i]*C(n-2+n-i,n-2)*ma[n-i]*mb[n-1];
	poly f(n+1),g(n+1);
	rep(i,2,n)f[i]=(mb[n-i]*iv[n-i]).x,g[i]=(ma[n-i]*iv[n-i]).x;
	f*=g;
	rep(i,4,n<<1)ans+=c*jc[2*n-i]*f[i];
	put(ans);
}
```
