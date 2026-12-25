考察 burnside 将问题转化为长度为 $d$ 的合法环个数，令这个问题的答案为 $a_d$，则答案为 $\frac 1n \sum_{d|n}\varphi(n/d)a_d$。

求解 $a_d$ 我们考虑对原问题的限制做以下转化，对所有的 $(x,y,z)$ 字符三元组建点，$(x,y,z)$ 向 $(y,z,s)$ 连边当且仅当 $(x,y,z,s)$ 不会产生爆炸。$a_d$ 就是这张图的 $d$ 元环个数，矩阵快速幂求出即可。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace gza{
	#define int long long
	#define pb push_back
	#define MT int TTT=R;while(TTT--)
	#define pc putchar
	#define R read()
	#define fo(i,a,b) for(int i=a;i<=b;i++)
	#define rep(i,a,b) for(int i=a;i>=b;i--)
	#define m1(a,b) memset(a,b,sizeof a)
	namespace IO
	{
		inline int read()
		{
		    int x=0;
		    char ch=getchar();
		    bool f=0;
		    while(!isdigit(ch)){if(ch=='-') f=1;ch=getchar();}
		    while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
		    if(f) x=-x;
		    return x;    
		}
		template<typename T> inline void write(T x)
		{
		    if(x<0) pc('-'),x=-x;
		    if(x>9) write(x/10);
		    pc(x%10+'0');
		}
	};
	namespace math
	{
		inline int gcd(int a,int b)
		{
			int az=__builtin_ctz(a),bz=__builtin_ctz(b),z=(az>bz)?bz:az,t;
		    b>>=bz;
		    while(a) a>>=az,t=a-b,b=a,az=__builtin_ctz(t<0?-t:t),a=t<0?-t:t;
		    return b<<z;
		}
		inline int qmi(int a,int b,int p)
		{
			int res=1;
			while(b)
			{
				if(b&1) res=res*a%p;
				a=a*a%p;
				b>>=1;
			}
			return res;
		}
		const int MAXN=2e6+10;
		int my_fac[MAXN],my_inv[MAXN];
		void init_binom(int mod)
		{
			my_fac[0]=1;fo(i,1,min(MAXN,mod)-1) my_fac[i]=my_fac[i-1]*i%mod;
			my_inv[min(MAXN,mod)-1]=qmi(my_fac[min(MAXN,mod)-1],mod-2,mod);rep(i,min(MAXN,mod)-2,0) my_inv[i]=my_inv[i+1]*(i+1)%mod;
		}
		int binom(int a,int b,int mod)
		{
			if(a<b||b<0) return 0; 
			return my_fac[a]*my_inv[b]%mod*my_inv[a-b]%mod;
		}
	};
	using namespace IO;
	using namespace math;
	
	const int N=1e5+10,mod=998244353;
	int calc(int p,int k)
	{
		if(k==0) return 1;
	  	return qmi(p,k-1,mod)*(p-1)%mod;
	}
	int primes[N],cnt;
	bool vis[N];
	int mp[N],mpk[N],nompf[N],f[N];
	void get_primes(int n)
	{
	  f[1]=1;
	  fo(i,2,n)
	  {
	    if(!vis[i]) primes[++cnt]=i,mp[i]=i,mpk[i]=1,nompf[i]=f[1],f[i]=calc(i,1);
	    for(int j=1;j<=cnt&&i*primes[j]<=n;j++)
	    {
	      vis[i*primes[j]]=1;
	      if(!(i%primes[j]))
	      {
	        mp[i*primes[j]]=primes[j];
	        mpk[i*primes[j]]=mpk[i]+1;
	        nompf[i*primes[j]]=nompf[i];
	        f[i*primes[j]]=nompf[i]*calc(mp[i],mpk[i*primes[j]]);
	        break;
	      }
	      mp[i*primes[j]]=primes[j];
	      mpk[i*primes[j]]=1;
	      nompf[i*primes[j]]=f[i];
	      f[i*primes[j]]=f[i]*f[primes[j]];
	    }
	  }
	}
	int n,m;
	struct Mat{
		int a[64][64];
		Mat(){m1(a,0);}
		Mat operator* (const Mat& A)const
		{
			Mat res;
			fo(i,0,63) fo(k,0,63) fo(j,0,63) (res.a[i][k]+=a[i][j]*A.a[j][k])%=mod;
			return res;
		}
	}emp,t[20];
	Mat get(int n)
	{
		Mat res=emp;
		int now=0;
		while(n)
		{
			if(n&1) res=res*t[now];
			now++,n>>=1;
		}
		return res;
	}
	int get(int a,int b,int c)
	{
		int res=0;
		res=res*4+a;
		res=res*4+b;
		res=res*4+c;
		return res;
	}
	void main(){
		fo(i,0,63) emp.a[i][i]=1;
		fo(a,0,3) fo(b,0,3) fo(c,0,3) fo(d,0,3) t[0].a[get(a,b,c)][get(b,c,d)]=1;
		n=R,m=R;
		fo(i,1,m)
		{
			int a=R,b=R,c=R,d=R;
			t[0].a[get(a,b,c)][get(b,c,d)]=0;
		}
		fo(i,1,19) t[i]=t[i-1]*t[i-1];
		get_primes(n);
		int ans=0;
		fo(d,1,n) if(n%d==0)
		{
			Mat tmp=get(d);
			int sum=0;
			fo(i,0,63) (sum+=tmp.a[i][i])%=mod;
			(ans+=sum*f[n/d])%=mod;
		}
		write(ans*qmi(n,mod-2,mod)%mod),puts("");
	}
}
signed main(){
	
	gza::main();
}
```
