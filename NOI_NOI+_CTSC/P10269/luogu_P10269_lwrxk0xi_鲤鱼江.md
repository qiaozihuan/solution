本题解主要是对 @diqiuyi 的补充，所以很少出现对答案的直接推导，具体推导我不认为能超过其他大佬。~~比如朴素做法其实不会被卡常之类的~~。

首先对于 $cnt_i$ 的 $O(n\ln n)$ 的预处理是很慢的，我们有一个叫做 Dirichlet 后缀和的东西，能在 $O(n \ln \ln n)$ 内的时间内处理出来 $cnt_i$，具体代码实现参考第一篇题解。

其次对于 $ans2=\sum\limits_{i=1}^v{cnt_i\choose k}\sum\limits_{j|i}\mu(j)\frac{i}{j}$ 进行 $O(n \ln n)$ 的预处理是不必要的，因为后面是一个经典的狄利克雷卷积的形式，也是必须熟悉的一个公式 $\mu * Id=\phi$。

所以实际上是可以直接线筛的，时间复杂度只需要吃一个 $O(nd(n))$ 就行了。

上述的两个优化随便加一个就能通过此题。


```cpp
#include<bits/stdc++.h>

using namespace std;

namespace Fread {
	const int SIZE=1<<21;
	char buf[SIZE],*S,*T;
	inline char getchar() {
	    if(S==T){
	        T=(S=buf)+fread(buf,1,SIZE,stdin);
	        if(S==T)return '\n';
	    }
	    return *S++;
	}
}
namespace Fwrite {
	const int SIZE=1<<21;
	char buf[SIZE],*S=buf,*T=buf+SIZE;
	inline void flush(){
	    fwrite(buf,1,S-buf,stdout);
	    S=buf;
	}
	inline void putchar(char c){
	    *S++=c;
	    if(S==T)flush();
	}
	struct POPOSSIBLE{
	    ~POPOSSIBLE(){flush();}
	}ztr;
}
#define getchar Fread :: getchar
#define putchar Fwrite :: putchar
namespace Fastio{
	struct Reader{
	    template<typename T>
    	Reader& operator >> (T& x) {
        	char c=getchar();
        	T f=1;
        	while(c<'0'||c>'9'){
            	if(c=='-')f=-1;
            	c=getchar();
        	}
        	x=0;
        	while(c>='0'&&c<='9'){
	            x=x*10+(c-'0');
	            c=getchar();
	        }
	        x*=f;
	        return *this;
    	}
	}cin;
	struct Writer{
	    template<typename T>
	    Writer& operator << (T x) {
	        if(x==0){putchar('0');return *this;}
	        if(x<0){putchar('-');x=-x;}
	        static int sta[45];
	        int top=0;
	        while(x){sta[++top]=x%10;x/=10;}
	        while(top){putchar(sta[top]+'0');--top;}
	        return *this;
    	}
    	Writer& operator << (char c) {
        	putchar(c);
        	return *this;
	    }
	}cout;
}
#define cin Fastio :: cin
#define cout Fastio :: cout

int mod;
struct modint {
    int val;
    static int norm(const int& x) { return x < 0 ? x + mod : x; }
    inline int Mod(const int &x){return x>=mod?x-mod:x;}
    modint inv() const {
        int a = val, b = mod, u = 1, v = 0, t;
        while (b > 0) t = a / b, swap(a -= t * b, b), swap(u -= t * v, v);
        return modint(u);
    }
    modint() : val(0) {}
    modint(const int& m) : val(norm(m)) {}
    modint(const long long& m) : val(norm(m % mod)) {}
    modint operator-() const { return modint(norm(-val)); }
    bool operator==(const modint& o) { return val == o.val; }
    bool operator<(const modint& o) { return val < o.val; }
    modint& operator+=(const modint& o) { return val = Mod(val + o.val), *this; }
    modint& operator*=(const modint& o) { return val = static_cast<int>(1ll * val * o.val % mod), *this; }
    modint operator+(const modint& o) const { return modint(*this) += o; }
    modint operator*(const modint& o) const { return modint(*this) *= o; }
};

const int N=1e6+10;
int phi[N],prime[N],cnt,n,m,a[N],maxx,t[N],flag[N],mu[N];
modint ans1[N],ans2[N],frac[N],inv[N];

void init(const int len){
	frac[0]=frac[1]=1;mu[1]=phi[1]=1;
	for(int i=2;i<=len;++i){
		if(!flag[i]){
			prime[++cnt]=i;
			phi[i]=i-1;
			mu[i]=-1;
		}
		for(int j=1;j<=cnt&&i*prime[j]<=len;++j){
			int tmp=i*prime[j];flag[tmp]=1;
			if(i%prime[j]) {
				mu[tmp]=-mu[i];
				phi[tmp]=phi[i]*phi[prime[j]];
			}
			else {
				phi[tmp]=phi[i]*prime[j];
				break;
			}
		}
	}
}
inline modint C(const int n,const int m){return frac[n]*inv[m]*inv[n-m];}

int main(){
	cin>>n>>m>>mod;frac[0]=1;
	for(int i=1;i<=n;++i) {
		cin>>a[i];maxx=max(maxx,a[i]);++t[a[i]];
		frac[i]=frac[i-1]*i;
	}
	inv[n]=frac[n].inv();
	for(int i=n-1;~i;--i) inv[i]=inv[i+1]*(i+1);
	for(int i=1;i<=maxx;++i) for(int j=i+i;j<=maxx;j+=i) t[i]+=t[j];init(max(n,maxx));
	for(int i=1;i<=maxx;++i) 
		for(int k=1;k<=t[i];++k){
			ans2[k]+=C(t[i],k)*phi[i];
			ans1[k]+=C(t[i],k)*mu[i];
		}
	for(int i=1,x;i<=m;++i){cin>>x;cout<<ans1[x].val<<' '<<ans2[x].val<<'\n';}
	return 0;
}
```
