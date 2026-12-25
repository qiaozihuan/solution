### 思路

题目描述中的周期，在下面将称为**最小周期**，也就是所有满足 $f^p(x)=x$ 中最小的 $p$；下面的**周期**指的是满足 $f^p(x)=x$ 的所有 $p$。

设 $B_t=\sum\limits_{p_i|t} m_j$，也即以 $t$ 为周期的二进制串个数。

先看反过来的问题：给定排列 $f$ 和周期 $d$，如何求出有多少个二进制串以 $d$ 为周期。对每个置换环分别考虑，长度为 $L$ 的置换环的循环节长度是 $\gcd(L,d)$，对答案的贡献是 $2^{\gcd(L,d)}$；不同置换环互不影响，答案就是乘在一起。设长度为 $L$ 的置换环有 $c_L$ 个，则答案为 $2^{\sum\limits_{L=1}^nc_L\gcd(L,d)}$。

那么对于周期 $t$，可以列出方程 $2^{\sum\limits_{L=1}^n c_L\gcd(L,t)}=B_t$，也就是 $\sum\limits_{L=1}^n c_L\sum\limits_{d|L,d|t}\varphi(d)=\log_2 B_t$。

设 $c'_k=\sum\limits_{k|L}c_L$，方程即为 $\sum\limits_{d|t}\varphi(d)c'_d=\log_2 B_t$。

直接做的话方程太多了，对于每个 $1\le t\le 10^9$ 都有一个，能不能用什么性质减少未知数和方程的数量？

最帅气的地方在于：$p_1,p_2,\cdots,p_K$ 是**所有**可能出现的最小周期；换句话说，设 $P=\{p_i|1\le i\le K\}$，对于任何 $x\notin P$ 都有 $x$ 不可能成为任何一个二进制串的最小周期。

那么如果 $f$ 存在一个长度为 $L$ 的置换环，设 $d|L$，考虑如下构造：对于这个置换环，设为 $1,0,0,\cdots$（这里有 $d-1$ 个 $0$），作为循环节，重复 $\dfrac L d$ 次；其余置换环全部设为 $0$。那么这个串的最小周期是 $\operatorname{lcm}(d,1,1,\cdots)=d$。也就是，$L$ 的所有因数都可以成为至少一个二进制串的最小周期。

进一步，若 $c_L\ge 1$，则 $\forall d|L,d\in P$。我们求出最大的集合 $S\subseteq P$ 满足对于 $x\in S,\forall d|x,d\in S$，且 $1\le x\le n$，则 $S$ 是候选的置换环长度集合。

那么 $\forall x\notin S,c_x=0$，进一步有 $c'_x=0$。于是我们仅需关注 $x\in S$ 的 $c'_x$ 即可。这样就削减了未知数数量。

我们对 $t\in S$ 计算 $B_t$，取出所有 $t\in S$ 的方程 $\sum\limits_{d|t}\varphi(d)c'_d=\log_2 B_t$。由于 $t$ 的因数也都在 $S$ 中，可以莫反：$\varphi(t) c'_t=\sum\limits_{d|t}\mu(\dfrac t d)\log_2 B_d$。

也就是 $c'_t=\dfrac{1}{\varphi(t)}\sum\limits_{d|t}\mu(\dfrac t d)\log_2 B_d$。然后再用倍数形式的莫反有 $c_d=\sum\limits_{d|t}\mu(\dfrac t d)c_t'$。

这样就可以唯一解出一组 $c_L$ 了。如果求解过程中出现了非整数（例如求对数或除以 $\varphi(t)$ 的时候）就无解。使用 $c_L$ 构造 $f$ 是简单的。

需要注意到，上面算出来的 $c_L$ 只用到了部分方程，不一定满足所有条件，所以你需要实现一个 checker。

checker 的实现方法是：

- 判断 $0\le c_L\le n,\sum\limits_{L=1}^n Lc_L=n$ 是否成立。

- 计算 $B_{p_i}'=2^{\sum\limits_{L=1}^nc_L\gcd(L,p_i)}$。

- 计算 $m'_i=B'_{p_i}-\sum\limits_{p_j|p_i,j\neq i} m'_j$。

- 判断是否 $m'_i=m_i$。

- 进一步检查可能的最小周期集合是否为 $P$。求出所有出现了的环长的 $\operatorname{lcm}$，设其为 $T$，判断 $T$ 的所有因数的集合是否为 $P$ 即可。

简单解释一下最后一步的正确性。设环长为 $L_1,L_2,\cdots$，设 $d_i|L_i$，则最小周期形如 $\operatorname{lcm}(d_1,d_2,\cdots)$。显然有其为 $T$ 的因数。

反过来，对于任何一个 $T$ 的因数，对每个质因数 $p^e$ 考虑。设 $p^{e_L}|L_i$，其中 $e_L$ 最大，那么 $e\le e_L$。选取 $d_i|L_i$ 使得 $p^e|d_i,p^{e+1}\nmid d_i$ 即可。

一旦因数个数大于 $K$ 立刻推出返回无解，因此最后的步骤是 $O(K)$ 的。

时间复杂度 $O(n\log n+nK+K^2)$。

### 代码

```cpp
#include<bits/stdc++.h>
#define File(a) freopen(#a".in","r",stdin);freopen(#a".out","w",stdout)
#define ll long long
#define F(i,a,b) for(int i(a),i##i##end(b);i<=i##i##end;++i)
#define R(i,a,b) for(int i(a),i##i##end(b);i>=i##i##end;--i)
using namespace std;
istream& operator>>(istream&in,__int128&x){
	string qwq;
	in>>qwq;x=0;
	F(i,0,qwq.size()-1) x=x*10+qwq[i]-'0';
	return in;
}
int __lg(__int128 v){
	int cnt=-1;
	while(v){
		v>>=1;
		++cnt;
	}
	return cnt;
}
const int MAXN=101,MAXK=1e3+5;
int n,k,p[MAXK],f[MAXN];
__int128 m[MAXK];
bool inP[MAXN],inS[MAXN];
vector<int>pr;
int vis[MAXN],mu[MAXN],phi[MAXN];
void init(){
	vis[1]=1;phi[1]=mu[1]=1;
	F(i,2,n){
		if(!vis[i]) vis[i]=i,pr.push_back(i),mu[i]=-1,phi[i]=i-1;
		for(int j:pr){
			int ii=i*j;
			if(ii>n) break;
			vis[ii]=j;
			if(vis[i]==j){
				phi[ii]=phi[i]*j;
				mu[ii]=0;
				break;
			}else phi[ii]=phi[i]*(j-1),mu[ii]=-mu[i];
		}
	}
}
int expo[MAXN];
bool dfs(int step,ll mul){
	if(mul>p[k]) return 0;
	if(step==pr.size()){
		F(i,1,k) if(p[i]==mul) return 1;
		return 0;
	}
	if(!dfs(step+1,mul)) return 0;
	F(i,1,expo[pr[step]]){
		mul*=pr[step];
		if(!dfs(step+1,mul)) return 0;
	}
	return 1;
}
vector<int>dv[MAXN];
__int128 B[MAXN],BB[MAXK],mm[MAXK];
int lgB[MAXN],cc[MAXN],c[MAXN];
bool check(){
	int sum=0;
	F(i,1,n){
		if(c[i]<0||c[i]>n) return 0;
		sum+=i*c[i];
	}
	if(sum!=n) return 0;
	F(i,1,k){
		sum=0;
		F(L,1,n) sum+=c[L]*__gcd(L,p[i]);
		BB[i]=__int128(1)<<sum;
	}
	F(i,1,k){
		mm[i]=BB[i];
		F(j,1,i-1) if(p[i]%p[j]==0) mm[i]-=mm[j];
		if(mm[i]!=m[i]) return 0;
	}
	F(i,1,n) if(c[i]){
		int qwq=i;
		static int e[MAXN];
		memset(e,0,sizeof(int)*(n+1));
		while(qwq!=1){
			++e[vis[qwq]];
			qwq/=vis[qwq];
		}
		F(i,1,n) expo[i]=max(expo[i],e[i]);
	}
	return dfs(0,1);
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	cin>>n>>k;init();
	F(i,1,k){
		cin>>p[i];
		if(p[i]<=n) inP[p[i]]=1;
	}
	F(i,1,k) cin>>m[i];
	F(i,1,n) for(int j=i;j<=n;j+=i) dv[j].push_back(i);
	F(i,1,n) if(inP[i]){
		bool flag=1;
		for(int j:dv[i]) if(j!=i) flag&=inS[j];
		inS[i]=flag;
	}
	F(i,1,k){
		if(p[i]>n) break;
		for(int j=p[i];j<=n;j+=p[i]) B[j]+=m[i];
	}
	F(i,1,n) if(inS[i]){
		lgB[i]=__lg(B[i]);
		if(lgB[i]==-1||(__int128(1)<<lgB[i])!=B[i]){
			cout<<"impossible";
			return 0;
		}
	}
	F(i,1,n) if(inS[i]){
		for(int j:dv[i]) cc[i]+=mu[i/j]*lgB[j];
		if(cc[i]%phi[i]!=0){
			cout<<"impossible";
			return 0;
		}
		cc[i]/=phi[i];
	}
	F(i,1,n) if(inS[i]) for(int j=i;j<=n;j+=i) c[i]+=mu[j/i]*cc[j];
	if(!check()){
		cout<<"impossible";
		return 0;
	}
	int tot=0;
	F(L,1,n) F(i,1,c[L]){
		F(j,1,L-1) f[tot+j]=tot+j+1;
		f[tot+L]=tot+1;
		tot+=L;
	}
	F(i,1,n) cout<<f[i]<<" ";
	return 0;
}
```
