宝宝题！

首先你发现这个乘法很不顺眼。考虑对所有数求对数，就可以把乘法变成加法。然后就变成线性变换了。$n$ 很小，直接矩阵快速幂即可。预处理倍增数组，不考虑求离散对数的话时间复杂度 $O(n^3\log k+qn^2\log k)$。

但是别忘了，$0$ 没有对数。不过很好的一点是，$0$ 乘上任何数都等于 $0$。所以 $0$ 能到达的所有数最后还是都会变成 $0$。也塞到一个矩阵里和上面的一起算就可以了喵。

主要介绍我发现的一种求 $\bmod 998244353$ 意义下的离散对数的方法，预处理时间复杂度 $O(\sqrt P)$，查询时间复杂度 $O(1)$。

现在给出一个正整数 $a<998244353$，求 $3^{x}\equiv a\pmod{998244353}$ 的一个整数解。

根据费马小定理，$3^{998244352}\equiv 1\pmod{998244353}$，并且 $998244352=32768\times 30464$。

我们定义 $L=32768,R=30464,P=998244353$。

此时，我们将 $x$ 拆成 $r+tL$，并考虑分别解出 $r$ 和 $L$。

首先，$3^{LR}\equiv 1\pmod P$，所以我们就可以把 $a$ 开 $R$ 次方，即：

$$
\begin{align*}

\left(3^{r+tL}\right)^R&\equiv3^{rR}\times 3^{tLR}\\

&\equiv 3^{rR}\times \left(3^{LR}\right)^t\\

&\equiv 3^{rR} 

\end{align*}
$$

其中，$R$ 是已知量且 $r<L$，所以建一张哈希表把 $3^{kR}$ 映射到 $k$，$O(1)$ 查表即可解出 $r$。

解出 $r$ 后，直接除以 $3^{-r}$，即：

$$
\frac{3^{r+tL}}{3^r}=3^{tL}
$$

其中，$L$ 是已知量且 $t<R$，所以建一张哈希表把 $3^{kL}$ 映射到 $k$，$O(1)$ 查表即可解出 $t$。

于是我们就得到了一个常数极小，预处理时间复杂度 $O(\sqrt P)$，查询时间复杂度 $O(1)$ 的离散对数。所有 NTT 模数都可以这么做。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define ll int
using namespace std;
const ll mod=998244353,M=mod-1,N=205,Lg=21,L=(1<<15),R=M/L;

namespace IO{
	const static int _M=1e6+5,_K=2e6+5;
	char ibuf[_K],obuf[_K],_st[_K],*p1(0),*p2(0);
	static int _cnt=0,_top=0;
	inline void flush(){return fwrite(obuf,1,_cnt,stdout),_cnt=0,void();}
	struct AutoFlush{~AutoFlush(){flush();}}flusher;
	inline char gc(){return (p1==p2&&(p2=(p1=ibuf)+fread(ibuf,1,_K,stdin),p1==p2)?EOF:*p1++);}
	template<typename T>inline void read(T&x){
		x=0;char c;bool f=0;
		do{c=gc();if(c=='-') f=1;}while(c<48);do{x=(x<<3)+(x<<1)+(c^48);c=gc();}while(c>=48);
		return(f?x=~x+1,void():void()),void();
	}
	template<typename T>inline void readmod(T&x,ll mod){
		x=0;char c;
		do{c=gc();}while(c<48);do{x=((x<<3)+(x<<1)+(c^48))%mod;c=gc();}while(c>=48);
		return;
	}
	inline void pc(char c){obuf[_cnt++]=c;if(_cnt>=_M)flush();return;}
	inline void ps(string s){for(auto c:s)obuf[_cnt++]=c;if(_cnt>=_M)flush();return;}
	template<typename T>inline void write(T x,char c='\0'){
		if(x<0) pc('-'),x=-x;
		do{_st[++_top]=(x%10)|48;}while(x/=10);while(_top)pc(_st[_top--]);
		return(c?pc(c):void()),void();
	}
}using namespace IO;

ll n,m,q,k,x,u,v;
unordered_map<ll,ll> bb,gt;
ll inv3[L];

inline ll ksm(ll a,ll b){
	
	ll res=1;
	while(b){if(b&1) res=1ll*res*a%mod;a=1ll*a*a%mod,b>>=1;}
	return res;
}

inline void init(){
	
	bb.reserve(L),gt.reserve(R);
	ll gl=ksm(3,R),gh=ksm(3,L),inv=ksm(3,mod-2);
	
	for(int i=0,v=1,w=1;i<L;i++) bb[v]=i,inv3[i]=w,w=1ll*w*inv%mod,v=1ll*v*gl%mod;
	for(int i=0,v=1;i<R;i++) gt[v]=i,v=1ll*v*gh%mod;
	
	return;
}

inline ll Log(ll x){
	
	ll r=bb.at(ksm(x,R)),t=gt.at(1ll*x*inv3[r]%mod);
	return r+L*t;
}

struct Matrix{
	
	ll n,m,a[N][N];
	bitset<N> b[N];
	
	inline void init(ll _n,ll _m){
		
		n=_n,m=_m;
		for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) a[i][j]=b[i][j]=0;
		return;
	}
	
	inline Matrix operator * (const Matrix &o) const {
		
		Matrix ans;ans.init(n,o.m);
		for(int i=1;i<=n;i++) for(int k=1;k<=m;k++){
			
			if(a[i][k]) for(int j=1;j<=o.m;j++) ans.a[i][j]=(ans.a[i][j]+1ll*a[i][k]*o.a[k][j])%M;
			if(b[i][k]) ans.b[i]|=o.b[k];
		}
		
		return ans;
	}
	
}Bg,pw[Lg];

int main(){
	
	init(),read(n),read(m),read(q),pw[0].init(n,n),Bg.init(n,1);
	for(int i=1;i<=n;i++) pw[0].a[i][i]=1,pw[0].b[i].set(i);
	
	for(int i=1;i<=m;i++){
		
		read(x),read(u),read(v);
		
		for(int i=1;i<=n;i++) pw[0].a[x][i]=(pw[0].a[u][i]+pw[0].a[v][i])%M;
		pw[0].b[x]=pw[0].b[u]|pw[0].b[v];
	}
	
	for(int i=1;i<Lg;i++) pw[i]=pw[i-1]*pw[i-1];
	
	while(q--){
		
		read(k);
		for(int i=1;i<=n;i++) read(x),Bg.a[i][1]=x?Log(x):0,Bg.b[i][1]=(x==0);
		
		for(int j=Lg-1;~j;j--) if((k>>j)&1) Bg=pw[j]*Bg;
		
		for(int i=1;i<=n;i++) write(Bg.b[i][1]?0:ksm(3,Bg.a[i][1]),' ');
		pc('\n');
	}
	
	return 0;
}
```
:::
