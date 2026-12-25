大机器老师，我还记得你。

#

我们先求出题目所给的式子：

$$
\begin{align}
&\because |\mathrm{SL}_2(\mathbb{F}_p)| = \frac{|\mathrm{GL}_2(\mathbb{F}_p)|}{p-1} = \frac{(p^2-1)(p^2-p)}{p-1} = p(p^2-1) = p^3\left(1-\frac{1}{p^2}\right), \\
&\therefore |\mathrm{SL}_2(\mathbb{Z}/p^e\mathbb{Z})| = p^{3(e-1)}|\mathrm{SL}_2(\mathbb{F}_p)| = p^{3e}\left(1-\frac{1}{p^2}\right). \\
&\because N = \prod_{i=1}^r p_i^{e_i}, \quad \mathbb{Z}/N\mathbb{Z} \cong \prod_{i=1}^r \mathbb{Z}/p_i^{e_i}\mathbb{Z}, \\
&\therefore \mathrm{SL}_2(\mathbb{Z}/N\mathbb{Z}) \cong \prod_{i=1}^r \mathrm{SL}_2(\mathbb{Z}/p_i^{e_i}\mathbb{Z}),\\
&\therefore |\mathrm{SL}_2(\mathbb{Z}/N\mathbb{Z})| = \prod_{i=1}^r p_i^{3e_i}\left(1-\frac{1}{p_i^2}\right) = N^3 \prod_{p\mid N}\left(1-\frac{1}{p^2}\right).
\end{align}
$$

此时 $N$ 过大，所以根号复杂度的质因数分解太慢了。

我们直接对 $N$ 进行 Pollard-Rho 质因子分解，并计算出式子的值即可。

时间复杂度 $\mathcal{O}(N^{0.25} \times \log N)$。

```cpp line-numbers
#include<cstdio>
#include<random>
#include<vector>
#include<unordered_map>
#define ll long long 
#define i8 __int128
#define N 20002
#define Mod 998244353
char ch;
inline char gc(){
	static char buf[1<<18],*p1=buf,*p2=buf;
	if(p1==p2){
		p2=(p1=buf)+fread(buf,1,1<<18,stdin);
		if(p1==p2) return EOF;
	}
	return *p1++;
}
template<typename _Tp>
inline void read(_Tp &x){
	x=0;
	while((ch=gc())<48);
	do x=(x<<3)+(x<<1)+(ch^48);
	while((ch=gc())>47);
}
template<typename _Tp>
inline void write(_Tp x){
	if(x>9) write(x/10);
	putchar(x%10+48);
}
std::random_device rd;
std::mt19937_64 gen(rd());
std::vector<int> pri;
inline void init(){ // 准备 Miller-Rabin 的素数表
	pri.push_back(2);
	pri.push_back(3);
	pri.push_back(5);
	pri.push_back(7);
	pri.push_back(11);
	pri.push_back(13);
	pri.push_back(17);
	pri.push_back(19);
	pri.push_back(23);
	pri.push_back(29);
	pri.push_back(31);
	pri.push_back(37);
}
inline ll mul(ll x,ll y,ll p){
	return (i8)x*(i8)y%(i8)p;
}
inline ll slow_power(ll x,ll y,ll p){
	ll res=1;
	while(y){
		if(y&1) res=mul(res,x,p);
		x=mul(x,x,p); y>>=1;
	}
	return res;
}
inline bool miller_rabin(ll x){ // 判断 x 的素性
	if(x<=1) return false;
	if(x==2 or x==3) return true;
	if(x%2==0 or x%3==0) return false;
	ll s=x-1, u=0;
	while(!(s&1)) s>>=1, ++u;
	for(int &i:pri){
        if(i>=x) return true;
		ll cur=slow_power(i,s,x);
		if(cur==x-1 or cur==1) continue;
		for(int j=1; j<=u; j++){
			bool flag=(cur==x-1 or cur==1);
			cur=mul(cur,cur,x);
			if(cur==1 and !flag) return false;
		}
		if(cur!=1) return false;
	}
	return true;
}
ll ans;
inline ll turn(ll x,ll c,ll p){
	return (mul(x,x,p)+c)%p;
}
inline void cost(ll a,ll b){
    ans=mul(ans,mul((mul(a,a,Mod)+Mod-1)%Mod,slow_power(a,3*b-2,Mod),Mod),Mod);
}
inline ll toN(ll x){
	return (x>0)?x:-x;
}
inline ll Gcd(ll x,ll y){
	return y?Gcd(y,x%y):x;
}
std::unordered_map<ll,int> mp;
inline void pollard_rho(ll x){ // 处理 x 的所有素数因子
	if(x%2==0){
		while(!(x&1)){
			x/=2;
			mp[2]++;
		}
	}
	if(x==1) return;
	if(miller_rabin(x)){
		mp[x]++;
		return;
	}
	int att=1250;
	while(att--){
		ll c=gen()%x, slow=gen()%x, fast=slow, step=1, res=1;
		while(res==1){
			ll pro=1;
            slow=fast;
			for(int i=1; i<=step; i++){
				fast=turn(fast,c,x);
				pro=mul(pro,toN(fast-slow),x);
				if(i==step/3 or i==step/3*2) res=Gcd(x,pro);
				if(res!=1) break;
			}
			if(res==1) res=Gcd(x,pro);
			step<<=1;
		}
		if(res!=x){
			pollard_rho(x/res);
			return pollard_rho(res);
		}
	}
	for(int i=2; i*i<=x; i++){
		if(x%i==0){
			mp[i]++;
			return pollard_rho(x/i);
		}
	}
	mp[x]++;
	return;
}
int T;
ll x;
int main(){
	init();
	read(T);
    while(T--){
		mp.clear();
        read(x);
		ans=1;
        pollard_rho(x);
		for(auto it=mp.begin(); it!=mp.end(); it++) cost(it->first,it->second);
        write(ans);
		putchar('\n');
    }
	return 0;
}
```
