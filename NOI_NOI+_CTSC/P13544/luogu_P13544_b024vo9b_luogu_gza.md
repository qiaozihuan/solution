模拟赛过了这个题，非常满意，所以来写个题解。

设 $s_{i,j}=\sum_{k=1}^{j}a_{i,k}$。

设 $f_i$ 为 $(1,1)$ 走到 $(2,i)$ 的最大收益，因为答案显然是 $\max\{f_i+\sum_{j=i}^{n}a_{3,j}\}$。

假设我们在计算 $f_x$，转移分为两种，都枚举了一个区间 $[l_i,r_i]$ 满足 $l_i \leq x \leq r_i$：

1. 第一次进入第二行就是这个区间：$\max_{l_i \leq k \leq x}(s_{1,k}+s_{2,x}-s_{2,k-1}-w_i) \to f_x$。
2. 从第二行前面的某个区间走过来的：$f_{l_i-1}+s_{2,x}-s_{2,l_i-1}-w_i \to f_x$。

观察到一类转移和其他的 $f$ 值无关，因此我们可以先做一类转移然后再做二类转移。

观察一类转移的条件，$l_i \leq k \leq x \leq r_i$，我们用扫描线去掉 $x \leq r_i$ 这个条件（从后往前扫描 $x$，碰到一个右端点等于 $x$ 的区间就加入），发现这个问题本质上是维护两个序列 $A,B$，需要我们支持单点修改 $A_i$，对于一个 $t$ 求 $\max\{A_i+B_j\}(1 \leq i \leq j \leq t)$，在线段树的每个节点上维护 $\max A$、$\max B$、和 $\max\{A_i+B_j\}(l \leq i \leq j \leq r)$，不难发现这是可以维护的。

然后观察二类转移，同样做扫描线，维护一个 multiset 存储合法的转移值有哪些就行。

代码；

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
			return my_fac[a]*my_inv[b]%mod*my_inv[a-b]%mod;
		}
	};
	using namespace IO;
	using namespace math;
	
	const int N=5e5+10;
	int n,q;
	int a[4][N],s[4][N];
	vector<pair<int,int> > vl[N],vr[N];
	vector<int> del[N];
	int f[N];
	//vl:l->r
	//vr:r->l
	#define now tr[u]
	#define ls tr[u<<1]
	#define rs tr[u<<1|1]
	struct info{
		int maxa,maxb,ans;
		info operator+ (const info& A)const
		{
			return {max(maxa,A.maxa),max(maxb,A.maxb),max({ans,A.ans,maxa+A.maxb})}; 
		}
	};
	struct Node{
		int l,r;
		info v;
	}tr[N<<2];
	void build(int u,int l,int r)
	{
		if(l==r) now={l,r,{-(int)1e18,s[1][l]-s[2][l-1],-(int)1e18+s[1][l]-s[2][l-1]}};
		else
		{
			now={l,r};
			int mid=l+r>>1;
			build(u<<1,l,mid);
			build(u<<1|1,mid+1,r);
			now.v=ls.v+rs.v;
		}
	}
	void update(int u,int x,int d)
	{
		if(now.l==now.r) now.v.maxa=max(now.v.maxa,d),now.v.ans=now.v.maxa+now.v.maxb;
		else
		{
			int mid=now.l+now.r>>1;
			if(x<=mid) update(u<<1,x,d);
			else update(u<<1|1,x,d);
			now.v=ls.v+rs.v;
		}
	}
	info query(int u,int l,int r)
	{
		if(l<=now.l&&now.r<=r) return now.v;
		else
		{
			int mid=now.l+now.r>>1;
			if(r<=mid) return query(u<<1,l,r);
			if(l>mid) return query(u<<1|1,l,r);
			return query(u<<1,l,r)+query(u<<1|1,l,r);
		}
	}
	multiset<int> st;
	void main(){
		n=R,q=R;
		fo(i,1,3) fo(j,1,n) a[i][j]=R,s[i][j]=s[i][j-1]+a[i][j];
		fo(i,1,q)
		{
			int l=R,r=R,w=R;
			vl[l].pb({r,w}),vr[r].pb({l,w});
		}
		build(1,1,n);
		rep(x,n,1)
		{
			for(auto i:vr[x])
			{
				int l,w;
				tie(l,w)=i;
				update(1,l,-w);
			}
			f[x]=query(1,1,x).ans+s[2][x];
		}
//		cout<<f[1]<<endl;
//		fo(i,1,n) write(f[i]),pc(' ');
//		puts("");
		f[0]=-1e18;
		fo(x,1,n)
		{
			for(auto i:del[x]) st.erase(st.find(i));
			for(auto i:vl[x])
			{
				int r,w;
				tie(r,w)=i;
				int val=f[x-1]-s[2][x-1]-w;
				del[r+1].pb(val);
				st.insert(val);
			}
			if(st.size()) f[x]=max(f[x],(*st.rbegin())+s[2][x]);
		}
//		fo(i,1,n) write(f[i]),pc(' ');
//		puts("");
		int ans=-1e18;
		rep(i,n,1) a[3][i]+=a[3][i+1]; 
		fo(i,1,n) ans=max(ans,f[i]+a[3][i]);
		write(ans),puts(""); 
	}
}
signed main(){
	gza::main();
}
```
