有点太典了。

## 一.题目大意

给出一些模式串，问有多少种构造字符串 $S$ 的方案使得 $S$ 中不包含任何模式串。

考虑如何判断当前构造的字符串是否包含任意一个模式串。容易想到我们对于模式串构建一个 AC 自动机，若当前状态到根节点的路径上存在某个状态是某个模式串的结束状态，那么当前字符串就包含至少一个模式串。

所以我们不难想到 AC 自动机上 DP。

设 $dp_{i,j}$ 表示当前已经构造了 $i$ 个字符，且在自动机上的状态为 $j$ 时的方案数。

很简单的，有：

$$
dp_{i+1,nxt_{j,k}}\leftarrow dp_{i,j}
$$

其中，$nxt_{j,k}$ 和 $j$ 不经过某个模式串的结束状态。

这样的时间复杂度为 $O(NQ|\sum|)$ 的，不能通过。但是我们发现 $dp_i$ 到 $dp_{i+1}$ 的转移和 $i$ 的值具体是什么无关，而且总字符数非常少，所以不难想到矩乘优化。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll M=1e5+10;
const ll N=102,K=27;
const ll mod=1e9+7;

ll n,q,x,ans;
string s;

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
	
	inline Matrix(ll _n,ll _m){n=_n,m=_m,init();return;}
	
	inline void init(){memset(a,0,sizeof a);return;}
	
	inline void E(ll op){
		
		n=op,m=op;init();
		
		for(int i=1;i<=op;i++) a[i][i]=1;
		return;
	}
	
	inline Matrix operator * (const Matrix x) const{
		
		Matrix ans(n,x.m);
		
		for(int i=1;i<=n;i++) for(int k=1;k<=m;k++) if(a[i][k]) for(int j=1;j<=x.m;j++) ans.a[i][j]=(ans.a[i][j]+1ll*a[i][k]*x.a[k][j])%mod;
		return ans;
	}
};

inline Matrix ksm(Matrix A,ll b){
	
	Matrix ans(A.n,A.n),res=A;
	ans.E(A.n);
	
	while(b){
		
		if(b&1) ans=ans*res;
		res=res*res;
		
		b>>=1;
	}
	return ans;
}

int main(){
	
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	
	cin>>n>>q;
	while(q--) cin>>x>>s,T.insert(s);
	T.get_fail();
	
	Matrix A(T.tot+1,T.tot+1),B(T.tot+1,1);
	B.a[1][1]=1;
	
	for(int j=0;j<=T.tot;j++) for(int k=0;k<26;k++) if(!T.ed(T.ch(j,k))&&!T.ed(j)) A.a[T.ch(j,k)+1][j+1]++;
	
	A=ksm(A,n)*B;
	
	for(int i=0;i<=T.tot;i++) ans=(ans+A.a[i+1][1])%mod;
	cout<<ans<<'\n';
	
	return 0;
}
```
:::
