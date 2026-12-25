由于多项式 ln 需保证常数项为 $1$，而此题不保证。

考虑牛顿迭代法。
$$
A(x)-B(x)^2\equiv 0\pmod{x^n}\\
C(t)=A(x)-t^2\\
C(B(x))\equiv 0\pmod{ x^n}\\
B_{n+1}(x)=B_n(x)-\frac{C(B_n(x))}{C'(B_n(x))}\\
B_{n+1}(x)=B_n(x)+\frac{A(x)-B_n(x)^2}{2B_n(x)}
$$
递推做即可。当 $n=1$ 时，做一遍二次剩余即可。

会二次剩余的就不用看下面对于二次剩余的讲解了。
:::success[Code]
```
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int maxn=3e6+10;
const int P=998244353,G=3;
int n;
int a[maxn],b[maxn],c[maxn],d[maxn];
int rev[maxn],bit,tot;
int w;
struct node{
	int x,y;
	node operator*(const node& t) const{
        return {(x*t.x%P+y*t.y%P*w%P)%P,(x*t.y%P+y*t.x%P)%P};
    }
};
int qpow1(int x,int k){
	int base=1;
	while(k){
		if(k&1) base=base*x%P;
		x=x*x%P;
		k>>=1;
	}
	return base;
}
node qpow2(node x,int k){
	node base={1,0};
	while(k){
		if(k&1) base=base*x;
		x=x*x;
		k>>=1;
	}
	return base;
}
bool check(int x){
	if(x%P==0) return 1;
	return qpow1(x,(P-1)/2)==1;
}
int Cipolla(int n){
	int a=rand()%P; w=(a*a%P-n+P)%P;
	while(check((a*a-n+P)%P)){
		a=rand()%P;
		w=(a*a%P-n+P)%P;
	}
	node res=qpow2({a,1},(P+1)/2);
	int x1=res.x,x2=(-x1+P)%P;
	return min(x1,x2);
}
const int Gi=qpow1(G,P-2);
void NTT(int a[],int type){
	for(int i=0;i<tot;i++){
		if(i<rev[i]) swap(a[i],a[rev[i]]);
	}
	for(int mid=1;mid<tot;mid<<=1){
		int wi;
		if(type==1) wi=qpow1(G,(P-1)/(mid<<1));
		else wi=qpow1(Gi,(P-1)/(mid<<1));
		for(int i=0;i<tot;i+=mid*2){
			int wk=1;
			for(int j=0;j<mid;j++,wk=wk*wi%P){
				int x=a[i+j],y=wk*a[i+j+mid]%P;
				a[i+j]=(x+y)%P;
				a[i+j+mid]=(x-y+P)%P;
			}
		}
	}
	if(type==-1){
		int inv_n=qpow1(tot,P-2);
		for(int i=0;i<tot;i++) a[i]=a[i]*inv_n%P;
	}
}
void INV(int g[],int f[],int n){
	if(n==1){
		g[0]=qpow1(f[0],P-2);
		return;
	}
	INV(g,f,(n+1)>>1);
	int len=1;
	bit=0;
	while(len<(n<<1)) len<<=1,bit++;
	tot=len;
	for(int i=0;i<tot;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(bit-1));
	for(int i=0;i<n;i++) c[i]=f[i]; for(int i=n;i<tot;i++) c[i]=0;
	NTT(g,1); NTT(c,1);
	for(int i=0;i<tot;i++) g[i]=(2-g[i]*c[i]%P+P)%P*g[i]%P;
	NTT(g,-1);
	for(int i=n;i<tot;i++) g[i]=0;
}
int tmp_b1[maxn],tmp_b2[maxn];
void SQRT(int g[],int f[],int n){
	if(n==1){
		g[0]=Cipolla(f[0]);
		return;
	}
	SQRT(g,f,(n+1)>>1);
	for(int i=0;i<2*n;i++) d[i]=tmp_b1[i]=tmp_b2[i]=0;
	for(int i=0;i<n;i++) tmp_b1[i]=g[i];
	INV(d,tmp_b1,n);
	int len=1;
	bit=0;
	while(len<(n<<1)) len<<=1,bit++;
	tot=len;
	for(int i=0;i<tot;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(bit-1));
	for(int i=0;i<n;i++) tmp_b2[i]=f[i];
	NTT(d,1); NTT(tmp_b2,1);
	for(int i=0;i<tot;i++) d[i]=d[i]*tmp_b2[i]%P;
	NTT(d,-1);
	int inv2=qpow1(2,P-2);
	for(int i=0;i<tot;i++) g[i]=(g[i]+d[i])%P*inv2%P;
	for(int i=n;i<tot;i++) g[i]=0;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=0;i<n;i++) cin>>a[i],a[i]%=P;
	SQRT(b,a,n);
	for(int i=0;i<n;i++) cout<<b[i]<<' ';
	return 0;
}
```
:::
### 二次剩余
#### [模板题](https://www.luogu.com.cn/problem/P5491)

二次剩余指形如下面方程
$$
x^2\equiv n\pmod p
$$
其中 $p$ 为奇素数。上述方程无解的非 $0$ 数 $n$ 称作非二次剩余，否则为二次剩余。

如何判定一个数是否为二次剩余。

根据费马小定理，我们得到 $a^{p-1}\equiv1\pmod p$，由于 $p$ 为奇素数，所以有 $\left(a^{\frac{p-1}{2}}\right)^2\equiv1\pmod p$。

而在模 $p$ 意义下，一个数的平方为 $1$，这个数只能为 $1$ 或者 $-1$。

则分为两种情况讨论。

1. 若 $a$ 是二次剩余。

那么存在某个 $x$
则有
$$
a^{\frac{p-1}{2}}\equiv \left(x^2\right)^{\frac{p-1}{2}}=x^{p-1}\equiv 1\pmod p
$$
2. 若 $a$ 不是二次剩余。

那么它不可能等于 $1$（因为上面说了二次剩余才会得 1），而结果又只能是 $1$ 或 $-1$，所以结果只能是 $-1$。

综上，当 $a^{\frac{p-1}{2}}\equiv 1\pmod p$ 时，$a$ 为二次剩余。

那如何求解上面的方程呢？

这里讲解 Cipolla 算法。

Cipolla 算法的原理是通过随机化 + 检验找到一个数 $a$，使得 $a^2-n$ 是非二次剩余，这样的概率是接近 $50\%$ 的，证明见 [oi-wiki](https://oi-wiki.org/math/number-theory/quad-residue/#euler-%E5%88%A4%E5%88%AB%E6%B3%95)。

定义一个复数 $i$，满足 $i^2\equiv a^2-n\pmod p$。

那么有 $(a+i)^{p+1}\equiv n\pmod p$，证明见[此文](https://www.luogu.com.cn/article/ify2j98h)。

则有一个解为 $(a+i)^{\frac{p+1}{2}}$，另一个解为其相反数。而 $(a+i)^{\frac{p+1}{2}}$ 的虚部必定为 $0$，证明亦见上面的文章。
:::success[Code]
```
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int maxn=1e5+10;
int t,mod,w;
struct node{
	int x,y;
	node operator*(const node& t) const{
        return {(x*t.x%mod+y*t.y%mod*w%mod)%mod,(x*t.y%mod+y*t.x%mod)%mod};
    }
};
int qpow1(int x,int k){
	int base=1;
	while(k){
		if(k&1) base=base*x%mod;
		x=x*x%mod;
		k>>=1;
	}
	return base;
}
node qpow2(node x,int k){
	node base={1,0};
	while(k){
		if(k&1) base=base*x;
		x=x*x;
		k>>=1;
	}
	return base;
}
bool check(int x){
	if(x%mod==0) return 1;
	return qpow1(x,(mod-1)/2)==1;
}
void Cipolla(int n,int &x1,int &x2){
	int a=rand()%mod; w=(a*a%mod-n+mod)%mod;
	while(check((a*a-n+mod)%mod)){
		a=rand()%mod;
		w=(a*a%mod-n+mod)%mod;
	}
	node res=qpow2({a,1},(mod+1)/2);
	x1=res.x;
	x2=(-x1+mod)%mod;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	srand(time(0));
	cin>>t;
	while(t--){
		int n;
		cin>>n>>mod;
		if(n%mod==0){
			cout<<"0\n";
			continue;
		}
		if(!check(n)){
			cout<<"Hola!\n";
			continue;
		}
		int x1,x2;
		Cipolla(n,x1,x2);
		if(x1>x2) swap(x1,x2);
		if(x1==x2) cout<<x1<<endl;
		else cout<<x1<<" "<<x2<<endl;
	}
 	return 0;
}
```
:::
