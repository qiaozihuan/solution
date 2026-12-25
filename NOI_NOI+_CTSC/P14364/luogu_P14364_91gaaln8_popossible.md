### P14364 [CSP-S 2025] 员工招聘 / employ

先考虑是个排列，所以说能想到的处理方法应该不多？

考虑被拒绝或者放弃的人数不降，所以说安排一个位置时，主动放弃或是被接受的的人的集合都是逐步增大或减小，所以，个人认为只能记录放弃或者被接受的人数，因此可以想到某一部分的贡献先后处理。

现在考虑后一部分贡献延后，设 $f_{i,j,k}$ 表示假设当前考虑了 $[1,i]$ 的位置，一共在前 $i$ 个位置钦定了 $j$ 个被接受，还有 $k$ 个位置填具体的数，那么讨论具体贡献，记 $s1_i$ 表示 $c_j=i$ 的个数，$s2_i$ 表示 $s1_j$ 的前缀和，$s0_i$ 表示前 $i$ 个位置 $s_i=0$ 的个数。

+ 当前位置钦定被接受，要求 $s_i=1$，那么 $f_{i-1,j,k} \to f_{i,j+1,k+1}$。

+ 当前位置钦定被拒绝，要求 $s_i=0$，那么可以填任意数，在最后计算贡献就行，只用考虑延后贡献，因为当前被拒绝人数加 $1$，所以 $c=i-j+1$ 的这些人要被拿来算前面 $k$ 个未填数位置的贡献，那么枚举填多少个数，设为 $t$，那么 $f_{i-1,j,k}\times \dbinom{s1_{i-j+1}}{t}\times\dbinom{k}{t}\times t! \to f_{i,j,k-t}$。
+ 当前位置钦定自动放弃，要求 $s_i=1$，对比上一种情况，只用多考虑当前位置的选择，前面一共拒绝了 $i-j$ 个数，那么这个位置在 $s2_{i-j}-(j-k)-(i-j-s0_i)$ 个数中选，那么转移只多乘了这一项。

所以直接做就行，最后还要计算还没被计算贡献的 $k$ 个位置的答案，所以对于一项 $f_{n,i,j},i\ge m$，答案是 $f_{n,i,j} \times \dbinom{s2_n-s2_{n-i}}{j}\times s0_n!$，时间复杂度 $O(n^3)$，有人可能认为是 $O(n^4)$ 的，因为要枚举 $t$，但是，我们直接列一下转移的次数，
$$
\sum_{i=1}^n\sum_{j=0}^i\sum_{k=0}^j (1+\sum_{t=0}^{min(c_{i-j+1},k)} 1) =O(n^3)
$$
所以就是 $O(n^3)$ 的。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define int ll
typedef long long ll;
typedef unsigned long long ull;

#define mk make_pair
#define fi first
#define se second
typedef pair<int,int> pii;
typedef pair<double,double> pdd;

#define ReadIn(s) freopen(s,"r",stdin)
#define OutPut(s) freopen(s,"w",stdout)

#define btpcll(x) __builtin_popcountll(x)
#define btpc(x) __builtin_popcount(x)

#define eb emplace_back
#define sz(x) (int)(x.size())

template<typename T>
void read(T &x){
	x=0;char c=getchar();T neg=0;
	while(!isdigit(c)) neg|=!(c^'-'),c=getchar();
	while(isdigit(c)) x=(x<<3)+(x<<1)+(c^48),c=getchar();
	if(neg) x=(~x)+1;
}
template<typename T,typename ...Args>
void read(T &x,Args &...args) {
	read(x);read(args...);
}

const int M=3e5+10;
const int inf=0x3f3f3f3f3f3f3f3f;
const double eps=1e-10;
const int p=998244353 ;

inline int comp (double x,double y) {
	if(x-y>eps) return 1;
	if(y-x>eps) return -1;
	return 0;
}

bool Mst;
//in this

int fr[M] ;
int ifr[M] ;
int expow(int x,int y) {
	int res=1;
	for(;y;y>>=1,x=x*x%p) if(y&1) res=res*x%p ;
	return res;
}
inline int Inv(int x) {
	return expow(x,p-2) ;
}

void Init (int M=M-1) {
	fr[0]=ifr[0]=1;
	for(int i=1;i<=M;i++) fr[i]=fr[i-1]*i%p;
	ifr[M]=Inv(fr[M]) ;
	for(int i=M-1;i;i--) ifr[i]=ifr[i+1]*(i+1)%p;
}
inline int C(int n,int m) {
	if(n<0||m<0||n<m) return 0;
	return fr[n]*ifr[m]%p*ifr[n-m]%p;
}

int n,m ;
int f[2][510][510] ;
int c[M] ;
int sum[M] ;

char s[M] ;

void solve() {
	read(n,m) ;
	scanf("%s",s+1) ;
	for(int i=1;i<=n;i++) {
		int x;read(x) ;
		c[x]++ ;
	}
	
	sum[0]=c[0] ;
	for(int i=1;i<=n;i++) sum[i]=sum[i-1]+c[i] ;
	
	f[0][0][0]=1; 
	
	int s0=0;
	
	for(int i=0,o=1;i<n;i++,o^=1) {
		s0+=(s[i+1]=='0') ;
		for(int j=0;j<=i;j++) {
			for(int k=0;k<=j;k++) f[o][j][k]=0;
		}
		for(int j=0;j<=i;j++) {
			for(int k=0;k<=j;k++) {
				int s=c[i-j+1] ;
				for(int t=0;t<=k&&t<=s;t++) {
					if(::s[i+1]=='1') {
						(f[o][j][k-t]+=f[o^1][j][k]*(sum[i-j]-(j-k)-(i-j-s0))%p*C(s,t)%p*C(k,t)%p*fr[t])%=p;
					}
					else {
						(f[o][j][k-t]+=f[o^1][j][k]*C(s,t)%p*C(k,t)%p*fr[t])%=p;
					}
				}
				if(::s[i+1]=='1') (f[o][j+1][k+1]+=f[o^1][j][k])%=p;
			}
		}
	}
	
	int Ans=0;
	
	for(int i=m;i<=n;i++) {
		int k=sum[n]-sum[n-i] ;
		for(int j=0;j<=i;j++) (Ans+=f[n&1][i][j]*C(k,j)%p*fr[j])%=p;
	}
	
	cout<<Ans*fr[s0]%p;
	
}

//
bool Med;

signed main() {
	
	Init();
	
	solve() ;
	
	cerr<<"\n";
	cerr<<"Memory:"<<(&Mst-&Med)/1024.0/1024<<" MB\n";
	cerr<<"Time:"<<clock()/1.0/CLOCKS_PER_SEC*1000.0<<" ms\n";
	
	return 0;
}
```
