根据初中知识，光路是可逆的，所以我们会形成 $n+m$ 对匹配。然后发现匹配方案数和答案是等价的，你可以感性理解为 $nm$ 块可选镜子满足我们 $n+m$ 条匹配的要求是容易的。

然后考虑匹配的要求，我们左面和上面之间可以任意匹配，然后左面和右面之间，$2(n+m)-i+1$ 只能和 $m+1,m+2,\dots,m+i$ 匹配。其余同理。

枚举左和上的任意匹配有 $k$ 个，意味着右和下的也有 $k$ 个，贡献为 $(k!)^2$。

剩下的左边和上边可以分开算，$f_{i,j}$ 表示前 $i$ 个位置，留了 $j$ 个位置空着，我们有 $f_{0,0}=1$，$f_{i,j}=f_{i-1,j}\times(j+1)+f_{i-1,j-1}$，前者是此位置不留，算上这个位置共 $j+1$ 可待匹配位置，后者是此位置留下，我们要求所有 $f_{n,k}$ 和 $f_{m,k}$。

考虑两个下标都位移 $1$，也就是 $f_{1,1}=1,f_{i,j}=f_{i-1,j}\times j+f_{i-1,j-1}$，这不就是标准的像第二类斯特林数吗，也就是我们实际是求所有 $\begin{Bmatrix}n+1\\k+1\end{Bmatrix},\begin{Bmatrix}m+1\\k+1\end{Bmatrix}$，套用 P5395 就行。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define mem(a,x) memset(a,0,4*x)
using namespace std;
const int N=1e6+5,P=998244353;
const ll Q=18479187002;
struct Int{
    int x;Int(){x=0;}Int(int a){x=a;}
    int mod(ll x){return x-((__int128(x)*Q)>>64)*P;}
    Int operator-(){return Int(x>0?P-x:0);}
    Int&operator=(const Int b){x=b.x;return*this;}
    Int&operator=(const int b){(x=b)<0?x+=P:0;return*this;}
    Int operator+(const int b){return Int(x+b>=P?x+b-P:x+b);}
    Int operator-(const int b){return Int(x-b<0?x-b+P:x-b);}
    Int operator*(const int b){return mod((ll)x*b);}
    Int operator+(const Int b){return Int(x+b.x>=P?x+b.x-P:x+b.x);}
    Int operator-(const Int b){return Int(x-b.x<0?x-b.x+P:x-b.x);}
    Int operator*(const Int b){return mod((ll)x*b.x);}
    Int&operator+=(const int b){(x+=b)>=P?x-=P:0;return*this;}
    Int&operator-=(const int b){(x-=b)<0?x+=P:0;return*this;}
    Int&operator*=(const int b){x=mod((ll)x*b);return*this;}
    Int&operator+=(const Int b){(x+=b.x)>=P?x-=P:0;return*this;}
    Int&operator-=(const Int b){(x-=b.x)<0?x+=P:0;return*this;}
    Int&operator*=(const Int b){x=mod((ll)x*b.x);return*this;}
    friend istream&operator>>(istream&is,Int&b){is>>b.x;return is;}
    friend ostream&operator<<(ostream&os,const Int&b){os<<b.x;return os;}
}fac[N],inv[N],pw2[N],f[N*4],g[N*4],h[N*4],ans;
Int qp(Int x,int y){
    Int z=1;
    for(;y;y>>=1,x*=x)
        if(y&1)z*=x;
    return z;
}int T,n,m,r[N*4];
void FFT(Int*a,int L,int tp){
	for(int i=0;i<L;++i){
		r[i]=(i&1)*(L>>1)+(r[i>>1]>>1);
		if(r[i]<i)swap(a[i],a[r[i]]);
	}for(int d=2;d<=L;d<<=1){
		Int wn=qp(3,(P-1)/d),w,t;
		for(int i=0,k=d>>1;i<L;i+=d)
			for(int j=(w=1,0);j<k;++j,w*=wn)
				t=a[i|j|k]*w,a[i|j|k]=a[i|j]-t,a[i|j]=a[i|j]+t;
	}if(tp==-1){
		reverse(a+1,a+L);Int iv=qp(L,P-2);
		for(int i=0;i<L;++i)a[i]*=iv;
	}
}void solve(){
    cin>>n>>m,ans=0;
    if(n>m)swap(n,m);
    int L=1;while(L<=m+1)L<<=1;L<<=1;
    for(int i=0;i<=n+1;++i)
        f[i]=inv[i]*(i&1?P-1:1),
        g[i]=inv[i]*qp(i,n+1);
    FFT(f,L,1),FFT(g,L,1);
    for(int i=0;i<L;++i)f[i]*=g[i];
    FFT(f,L,-1);mem(g,L);
    for(int i=0;i<=m+1;++i)
        g[i]=inv[i]*(i&1?P-1:1),
        h[i]=inv[i]*qp(i,m+1);
    FFT(g,L,1),FFT(h,L,1);
    for(int i=0;i<L;++i)g[i]*=h[i];
    FFT(g,L,-1);mem(h,L);
    for(int k=0;k<=n;++k)
        ans+=f[k+1]*g[k+1]*fac[k]*fac[k];
    mem(f,L),mem(g,L);
    cout<<ans<<'\n';
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    const int K=N-2;
    fac[0]=inv[0]=pw2[0]=1;
    for(int i=1;i<=K;++i)
        fac[i]=fac[i-1]*i,pw2[i]=pw2[i-1]*2;
    inv[K]=qp(fac[K],P-2);
    for(int i=K-1;i>=1;--i)
        inv[i]=inv[i+1]*(i+1);
    for(cin>>T;T;--T)solve();
    return 0;
}
```
