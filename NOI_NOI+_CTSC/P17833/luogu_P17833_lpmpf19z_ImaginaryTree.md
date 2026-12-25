根据个人习惯，题中的“坐标”在本文中用字母 $a$ 表示，而 $x$ 表示岛屿的编号。

先证明如果 $(u,v)$ 是双径岛屿对，其中两条路线为 $u\to x_1\to x_2\to \cdots \to x_k\to v$，$u\to y_1\to y_2\to \cdots \to y_k\to v$，那么 $(x_1,\cdots,x_k)$ 与 $(y_1,\cdots,y_k)$ 至多有一个不同。

::::info[证明]
偏口胡。

若有两个不同，设为 $i<j$。

若 $i\neq j-1$，则 $u\to x_1\to\cdots\to y_i\to x_{i+1}\to\cdots\to x_k\to v$ 为一条合法路径，矛盾。

所以 $i=j-1$。

那么不妨设 $x_i<y_i$，若 $\cdots\to x_i\to y_j\to x_{j+1}\to\cdots$ 不是一条合法路径，那么有 $y_j-x_i>d$，那么由于 $x_j-x_i\leq d$，所以 $x_j<y_j$，那么 $|x_j-y_i|<d$（若 $x_j<y_i$，有 $y_i-x_j<y_i-x_{i-1}<d$），所以 $\cdots\to y_i\to x_j\to x_{j+1}\cdots$（或者反过来）为一条合法路径，矛盾。

得证。
::::
所以考虑枚举这个不一样的点，设为 $x_i< y_i$。

若 $x_i+1\neq y_i$，则 $\cdots\to x_i+1\to x_{i+1}\to\cdots$ 为合法路径，矛盾。

所以 $x_i+1=y_i$。考虑把这个路径拆开。

则 $x_{i-1}-1$ 无法直接到达 $x_i$，否则由于 $x$ 序列是递增的，$a$ 序列也是递增的，所以 $x_{i-2}$ 可以到达 $x_{i-1}-1$，矛盾。

同理 $x_i+1$ 无法直接到达 $x_{i+1}+1$。

类似的，可以知道 $u\to x_1\to\cdots\to x_{i-1}$ 的路径是唯一的。记 $x_0=u$，则 $x_p$ 与 $x_{p+1}+1$ 无法直达，$x_p-1$ 与 $x_{p+1}$ （$p>0$）无法直达。

设 $x$ 对应的可直达范围为 $[L_x,R_x]$（即 $|a_{L_x}-a_x|\leq d,~|a_{L_x-1}-a_x|>d$，$R_x$ 同理）。这可以用双游标在 $O(N)$ 时间内求出。

注意到 $x_p=L_{x_{p+1}}$，$\forall p<i$。可以递推求出固定 $x_i$，序列 $(x_0,\cdots,x_i)$ 的数量。

若 $i=1$，则 $u$ 与 $x_i+2$ 不连通，个数为 $L_{x_i+2}-L_{x_i+1}$。

对于 $p>i+1$，类似地可以求出后半部分的合法序列个数。将两部分乘起来即可。

总时间复杂度为 $O(N)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define cll const long long
#define rep(i,a,b) for(ll i=(a);i<=(b);++i)
#define Rep(i,a,b) for(ll i=(b);i>=(a);--i)
#define Set(x,y) memset(x,y,sizeof(x))
#define Cpy(x,y) memcpy(x,y,sizeof(x))
#define all(x) x.begin(),x.end()
#define ld long double
using namespace std;
cll N=2e6+9;
int c; ll n,d,x[N]; 
bool OK(ll i,ll j){
	if(i>j)swap(i,j);
	if(i<1||j>n)return 0;
	return x[j]-x[i]<=d;
}
ll pre[N],suf[N];
ll L[N],R[N];
void initLR(){
	ll j=1; rep(i,1,n){while(!OK(i,j))j++; L[i]=j;} L[n+1]=n;
	j=n; Rep(i,1,n){while(!OK(i,j))j--; R[i]=j;} R[0]=1;
}
void dp(){
	pre[1]=0; rep(i,2,n)if(!OK(L[i],i+1))pre[i]=pre[L[i]]+L[i+1]-L[i]; else pre[i]=L[i+1]-L[i];
	suf[n]=0; Rep(i,1,n-1)if(!OK(R[i],i-1))suf[i]=suf[R[i]]+R[i]-R[i-1]; else suf[i]=R[i]-R[i-1];
//	rep(i,1,n)pre[i]+=i-L[i+1],suf[i]+=R[i-1]-i;
}
ll L1(ll S){return L[S+2]-L[S+1];}
ll R1(ll S){return R[S]-R[S-1];}
ll L2(ll S){return L[S+1]<L[S+2]&&L[S]==L[S+1]?pre[L[S]]:0;}
ll R2(ll S){return R[S]>R[S-1]&&R[S]==R[S+1]?suf[R[S+1]]:0;}
void solve(){
	initLR();
	dp(); ll ans=0;
	rep(S,1,n-1)if(OK(S,S+2)&&OK(S-1,S+1))ans+=(L1(S)+L2(S))*(R1(S)+R2(S));
	cout<<ans<<endl;
}
void work(){
	cin>>n>>d; rep(i,1,n)cin>>x[i];
    solve();
}
int main(){
	freopen("migrate.in","r",stdin);
	freopen("migrate.out","w",stdout);
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0); 
	int T=1; cin>>c>>T;
	while(T--)work();
	return 0;
}
```
