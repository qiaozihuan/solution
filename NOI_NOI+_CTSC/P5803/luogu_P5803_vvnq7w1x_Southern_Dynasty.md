神秘做法。

首先 $p_2,...,p_{n-1}$ 能拼成一棵树当且仅当 $\min_id_i\ge 0$，其中 $d_i=-(i-1)+\sum_{j}[p_j<i]$。设 $occ_p$ 表示 $p$ 中本质不同的数的数量。

接下来取出 $1\sim n$ 的路径 $S$。考虑到 $d$ 的本质是 $cnt-rk$，那么对于其余点的影响实际是 $d_i\leftarrow d_i-1$。因此所有 $d_i=0$ 的数都必须在 $S$ 中（$n$ 不考虑）。显然，$d_i$ 的极小值一定都在 $p$ 中出现。故对于序列 $p$，$dis(1,n)$ 的下界是 $\sum [d_i=0]$，上界是 $occ_p$。

枚举 $S$ 中的点，剩下的点一定填一个前缀。不妨反过来枚举这个前缀，则后面的散点也一定是最小的几个（调整之后不劣）。大概长成下面这样：

```cpp
for(int i=2*n-2;i;--i) nxt[i]=(a[i]!=a[i+1])?i+1:nxt[i+1];
for(int i=1;i<n;++i){
	S={1,...,i},T={};
	int p=i;
	for(int j=1;j<n-i;++j) p=nxt[p],T=T+{p};
}
```

不妨从大到小枚举 $i$，描述 $T$ 的变化：

- 若 $a_{i}=a_{i-1}$，则 $p\leftarrow nxt_p$，并将其添加到 $T$ 中。
- 否则将 $a_{i}$ 移到 $T$ 里。

考虑不在树中的点，那么操作形如：删点，在**最左侧**加入一个点，查询前 $k$ 大权值之和。注意到 $|S|$ 越大，可构造出的 $dep$ 就越大，故查询的 $k$ 是单调递增的，可以使用链表 $O(n)$ 维护。

现在只需要判断 $S,T$ 能否组成一棵树。$\le S$ 的部分可以直接预处理。于是只需维护 $T$ 中元素的 $\min d$，操作相当于在最左/右侧加一个数，所以是可以 $O(1)$ 维护的。于是做到了 $O(n)$。

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define gt getchar
#define pt putchar
#define fst first
#define scd second
#define SZ(s) ((int)s.size())
#define all(s) s.begin(),s.end()
#define pb push_back
#define eb emplace_back
typedef long long ll;
typedef double db;
typedef long double ld;
typedef unsigned long long ull;
typedef unsigned int uint;
const int N=2e5+5;
using namespace std;
using namespace __gnu_pbds;
typedef pair<int,int> pii;
template<class T,class I> inline bool chkmax(T &a,I b){return b>a?a=b,1:0;}
template<class T,class I> inline bool chkmin(T &a,I b){return b<a?a=b,1:0;}
inline bool __(char ch){return ch>=48&&ch<=57;}
template<class T> inline void read(T &x){
	x=0;bool sgn=0;static char ch=gt();
	while(!__(ch)&&ch!=EOF) sgn|=(ch=='-'),ch=gt();
	while(__(ch)) x=(x<<1)+(x<<3)+(ch&15),ch=gt();
	if(sgn) x=-x;
}
template<class T,class ...I> inline void read(T &x,I &...x1){
	read(x);
	read(x1...);
}
template<class T> inline void print(T x){
	static char stk[70];short top=0;
	if(x<0) pt('-');
	do{stk[++top]=x>=0?(x%10+48):(-(x%10)+48),x/=10;}while(x);
	while(top) pt(stk[top--]);
}
template<class T> inline void printsp(T x){
	print(x);
	putchar(' ');
}
template<class T> inline void println(T x){
	print(x);
	putchar('\n');
}
int n,a[N],nxt[N],all,pre[N],suf[N];
bool vis[N];
ll ans[N];
inline void del(int x){
	int L=pre[x],R=suf[x];
	suf[L]=R,pre[R]=L;
}
inline void ins(int x){
	int y=suf[0];
	suf[0]=x,pre[x]=0,suf[x]=y,pre[y]=x;
}
inline pii operator+(const pii &a,const pii &b){
	pii c;
	c.fst=min(a.fst,b.fst);
	if(a.fst==c.fst) c.scd+=a.scd;
	if(b.fst==c.fst) c.scd+=b.scd;
	return c;
}
pii s[N];
signed main(){
	read(n);
	for(int i=1;i<=2*n-2;++i) read(a[i]);
	sort(a+1,a+2*n-1);
	for(int i=1;i<=2*n-2;++i) all+=(a[i]!=a[i-1]),vis[i]=1;
	nxt[2*n-2]=2*n-1;
	for(int i=2*n-3;i;--i) nxt[i]=(a[i]==a[i+1])?nxt[i+1]:i+1;
	int p=n-1,lst=1,k=0;
	for(int i=1;i<n;++i) k+=(a[i]!=a[i-1]),vis[i]=0,ans[i]=-1;
	for(int i=1;i<=2*n-1;++i) pre[i]=i-1,suf[i]=i+1;
	pre[n]=0,suf[0]=n;
	s[0]={1e9,0};
	for(int i=1;i<n;++i){
		s[i]=s[i-1];
		if(a[i]!=a[i-1]) s[i]=s[i]+pii(1-a[i]+i-1,1);
	}
	int it=2*n-1,cnt=0;
	ll sum=0;
	pii S(1e9,0);
	for(int i=n-1;i;--i){
		pii mn=s[i]+S;
		if(mn.fst>=0){
			int L=mn.scd,R=k+n-1-i;
			chkmax(L,lst);
			while(L<=R){
				it=pre[it],sum+=a[it],cnt++;
				if(cnt>=L) ans[cnt]=sum;
				if(cnt==R) break;
			}
			lst=R+1;
		}
		if(a[i]==a[i-1]){
			p=nxt[p];
			if(p>2*n-2) break;
			S=S+pii(1-a[p]+n-1,1),S.fst--;
			del(p),ins(i);
			if(p>=it) sum+=a[pre[it]]-a[p],it=pre[it];
			vis[i]=1,vis[p]=0;
		}else{
			k--,S=S+pii(1-a[i]+i-1,1);
		}
	}
	for(int i=1;i<n;++i) printsp(ans[i]);
	return 0;
}
```
