~~一个做 7 次 FFT 的劣解。~~

考虑拆系数。

我们将每个系数拆分为低 15 位和高 15 位。

即
$$
A(x)=A_1(x)+2^{15}\times A_2(x)\\
B(x)=B_1(x)+2^{15}\times B_2(x)
$$
那么有
$$
A\times B=A_1B_1+2^{15}\times(A_1B_2+A_2B_1)+2^{30}\times A_2B_2
$$
然后做 7 遍 FFT 即可（正 4+ 逆 3）。
:::success[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
#define endl '\n'
using namespace std;
const int maxn=1e6+10;
const double pi=acos(-1);
struct MOD{
	typedef unsigned long long ull;
	typedef __uint128_t u128;
	ull bcon,mod_val;
	MOD(const ull&m=2){
		mod_val=m;
		u128 two_pow_64=(u128)1<<64;
		bcon=two_pow_64/mod_val;
	}
	friend inline ull operator%(const ull&x,const MOD&mod){
		u128 p=(u128)mod.bcon*x;
		ull aq=p>>64;
		ull ar=x-mod.mod_val*aq;
		ull adr=ar-mod.mod_val;
		if(ar<mod.mod_val) return ar;
		return adr;
	}
};
MOD mod;
int n,m,P;
int a[maxn],b[maxn],c[maxn];
struct node {
	double x,y;
	node operator+(const node&t)const {
		return{x+t.x,y+t.y};
	}
	node operator-(const node&t)const {
		return{x-t.x,y-t.y};
	}
	node operator*(const node&t)const {
		return{x*t.x-y*t.y,x*t.y+y*t.x};
	}
};
int rev[maxn],bit,tot;
node buf1[maxn],buf2[maxn],buf3[maxn],buf4[maxn];
void FFT(node a[],int inv) {
	for(int i=0;i<tot;i++) {
		if(i<rev[i]) swap(a[i],a[rev[i]]);
	}
	for(int mid=1;mid<tot;mid<<=1) {
		node w1={cos(pi/mid),inv*sin(pi/mid)};
		for(int i=0;i<tot;i+=mid*2) {
			node wk={1,0};
			for(int j=0;j<mid;j++,wk=wk*w1) {
				node x=a[i+j],y=wk*a[i+j+mid];
				a[i+j]=x+y;
				a[i+j+mid]=x-y;
			}
		}
	}
	if(inv==-1) {
		for(int i=0;i<tot;i++) {
			a[i].x/=tot;
			a[i].y/=tot;
		}
	}
}
int get_val(double x){
	return ((long long)(round(x)))%mod;
}
void MTT(int c[],int len){
	bit=0;
	while((1<<bit)<len) bit++;
	tot=1<<bit;
	for(int i=0;i<tot;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(bit-1));
	for(int i=0;i<tot;i++) buf1[i]=buf2[i]=buf3[i]=buf4[i]={0,0};
	for(int i=0;i<n;i++){
		buf1[i]={(double)(a[i]&32767),0};
		buf2[i]={(double)(a[i]>>15),0};
	}
	for(int i=0;i<m;i++){
		buf3[i]={(double)(b[i]&32767),0};
		buf4[i]={(double)(b[i]>>15),0};
	}
	FFT(buf1,1); FFT(buf2,1); FFT(buf3,1); FFT(buf4,1);
	for(int i=0;i<tot;i++){
		node tmp1=buf1[i]*buf3[i],tmp2=buf1[i]*buf4[i],tmp3=buf2[i]*buf3[i],tmp4=buf2[i]*buf4[i];
		buf1[i]=tmp1;
		buf2[i]=tmp2+tmp3;
		buf3[i]=tmp4;
	}
	FFT(buf1,-1); FFT(buf2,-1); FFT(buf3,-1);
	for(int i=0;i<len;i++){
		int low=get_val(buf1[i].x),mid=get_val(buf2[i].x),high=get_val(buf3[i].x);
		c[i]=(low+(mid<<15)+(high<<30))%mod;
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int P;
	cin>>n>>m>>P;
	n++; m++;
	mod=MOD(P);
	for(int i=0;i<n;i++) cin>>a[i],a[i]%=P;
	for(int i=0;i<m;i++) cin>>b[i],b[i]%=P;
	MTT(c,n+m-1);
	for(int i=0;i<n+m-1;i++) cout<<c[i]<<" ";
	return 0;
} 
```
:::
此方法在计算卷积长度为 $2^{21}$ 时仍不会炸精度。
