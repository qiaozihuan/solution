好玩！

我们用 $(i,j,k)$ 描述一个三角形，指的是由第 $i$ 条左斜道路、第 $j$ 条水平道路、第 $k$ 条右斜道路围成的三角形。注意到任意三条路径并不一定能围成三角形，但先不管。

对于描述为 $(i,j,k)$ 的三角形，满足怎样的条件能使得它是“连通正三角形路口”？

- 需要能相互到达，$a_i=b_j=c_k$；
- 然后它要是三角形，即三条路径两两有交，$i+j \ge n,i+k \ge n,j+k \ge n$；
- 并且这三条路径的交点不是同一点，$i+j+k \ne 2n$。

上面可以手模得出，因此就转化为求满足上述条件的 $(i,j,k)$ 三元组个数。

---

根据条件的原意义，**不满足条件 $3$ 的三元组一定满足条件 $2$**。所以答案可以容斥成同时满足条件 $1$ 和条件 $2$ 的三元组个数，减去满足条件 $1$、不满足条件 $3$ 的三元组个数。

- 计算同时满足条件 $1$ 和条件 $2$ 的三元组个数：

对于 $a_i=b_j=c_k=0/1$ 分别做。

考虑从小到大枚举 $i$，每次新加入能满足条件的 $(j,k)$，这里大概是在以 $j,k$ 大小为坐标轴的平面上，每次加一列和一行的一部分，可以前缀和优化到 $O(n)$。

- 计算满足条件 $1$、不满足条件 $3$ 的三元组个数：

同样对于 $a_i=b_j=c_k=0/1$ 分别做。

不满足条件 $3$，所以 $i+j+k=2n$，这个卷积卷一下就好了。因为没有模数，需要 FFT，是 $O(n \log n)$ 的。

---

时间复杂度 $O(\sum n \log n)$。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define i128 __int128
#define ll long long
#define ull unsigned long long
#define db double
#define ldb long double
#define Pii pair<int,int>
#define fi first
#define se second
#define f(x,y) fixed<<setprecision(y)<<x
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,rp,stdin),p1==p2)?EOF:*p1++)

#define ima complex<db>
#define poly vector<ima>

using namespace std;
const int N=1e5+10;
const ldb pi=acos(-1);
const int rp=1e6+10;

int n; ll ans,sa[N],sb[N],sc[N]; string a,b,c;
int to[N]; poly A,B,C;
char buf[rp],*p1=buf,*p2=buf;

inline int read()
{
	int x=0,f=1; char c=0;
	while(!isdigit(c)) {if(c=='-') f=-1; c=gc();}
	while(isdigit(c)) x=(x<<3)+(x<<1)+(c^48),c=gc();
	return x*f;
}

inline char read_ch()
{
	char c=0;
	while((!isalpha(c))&&(!isdigit(c))) c=gc();
	return c;
}

//Poly begin

inline void Init(int k)
{
	for(int i=0;i<(1<<k);++i)
		to[i]=(to[i>>1]>>1)|((i&1)<<(k-1));
}

inline void fft(poly &A,int n,int fl)
{
	for(int i=0;i<n;++i) if(i<to[i]) swap(A[i],A[to[i]]);
	for(int i=1;i<n;i<<=1)
	{
		ima la=exp(ima(0,fl*pi/i));
		for(int j=0;j<n;j+=i+i)
		{
			ima nw=ima(1,0);
			for(int k=j;k<i+j;++k)
			{
				ima x=A[k],y=nw*A[k+i];
				A[k]=x+y; A[k+i]=x-y; nw*=la;
			}
		}
	}
}

inline void Mul(poly &A,poly B,int n,int m,int lmt)
{
	int len=1;
	while(len<n+m) len<<=1;
	Init(log2(len));
	poly C(len,0); A.resize(len);
	for(int i=0;i<m;++i) C[i]=B[i];
	fft(A,len,1); fft(C,len,1);
	for(int i=0;i<len;++i) A[i]*=C[i];
	fft(A,len,-1);
	for(int i=0;i<len;++i) A[i]/=len;
	while(A.size()>lmt) A.pop_back();
}

//Poly end

inline ll ge1(char ch)
{
	ll res=0,ans=0;
	for(int i=1;i<=n;++i) sa[i]=sa[i-1]+(a[i-1]==ch);//前缀和
	for(int i=1;i<=n;++i) sb[i]=sb[i-1]+(b[i-1]==ch);
	for(int i=1;i<=n;++i) sc[i]=sc[i-1]+(c[i-1]==ch);
	for(int i=0;i<n;++i)
	{
		ll la=res;
		res+=(sb[n]-sb[max(n-i,i)-1])*(sc[n-i]-sc[n-i-1]);//k=n-i的可以加入
		res+=(sc[n]-sc[max(n-i,i)-1])*(sb[n-i]-sb[n-i-1]);//j=n-i的可以加入
		if(n-i+n-i>=n) res-=(sc[n-i]-sc[n-i-1])*(sb[n-i]-sb[n-i-1]);//算重了j=k=n-i
		ans+=res*(sa[i]-sa[max(i-1,0)]);//i
	}
	return ans+res*(sa[n]-sa[n-1]);//补上i=n
}

inline ll ge2(char ch)
{
	A.clear(); A.resize(n+1);
	B.clear(); B.resize(n+1);
	C.clear(); C.resize(n+1);
	for(int i=1;i<=n;++i) A[i]+=a[i-1]==ch;
	for(int i=1;i<=n;++i) B[i]+=b[i-1]==ch;
	for(int i=1;i<=n;++i) C[i]+=c[i-1]==ch;
	Mul(A,B,n+1,n+1,(n+1)*2); Mul(A,C,(n+1)<<1,n+1,(n+1)*3);//卷起来
	return (ll)(A[n+n].real()+0.5);//i+j+k=2n
}

inline void solve()
{
	cin>>n>>a>>b>>c;
	cout<<ge1('0')+ge1('1')-ge2('0')-ge2('1')<<"\n";//对于 0 和 1 分别做
}

signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	int t; cin>>t;
	while(t--) solve();
	return 0;
}
```
:::
