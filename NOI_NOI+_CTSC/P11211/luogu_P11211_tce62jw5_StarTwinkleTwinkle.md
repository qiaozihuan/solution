这个题分  $t=1$ 与 $t=2$ 两个部分。

### $t=1$

设两次询问所得的数为 $a$，$b$，我们得到了两个式子：$s^{x}\equiv a\pmod{p}$，$s^{x+1}\equiv b\pmod{p}$。

两式相除，我们可以得到 $\frac{s^{x+1}}{s^{x}}\equiv\frac{b}{a}\pmod{p}$，化简一下，可得 $s\equiv\frac{b}{a}\pmod{p}$，即输出第二个数乘上第一个数的逆元再模 $p$ 即可。

### $t=2$

这个有点小难我们可以推一下：

设第 $i$ 次询问所得的数为 $a_i$，我们可以得到：

$$(x+i)^{s}\equiv a_i\pmod{p}$$

接下来，就说一下官方题解里有点没说清楚的东西（可能是我太蒟了，没看懂）：$\operatorname{ind}$。

说通俗点，大家可以把这个理解为模意义下的 $\log$ 运算（我也只会这么解释了）。

众所周知：

若 $a^{b}\equiv a^{c}\pmod{p}$ 且 $a$ 为模 $p$ 的原根，则 $b\equiv c\pmod{\varphi(p)}$。

我们可以扩展成：

若 $a\equiv b\pmod{p}$ 且 $g$ 为模 $p$ 的原根，则 $\operatorname{ind}_g(a)\equiv \operatorname{ind}_g(b)\pmod{\varphi(p)}$。

故原式 $(x+i)^{s}\equiv a_i\pmod{p}$ 我们可以化成：

$$\operatorname{ind}_g((x+i)^{s})\equiv \operatorname{ind}_g(a_i)\pmod{p-1}$$

我们刚才说，可以把 $\operatorname{ind}$ 理解为模意义下的 $\log$ 运算，故它有 $\log$ 的性质。

我们知道：

$$\log_g{a^c}=c\times\log_b{a}$$

故原式可以进一步化简为：

$$s\times \operatorname{ind}_g(x+i)\equiv \operatorname{ind}_g(a_i)\pmod{p-1}$$

故我们可以枚举 $x$（从 $0$ 到 $p-1$），然后去求，时间复杂度为 $O(n\log n)$。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
long long bsgs(int a,int b,int p){
	if(b==1)return 0;
	long long k=sqrt(p)+1,ak=1;
	std::unordered_map<long long,long long>hash;
	for(register long long i=0,j=b;i<k;++i)hash[j]=i,j=k*a%p;
	for(register long long i=0;i<k;++i)ak=ak*a%p;
	for(long long i=1,j=ak;i<=k;++i){
		if(hash.count(j)&&i*k>=hash[j])return i*k-hash[j];
		j=j*ak%p;
	}
	return -1;
}
template<typename S>inline S gcd(S a,S b){return b?gcd(b,a%b):a;}
template<typename S>inline S lcm(S a,S b){return a/gcd(a,b)*b;}
template<typename S>inline S phi(S x){S r=x;for(S i=2;i*i<=x;++i)if(x/i*i==x){r=r/i*(i-1),x/=i;while(x/i*i==x)x/=i;}if(x>1)r=r/x*(x-1);return r;}
template<typename S>S quick_pow(S x,S y,S mod){x%=mod;S ans=1;while(y){if(y&1)(ans*=x)%=mod;(x*=x)%=mod,y>>=1;}return ans;}
void Exgcd(long long a,long long b,long long &x,long long &y){
    if(!b)x=1,y=0;
    else Exgcd(b,a%b,y,x),y-=a/b*x;
}
long long query(long long a,long long p){
    long long x,y;
    Exgcd(a,p,x,y);
    return(x%p+p)%p;
}
long long t,p;
long long x,y,ans,e[7],r[7];
long long a[7],g,ind[2000006],s1,s2;
vector<long long>v;
int main()
{
	cin>>t>>p;
	if(t==1){
		cout<<'?'<<endl;
		cin>>x;
		cout<<'?'<<endl;
		cin>>y;
		cout<<"! "<<quick_pow(x,p-2ll,p)*y%p<<endl;
		return 0;
	}
	for(register int i=1;i<=5;++i){
		cout<<'?'<<endl;
		cin>>a[i];
	}
	long long o=p-1;
	for(register int i=2;i*i<=o;++i){
		if(o%i==0){
			v.push_back(i),o/=i;
			while(o%i==0)o/=i;
		}
	}
	if(o!=1)v.push_back(o);o=p-1;
	for(register long long i=1;;++i){
		for(auto j:v)if(quick_pow(i,o/j,p)==1)goto S;
		g=i;break;
		S:;
	}
	for(register int i=0,k=1;i<p;++i)ind[k]=i,k=k*g%p;
	for(register int i=1;i<=5;++i)e[i]=ind[a[i]];
	for(register int i=0,k;i<p;++i){
		for(register int j=1;j<=5;++j)r[j]=ind[(i+j)%p];
		if(e[1]*r[2]%o==e[2]*r[1]%o&&e[1]*r[3]%o==e[3]*r[1]%o&&e[1]*r[4]%o==e[4]*r[1]%o&&e[1]*r[5]%o==e[5]*r[1]%o){
			for(register int j=1;j<=5;++j){
				k=gcd(e[j],r[j]);
				s1=query(r[j]/k,o)*(e[j]/k)%o,s2=query(r[j]/k,o/k)*(e[j]/k)%(o/k);
				for(register long long w=1,z1=s1,z2=s2;w<=k;++w,z1+=s1,z2+=s2){
					if(quick_pow(i+1ll,z1,p)==a[1]&&quick_pow(i+2ll,z1,p)==a[2]&&quick_pow(i+3ll,z1,p)==a[3]&&quick_pow(i+4ll,z1,p)==a[4]&&quick_pow(i+5ll,z1,p)==a[5]){
						cout<<"! "<<z1%o;
						return 0;
					}
					if(quick_pow(i+1ll,z2,p)==a[1]&&quick_pow(i+2ll,z2,p)==a[2]&&quick_pow(i+3ll,z2,p)==a[3]&&quick_pow(i+4ll,z2,p)==a[4]&&quick_pow(i+5ll,z2,p)==a[5]){
						cout<<"! "<<z2%o;
						return 0;
					}//可能写得非常之神奇，总时间是官方的1/6
				}
			}
		}
	}
	return 0;
}
```
