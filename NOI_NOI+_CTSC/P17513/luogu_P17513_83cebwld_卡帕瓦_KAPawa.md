这题都出烂了，怎么还在出（（（

首先看到题目数据范围限制，考虑直接在 AC 自动机上 DP。设 $dp_{i,j}$ 为当前填到了第 $i$ 位，且在 AC 自动机上的状态为 $j$ 时的方案数。那么转移式即为：

$$
dp_{i,j}\leftarrow dp_{i-1,k}
$$

条件为 $j$ 不是一个字符串的结尾，且 $k$ 不是一个字符串的结尾。然后发现这个转移方程和 $i$ 具体值无关而且 $n$ 很大，所以考虑矩乘优化。

那么这个某一位只能填某个字符的条件，你分段做矩乘就好了。每个没有限制的区间矩乘优化，有限制的单独做一次转移。

这样的时间复杂度是 $O(km^3\log n)$ 的，不太行。继续考虑经典 trick，把转移矩阵的 $2^k$ 幂都存下来，快速幂的时候倍增做。这样每次快速幂只有向量乘矩阵，也就是 $O(km^2\log n+n^3)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=102,M=525,K=27,S=62;
const ll mod=998244353;

ll n,q,k,ans;
string s;
struct node{ll x;char c;}a[M];

struct DFA{
	
	ll tot;
	struct node{ll fail,ch[K];bool ed;}tr[N];
	queue<ll> Q;
	
	#define fail(p) tr[p].fail
	#define ch(p,i) tr[p].ch[i]
	#define ed(p) tr[p].ed
	
	inline void insert(string s){
		
		ll p=0;
		for(auto c:s){
			
			if(!ch(p,c-'a')) ch(p,c-'a')=++tot;
			p=ch(p,c-'a');
		}
		
		return ed(p)=true,void();
	}
	
	inline void get_fail(){
		
		for(int i=0;i<26;i++) if(ch(0,i)) Q.push(ch(0,i));
		while(!Q.empty()){
			
			ll u=Q.front();Q.pop();
			ed(u)|=ed(fail(u));
			
			for(int i=0;i<26;i++){
				
				if(ch(u,i)) fail(ch(u,i))=ch(fail(u),i),Q.push(ch(u,i));
				else ch(u,i)=ch(fail(u),i);
			}
		}
		
		return;
	}
}T;

struct Matrix{
	
	ll n,m,a[N][N];
	
	inline void init(ll _n=0,ll _m=0){n=_n,m=_m,memset(a,0,sizeof a);return;}
	
	inline void E(ll op){
		
		n=op,m=op;init();
		
		for(int i=1;i<=op;i++) a[i][i]=1;
		return;
	}
	
	inline Matrix operator * (const Matrix x) const{
		
		Matrix ans;ans.init(n,x.m);
		
		for(int i=1;i<=n;i++) for(int k=1;k<=m;k++) if(a[i][k]) for(int j=1;j<=x.m;j++) ans.a[i][j]=(ans.a[i][j]+a[i][k]*x.a[k][j])%mod;
		return ans;
	}
	
}Bg,Base[S],cur[K];

int main(){
	
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	
	cin>>n>>k>>q;
	for(int i=1;i<=k;i++) cin>>a[i].x>>a[i].c;
	
	while(q--) cin>>s,T.insert(s);
	T.get_fail();
	
	Base[0].init(T.tot+1,T.tot+1),Bg.init(T.tot+1,1);
	Bg.a[1][1]=1;
	
	for(int i=0;i<26;i++) cur[i].init(T.tot+1,T.tot+1);
	
	for(int j=0;j<=T.tot;j++) for(int k=0;k<26;k++) if(!T.ed(T.ch(j,k))&&!T.ed(j)) Base[0].a[T.ch(j,k)+1][j+1]++;
	for(int i=1;i<S;i++) Base[i]=Base[i-1]*Base[i-1];
	
	for(int k=0;k<26;k++) for(int j=0;j<=T.tot;j++) if(!T.ed(T.ch(j,k))&&!T.ed(j)) cur[k].a[T.ch(j,k)+1][j+1]++;
	
	sort(a+1,a+1+k,[](node a,node b){return a.x<b.x;});
	
	ll lst=0;
	for(int i=1;i<=k;i++){
		
		ll cnt=a[i].x-lst-1;
		for(int j=S;~j;j--) if((cnt>>j)&1) Bg=Base[j]*Bg;
		
		Bg=cur[a[i].c-'a']*Bg,lst=a[i].x;
	}
	
	ll cnt=n-lst;
	for(int j=S;~j;j--) if((cnt>>j)&1) Bg=Base[j]*Bg;
	
	for(int i=0;i<=T.tot;i++) ans=(ans+Bg.a[i+1][1])%mod;
	cout<<ans<<'\n';
	
	return 0;
}
```

这题和 K==S 除了分段之外有啥区别吗。
