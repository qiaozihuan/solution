Shopping Plans 一条龙中的一题。求的是类似一些最优化问题的前 $k$ 优。

这种题的做法：

- 找到最优解状态，设其为初始状态 $B$。
- 对于其它状态，构造一种转换方案 $f(S)$，其由一种状态得出别的状态，需要满足三个条件：

1. 通过 $f(S)$，可以从 $B$ 到达所有状态。这保证了不漏。
2. 若将状态设为点，连有向边 $S\rightarrow f(S)$，对于每种状态 $S'$，$B$ 到 $S'$ 只有一条路径。这保证了不重。
3. 设状态 $S$ 的权值为 $v(S)$，则对于 $X\rightarrow Y$，有 $v(X)\le v(Y)$，即 $X$ 比 $Y$ 优。

这样我们就可以通过 $f(S)$，用类似 dijk 的方法：维护一个状态集合，每次取出当前最优解 $now$，计算 $now$ 的权值，然后将 $f(now)$ 加入集合。

对于这道题，将每个 $i$ 的 $P_{i,j}$ 排序，$B$ 就是每个位置取最小值。

我们的 $f(S)$ 构造也非常简单，考虑这样一个过程：$i$ 从 $1$ 遍历到 $n$，将当前选择的模型 $j$ 不断往 $j+1$ 移，直到移到 $S$ 的位置。由于排好序，这个过程很好地满足了上述的 $3$ 个条件。而且我们可以用二元组 $(i,j)$ 表示当前的状态。

可是这样 $f(S)$ 的状态个数是 $O(n)$ 的，复杂度高达 $O(nk\log nk)$。

关键在于遍历 $i$ 的过程，我们按照 $P_{i,2}-P_{i,1}$ 的值将 $i$ 排序，然后用孩子兄弟表示法就可以做到 $f(S)$ 的大小是 $O(1)$ 的，总复杂度 $O(n+k\log n)$。


```cpp
#include<bits/stdc++.h>
#define ll long long
#define L x<<1
#define R x<<1|1
#define mid ((l+r)>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define Root 1,1,n
#define OK Ll<=l&&r<=Rr
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
#define YY puts("Yes"),exit(0)
#define NN puts("No"),exit(0)
#define yy return puts("Yes"),void()
#define nn return puts("No"),void()
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(int x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
using namespace std;
const int N=5e5+5,M=1e6+5,inf=(1LL<<30)-1,mod=1e9+7;
const ll llf=1e18;
inline void add(int &a,int b){((a+=b)>=mod) and (a-=mod);}
inline int Add(int a,int b){return add(a,b),a;}
inline int mul(int a,int b){return 1LL*a*b%mod;}
inline void Mul(int &a,int b){a=mul(a,b);}
inline void red(int &a,int b){add(a,mod-b);}
inline int Red(int a,int b){return red(a,b),a;}
inline int qp(int a,ll b){if(!b)return 1;int c=qp(a,b>>1LL);Mul(c,c);if(b&1)Mul(c,a);return c;}
inline int INV(int x){return qp(x,mod-2);}
int n,k,sz[N];
vector<int>a[N];
struct node{
	int ps,g;
	ll s;
	bool friend operator<(node a,node b){
		return a.s>b.s;
	}
};
inline bool cmp(int x,int y){
	int A=a[x].size(),B=a[y].size();
	if(min(A,B)==1)return A>B;
	return a[x][1]-a[x][0]<a[y][1]-a[y][0];
}
int A[N];
inline void Main(){
	n=read(),k=read();
	ll S=0,Ans=0;
	repn(i){
		a[i].resize(sz[i]=read());
		for(auto &x:a[i])x=read();
		sort(a[i].begin(),a[i].end());
		S+=a[i][0];
	}
	repn(i)A[i]=i;
	sort(A+1,A+n+1,cmp);
	priority_queue<node>q;
	q.push({1,1,S});
	while(k){
		k--;
		int ps=q.top().ps,g=q.top().g;
		S=q.top().s,q.pop(),Ans+=S;
		ll nx;
		if(g!=sz[A[ps]])nx=S-a[A[ps]][g-1]+a[A[ps]][g],q.push({ps,g+1,nx});
		if(ps!=n&&g!=1&&sz[A[ps+1]]>1)nx=S-a[A[ps+1]][0]+a[A[ps+1]][1],q.push({ps+1,2,nx});
		if(ps!=n&&g==2&&sz[A[ps+1]]>1)nx=S-a[A[ps]][1]+a[A[ps]][0]-a[A[ps+1]][0]+a[A[ps+1]][1],q.push({ps+1,2,nx});
	}
	cout <<Ans;
}
signed main(){
	int T=1;
	while(T--)Main();
	return 0;
}

```
