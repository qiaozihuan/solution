感觉有一定启发意义的计数题。

和 Oken 一起随机跳题跳到这个题，成功口胡出来了 $O(n\log n)$ 的 NTT 做法，然而又更加优秀的 $O(n)$ 做法，这篇题解主要讲线性做法。

首先考虑把贡献拆开，考虑边界的贡献，对于单个位置，我们知道其到达终点需要向右走 $x$ 步，向下走 $y$ 步，初始的值为 $w$，那么贡献就是：
$$
w\binom {x+y} y a^xb^y
$$
于是可以轻易 $O(n)$ 算出行与列的贡献。

考虑中间部分的贡献，你发现式子是：
$$
c\sum_{i=0}^{n-2}\sum_{j=0}^{n-2}\binom {i+j}i a^ib^j
$$
其实是一个 egf 的形式，使用 MTT 处理即可做到 $O(n\log n)$，然而非常不牛。

对于 $i+j\le n-2$ 的情况非常好计数，直接二项式定理即可。

然后考虑处理 $i+j > n-2$ 的情况，我们记 $f_k$ 为 $i+j=k$ 时对上面的和式的贡献，你发现我可以把组合数拆开然后得到二者递推关系，可能组合意义下会更直观一点：你相当于我当前走了 $k$ 步，然后我下一步不能走出边界，所以就是上一步的走法乘上 $(a+b)$ 再减掉出界的走法，也就是：
$$
f_k=(a+b)f_{k-1}-\binom{k-1}{n-2}a^{n-1}b^{k-n+1}-\binom{k-1}{n-2}b^{n-1}a^{k-n+1}
$$
统计答案是容易的。
```
#define int long long
const int N=2e5+5,mod=1e6+3,V=N<<1;
int n,a,b,c,T;
int fpow(int a,int b){
	int res=1;
	for(;b;b>>=1,a=a*a%mod)if(b&1)res=res*a%mod;
	return res;
}
int fac[V],ifac[V],pwa[V],pwb[V],pwc[V];
void initfac(){
	fac[0]=1;
	for(int i=1;i<V;i++)fac[i]=fac[i-1]*i%mod;
	ifac[V-1]=fpow(fac[V-1],mod-2);
	for(int i=V-2;~i;i--)ifac[i]=ifac[i+1]*(i+1)%mod;
	pwa[0]=pwb[0]=pwc[0]=1;
	for(int i=1;i<V;i++)pwa[i]=pwa[i-1]*a%mod;
	for(int i=1;i<V;i++)pwb[i]=pwb[i-1]*b%mod;
	for(int i=1;i<V;i++)pwc[i]=pwc[i-1]*(a+b)%mod;
}
int C(int m,int n){
	if(m<0||n<0||m<n)return 0;
	return fac[m]*ifac[n]%mod*ifac[m-n]%mod;
}
inline void upd(int& x){x-=(x>=mod)?mod:0;}
signed main(){
	n=read(),a=read(),b=read(),c=read();
	initfac();
	int ans=0;
	for(int i=1;i<=n;i++){
		int x=read();
		if(i==1)continue;
		upd(ans+=C(2*n-i-2,n-i)*pwa[n-1]%mod*pwb[n-i]%mod*x%mod);
	}
	for(int i=1;i<=n;i++){
		int x=read();
		if(i==1)continue;
		upd(ans+=C(2*n-i-2,n-i)*pwa[n-i]%mod*pwb[n-1]%mod*x%mod);
	}
	for(int i=0;i<=n-2;i++)upd(ans+=pwc[i]*c%mod);
	int nf=pwc[n-2];
	for(int i=n-1;i<=2*n-4;i++){
		nf=(mod+(a+b)*nf%mod-C(i-1,n-2)*(pwa[n-1]*pwb[i-n+1]%mod+pwa[i-n+1]*pwb[n-1]%mod)%mod)%mod;
		upd(ans+=nf*c%mod);
	}
	printf("%lld\n",ans);
}
```
