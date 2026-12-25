现在有两堆卡牌，我们称之为 $A,B$ 堆。你需要在每张卡牌上填一个数，设两堆卡牌上填的数所构成的集合为 $S,T$。那么如果确定了 $S,T$ 分别是什么，那么在牌上填数的方案数就可以隔板法求出是 $\binom{n_1-1}{|S|-1}\times \binom{n_2-1}{|T|-1}$。

本题还要求满足若干限制，每个限制要求 $a_i\in S\wedge b_i\in T$ 或 $a_i\in T\wedge b_i\in S$。设 $s_i=\{a_i,b_i\}$，考虑一对 $(S,T)$ 是合法的需要满足什么条件：

- $\forall i,S\cap s_i\neq \emptyset$
- $\forall i,T\cap s_i\neq \emptyset$
- $\bigcup_i s_i\subseteq S\cup T$

为什么这样是对的？
显然这三个条件都是必要条件。
先考虑前两个条件，对于每个限制 $i$，如果 $S$ 或 $T$ 与 $s_i$ 不交，显然不合法。除此之外，如果有一个集合同时有 $a_i$ 和 $b_i$ 那就一定合法。所以在只考虑前两个条件的情况下，唯一会判断错误的情况就是形如 $S,T$ 都含有 $a_i$ 而都不含有 $b_i$。但此时 $S\cup T$ 中也一定没有 $b_i$，会被第三个条件卡掉。所以如果 $(S,T)$ 满足上述三个条件它就是合法的。

计数是容易的，先找出所以满足 $\forall i,S\cap s_i\neq \emptyset$ 的集合 $S$ 并计算其贡献系数，然后对于一个 $S$，合法的 $T$ 是一个超集，使用 FWT 做高维后缀和即可。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

inline ll read(){
	ll s=0,k=1;
	char c=getchar();
	while(c>'9'||c<'0'){
		if(c=='-') k=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		s=(s<<3)+(s<<1)+(c^48);
		c=getchar();
	}
	return s*k;
}

const int mod=1e9+7,N=(1<<20)+5;
int A,B,K,m,ok[N],f[N],S,inv[30],poc[N];

void Add(int &x,int y){
	x+=y;
	if(x>=mod) x-=mod;
}

ll C(int n,int m){
	if(n<m||n<0||m<0) return 0;
	ll ans=1;
	for(int i=n-m+1;i<=n;i++) (ans*=i)%=mod;
	for(int i=1;i<=m;i++) (ans*=inv[i])%=mod;
return ans;
}

void solve(){
	A=read();B=read();
	m=read();K=read();
	S=0;
	for(int s=0;s<1<<m;s++) ok[s]=0,f[s]=0,poc[s]=poc[s>>1]+(s&1);
	for(int i=1;i<=K;i++){
		int x=read(),y=read();
		S|=1<<x-1;S|=1<<y-1;
		ok[1<<x-1|1<<y-1]=1;
	}
	for(int j=0;j<m;j++)
		for(int i=0;i<1<<m;i++)
			if(i>>j&1) ok[i]|=ok[i^1<<j];
	int sta=(1<<m)-1;
	for(int s=0;s<1<<m;s++) if(!ok[sta^s]) f[s]=C(A-1,poc[s]-1);
	for(int j=0;j<m;j++)
		for(int i=0;i<1<<m;i++)
			if(!(i>>j&1)) Add(f[i],f[i|1<<j]);
	int ans=0;
	for(int s=0;s<1<<m;s++){
		if(!ok[sta^s]) ans=(ans+1ll*C(B-1,poc[s]-1)*f[S^(S&s)])%mod;
	}
	printf("%d\n",ans);
}

ll ksm(ll a,ll b){
	ll t=1;
	for(;b;b>>=1,a=a*a%mod)
		if(b&1) t=t*a%mod;
	return t;
}

int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	for(int i=1;i<=20;i++) inv[i]=ksm(i,mod-2);
	int T=read();
	while(T--) solve();
	return 0;
}
```
