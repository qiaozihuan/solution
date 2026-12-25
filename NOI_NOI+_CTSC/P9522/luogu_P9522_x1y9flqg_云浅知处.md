首先，当 $i<j$ 时，$T_i\le T_j$ 等价于 $s[i+1,j]\le s[i,j-1]$。

也就是说，区间 $[i,j-1]$ 内第一个满足 $s_k\neq s_{k+1}$ 的位置 $k$ 需要满足 $s_k\ge s_{k+1}$。

另一方面，如果 $i>j$，那么相当于区间 $[j,i-1]$ 内第一个满足 $s_k\neq s_{k+1}$ 的位置 $k$ 满足 $s_k\le s_{k+1}$。

称 $i<j$ 的限制 $T_i\le T_j$ 为第一类约束区间 $[i,j-1]$，否则为第二类约束区间 $[j,i-1]$。

直接记录 $f(i,j)$ 表示前 $i$ 个字符，$s_i=j$ 的方案数。转移时，我们分三种情况讨论：

- $s_i=s_{i+1}$：此时没有约束，直接转移 $f(i,j)\to f(i+1,j)$。
- $s_i>s_{i+1}$：枚举上一个 $s_k\neq s_{k+1}$ 的位置 $k$，那么要求 $i$ 能满足所有 $l>k,r\ge i$ 的 $[l,r]$ 的约束，也就是不能存在第二类约束区间，满足 $k<l\le i,r\ge i$。合法的 $k$ 是一段后缀，可以拿 set 简单维护得到这段后缀。得到合法后缀之后有 $f(k+1,j)-f(k,j)\to f(i+1,[x<j])$，可以简单做到 $O(1)$ 转移。
- $s_i<s_{i+1}$：类似。

综上，总复杂度 $O(n|\Sigma|+n\log n)$，其中 $|\Sigma|=26$。

```cpp
#include<bits/stdc++.h>

#define ll long long
#define mk make_pair
#define fi first
#define se second

using namespace std;

inline int read(){
	int x=0,f=1;char c=getchar();
	for(;(c<'0'||c>'9');c=getchar()){if(c=='-')f=-1;}
	for(;(c>='0'&&c<='9');c=getchar())x=x*10+(c&15);
	return x*f;
}

const int mod=1e9+7;
int ksm(int x,ll y,int p=mod){
	int ans=1;y%=(p-1);
	for(int i=y;i;i>>=1,x=1ll*x*x%p)if(i&1)ans=1ll*ans*x%p;
	return ans%p;
}
int inv(int x,int p=mod){return ksm(x,p-2,p)%p;}
mt19937 rnd(time(0));
int randint(int l,int r){return rnd()%(r-l+1)+l;}
void add(int &x,int v){x+=v;if(x>=mod)x-=mod;}
void Mod(int &x){if(x>=mod)x-=mod;}
int cmod(int x){if(x>=mod)x-=mod;return x;}

template<typename T>void cmax(T &x,T v){x=max(x,v);}
template<typename T>void cmin(T &x,T v){x=min(x,v);}

const int N=5e5+5;
const int D=26;
int f[N][D],n,m;
vector<int>L1[N],L2[N],R1[N],R2[N];
multiset<int>S1,S2;

signed main(void){

#ifndef ONLINE_JUDGE
	freopen("in.in","r",stdin);
#endif

	n=read(),m=read();
	for(int i=1;i<=m;i++){
		int l=read(),r=read();
		if(l<r)L1[l].emplace_back(r-1),R1[r-1].emplace_back(l);
		else L2[r].emplace_back(l-1),R2[l-1].emplace_back(r);
	}
	
	S1.insert(0),S2.insert(0);
	for(int i=0;i<D;i++)f[1][i]=1;
	for(int j:L1[1])S1.insert(1);
	for(int j:L2[1])S2.insert(1);
	for(int i=2;i<=n;i++){
		vector<int>g(D);int k=0,sum=0;
		for(int j=0;j<D;j++)add(f[i][j],f[i-1][j]);
		
		// s[i-1] > s[i]
		
		k=*--S2.end(),sum=0;
		for(int j=0;j<D;j++)g[j]=cmod(f[i-1][j]+mod-f[k][j]);
		for(int j=D-1;j>=0;j--)add(f[i][j],sum),add(sum,g[j]);
		
		// s[i-1] < s[i]
		
		k=*--S1.end(),sum=0;
		for(int j=0;j<D;j++)g[j]=cmod(f[i-1][j]+mod-f[k][j]);
		for(int j=0;j<D;j++)add(f[i][j],sum),add(sum,g[j]);
		
		for(int j:R1[i-1])S1.erase(S1.find(j));
		for(int j:R2[i-1])S2.erase(S2.find(j));
		for(int j:L1[i])S1.insert(i);
		for(int j:L2[i])S2.insert(i);
	}
	
	int ans=0;
	for(int j=0;j<D;j++)add(ans,f[n][j]);
	cout<<ans<<endl;

	return 0;
}
```
