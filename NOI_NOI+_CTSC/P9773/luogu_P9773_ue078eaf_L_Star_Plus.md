$l_i$ 与 $r_i$ 连边，每个点度数都是 $2$，所以一定是若干个环。对每个环分开考虑

每条边表示必须对两端的点进行题目所述的操作，可以当作给边定向，不妨令被 -1 的点指向被 +1 的点。

定向后，每个点 $x$ 只有两种情况：

- 出度和入度均为 $1$，$a_x=0$
- 出度或入度为 $2$，$a_x=2$

如果确定了环上有 $c$ 个点点权为 $2$，那么给边定向的方案数只有 $2$ 种，同时 $c$ 必须是个偶数。因此 $k$ 不是 $8$ 的倍数时方案数为 $0$。

这样就可以写出某个环 $G$ 的生成函数 $F(G)=\displaystyle \sum_{i=0}^{4n}2[i\bmod 8=0]{n \choose i/4}x^i$.

答案即为 $[x^k]\prod F(G_i) $。

直接暴力 NTT 依次把所有环的生成函数相乘，最坏复杂度是 $O(n^2 \log n)$。所以可以用一个堆，每次选两个最高次幂最小的多项式相乘，再把结果多项式扔到堆里，直到完成所有相乘，复杂度为 $O(n \log^2 n)$。

```cpp
# include <bits/stdc++.h>
namespace NFTS{
	const int M=998244353,g=3;
	std::vector<int> rev,roots{0,1};
	int powMod(int x,int n) {
		int r(1);
		while(n) {
			if(n&1) r=1LL*r*x%M;
			n>>=1; x=1LL*x*x%M;
		}
		return r;
	}
	void dft(std::vector<int> &a) {
		int n=a.size();
		if((int)rev.size()!=n) {
			int k=__builtin_ctz(n)-1;
			rev.resize(n);
			for(int i=0;i<n;i++) {
				rev[i]=rev[i>>1]>>1|(i&1)<<k;
			}
			
		}
		if((int)roots.size()<n) {
			int k=__builtin_ctz(roots.size());
			roots.resize(n);
			while((1<<k)<n) {
				int e=powMod(g,(M-1)>>(k+1));
				for(int i=1<<(k-1);i<(1<<k);i++) {
					roots[2*i]=roots[i];
					roots[2*i+1]=1LL*roots[i]*e%M;
				}
				k++;
			}
		}
		for(int i=0;i<n;i++) if(rev[i]<i) {
			std::swap(a[i],a[rev[i]]);
		}
		for(int k=1;k<n;k*=2) {
			for(int i=0;i<n;i+=2*k) {
				for(int j=0;j<k;j++) {
					int u=a[i+j];
					int v=1LL*a[i+j+k]*roots[k+j]%M;
					int x=u+v,y=u-v;
					if(x>=M) x-=M;
					if(y<0) y+=M;
					a[i+j]=x;
					a[i+j+k]=y;
				}
			}
		}
	}
	void idft(std::vector<int> &a) {
		int n=a.size();
		std::reverse(a.begin()+1,a.end());
		dft(a);
		int inv=powMod(n,M-2);
		for(int i=0;i<n;i++) {
			a[i]=1LL*a[i]*inv%M;
		}
	}
}
class polyS{
	void reverse() {
		std::reverse(a.begin(),a.end());
	}
public:
	static const int M=NFTS::M;
	static const int inv2=(M+1)/2;
	std::vector<int> a;
	polyS(){}
	polyS(int x){if(x) a={x};}
	polyS(const std::vector<int> _a) : a(_a) {}
	int size() const {return a.size();}
	int &operator[](int id) {return a[id];}
	polyS &operator *=(polyS rhs) {
		int n=size(),m=rhs.size(),tot=std::max(1,n+m-1);
		int sz=1<<std::__lg(tot*2-1);
		a.resize(sz);
		rhs.a.resize(sz);
		NFTS::dft(a);
		NFTS::dft(rhs.a);
//		printf("%d %d siz:%d\n",n,m,sz);
		for(int i=0;i<sz;i++) {
			a[i]=1LL*a[i]*rhs.a[i]%M;
		}
		NFTS::idft(a);
		return *this;
	}
	polyS operator *(polyS rhs) const {
	return polyS(*this)*=rhs;}
	void prt() {
		for(auto x:a) printf("%d ",x);
		puts("");
	}
};
# define N 200010
# define MOD 998244353
std::vector<int> e[N],vec,tp;
int fac[N],ifac[N];
bool vis[N];
void dfs(int x) {
	vis[x]=true;
	vec.push_back(x);
	for(auto v:e[x]) {
		if(!vis[v]) dfs(v);
	}
}
int qpow(int x,int p) {
	int res=1;
	while(p) {
		if(p&1) res=1ll*res*x%MOD;
		x=1ll*x*x%MOD; p>>=1;
	}
	return res;
}
int C(int n,int m) {
	return 1ll*fac[n]*ifac[m]%MOD*ifac[n-m]%MOD;
}
bool operator <(const polyS &i,const polyS &j) {
	return i.size()>j.size();
}
struct heap{
	polyS h[N];
	int siz;
	void push(polyS x) {
		h[++siz]=x;
		std::push_heap(h+1,h+siz+1);
	}
	void pop() {
		std::pop_heap(h+1,h+siz+1);
		siz--;
	}
	polyS top() {
		return h[1];
	}
}Q;
int main() {
	int n,i,x,y,key;
//	freopen("E.in","r",stdin);
	scanf("%d",&n);
	for(i=1;i<=n;i++) {
		scanf("%d%d",&x,&y);
		e[x].push_back(y);
		e[y].push_back(x);
	}
	scanf("%d",&key);
	if(key%8) return puts("0"),0;
	if(key/4>n) return puts("0"),0;
	fac[0]=1;
	for(i=1;i<=n;i++) fac[i]=1ll*fac[i-1]*i%MOD;
	ifac[n]=qpow(fac[n],MOD-2);
	for(i=n-1;i>=0;i--) ifac[i]=1ll*ifac[i+1]*(i+1)%MOD;
	for(i=1;i<=n;i++) if(!vis[i]) {
		vec.clear();
		dfs(i);
		int cnt=vec.size();
		tp.clear();
		
		for(int j=0;j<=cnt/2;j++) tp.push_back(2*C(cnt,j*2)%MOD);
//		printf("%d\n",i);
		Q.push(polyS(tp));
//		printf("%d\n",i);
	}
	while(Q.siz>1) {
		polyS s1,s2;
		s1=Q.top(); Q.pop();
		s2=Q.top(); Q.pop();
		Q.push(s1*s2);
	}
	printf("%d",Q.top().a[key/8]);
	return 0;
}
```
