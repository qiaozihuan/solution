由于 $(a\oplus b)+(b\oplus c)\ge(a\oplus c)$，所以我们的修改操作一定将一个数改为其左边或右边的数（等价于把它删除）是最优的。

---

那么有一个很容易的 $\mathcal O(n^2)$ dp。设 $f_i$ 表示处理到 $i$ 位置而强制保留第 $i$ 个数的最小代价，设哨兵 $a_0=a_{n+1}=0$，有转移 $f_i=\min_{0\le j<i}\{f_j+(a_i\oplus a_j)+(i-j-1)C\}$，答案为 $f_{n+1}$。

---

考虑从值域入手。把上面的转移方程式化为 $f_i=\min_{0\le j<i}\{f_j+(a_i\oplus a_j)\}-C$，最终答案为 $f_{n+1}+(n+1)C$。那么转移式和 $i,j$ 无关，于是我们可以记 $h_s=\min_{j,a_j=s}\{f_j\}$，转移 $f_i=\min_s\{h_s+(s\oplus a_i)\}-C$。时间复杂度 $\mathcal O(nV)$。

---

进一步地，考虑二进制平衡规划，把 $18$ 位的值域拆成高 $9$ 位和低 $9$ 位转移以平衡复杂度。具体地，令 $H_i$ 和 $L_i$ 分别表示 $a_i$ 高 $9$ 位和低 $9$ 位的值，设辅助数组 $g_{h,l}=\min_{j,H_j=h}\{f_j+(l\oplus L_j)\}$。转移 $f_i=\min_h\{g_{h,L_i}+(h\oplus H_i)\}-C$。这样时间复杂度就是 $\mathcal O(n\sqrt V)$ 的。

```cpp line-numbers
#include<iostream>
#define IOS ios::sync_with_stdio(false);cin.tie(nullptr);
#define fin(s) freopen(s,"r",stdin)
#define fout(s) freopen(s,"w",stdout)
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define per(i,a,b) for(int i=(a);i>=(b);--i)
#define repe(i,a) for(int i=head[a];i;i=nxt[i])
#define ckmin(a,b) (a=min(a,b))
#define ckmax(a,b) (a=max(a,b))
#define ckadd(a,b) ((a+=b)%=MOD)
#define cksub(a,b) ((a+=MOD-(b))%=MOD)
#define cktim(a,b) ((a*=b)%=MOD)
#define il inline
#define pb push_back
#define ll long long
#define ull unsigned long long
#define ld long double
#define i128 __int128
#define pii pair<int,int>
#define fi first
#define se second
#define mak make_pair

using namespace std;

const int N=1e5+5;
const ll INF=1e18;
int fvv,T,n,c,a[N],L[N],H[N];
ll f[N],g[(1<<9)+5][(1<<9)+5];

void solve(){
	cin>>n>>c;rep(i,1,n)cin>>a[i];a[0]=a[n+1]=0;
	rep(i,0,n+1)L[i]=(a[i]&((1<<9)-1)),H[i]=(a[i]>>9);
	rep(i,0,n+1)f[i]=INF;rep(i,0,(1<<9)-1)rep(j,0,(1<<9)-1)g[i][j]=INF;f[0]=0;
	rep(l,0,(1<<9)-1)ckmin(g[H[0]][l],f[0]+(L[0]^l));
	rep(i,1,n+1){
		rep(h,0,(1<<9)-1)ckmin(f[i],g[h][L[i]]+(h^H[i])*(1ll<<9));f[i]-=c;
		rep(l,0,(1<<9)-1)ckmin(g[H[i]][l],f[i]+(L[i]^l));
	}
	cout<<f[n+1]+(ll)(n+1)*c<<'\n';
}

int main(){
	IOS;fin("xor.in"),fout("xor.out");
	cin>>fvv>>T;while(T--)solve();
	return 0;
}
```
