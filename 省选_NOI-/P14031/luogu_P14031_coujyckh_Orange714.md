[segcat](https://www.luogu.com.cn/user/1023865) 把这题场了/bx/bx/bx

---

枚举给定集合 $T\subseteq S$ 去计算贡献显然是不现实的。因此考虑交换答案式子的枚举顺序。对每个排列 $p$，令合法的所有前缀的集合为 $g(p)$，则会对答案有 $2^{|S\cap g(p)|}$ 的贡献。

考虑一个排列的导出子图什么时候是不连通的，即存在两个连通块使得块间不存在连边，那么就是存在一个前缀自身为一个排列。若排列 $p$ 存在 $i$ 使得 $\{p_1,\dots,p_i\}$ 是一个排列，则称 $i$ 是一个“断点”。

那么对于一个排列 $p$ 的前缀 $i$，若不存在断点，则 $i\in g(p)$。

令 $G(p)$ 为排列 $p$ 按题面的逆序对规则建图后所有边边权的集合，则对原答案式子有如下推导：

$$\sum_{T\subseteq S}\sum_{p\in P}f_T(p)=\sum_{p\in P}2^{|S\cap g(p)|}\prod_{w\in G(p)}w$$

于是思路就很明了了：对 $p$ 做排列 dp 维护其断点的特征并计算后面的 $2^{|S\cap g(p)|}\prod_{w\in G(p)}w$。

---

考虑依次决定排列中的每个数。当决定第 $i$ 个数时，而由于我们的连边只关心其与之前已在排列中数的大小关系，于是可以枚举其比已在排列中的 $j\in[0,i]$ 个数要更大。这样是能不重不漏地所有排列的，也是排列 dp 的一个经典 trick。

设计 dp 状态 $f_{i,j}$ 表示已经决定了排列的前 $i$ 个数，而当前的第一个断点在 $i-j$ 处，若不存在断点则 $j$ 为 $0$（这样后面的转移式子更好写一些，实则你也可以设其表示第一个断点在 $j$ 处）。

---

设接下来的第 $i+1$ 个数比前 $i$ 个数中的 $k$ 个更大。根据建图规则，由于前面已经插入的 $i$ 个数位置必定在第 $i+1$ 个数之前，那么 $a_{i+1}$ 能贡献的次数即为前 $i$ 个数中比第 $i+1$ 个数更大的数的数量，即 $i-k$ 个。于是第 $i+1$ 个数会有 ${a_{i+1}}^{i-k}$ 的贡献。

若 $k\ge i-j$，则加入第 $i+1$ 个数后断点依然存在，会转移至 $f_{i+1,j+1}$。否则断点会消失，转移至 $f_{i+1,0}$。因此有转移式：

$$f_{i+1,j+1}\gets f_{i+1,j+1}+f_{i,j}\times \sum_{k=i-j}^i {a_{i+1}}^{i-k}$$

$$f_{i+1,0}\gets f_{i+1,0}+f_{i,j}\times\sum_{k=0}^{i-j-1}{a_{i+1}}^{i-k}$$

其中 $\sum_{k=i-j}^{i}{a_{i+1}}^{i-k}=\sum_{k=0}^{j}{a_{i+1}}^k$，$\sum_{k=0}^{i-j-1}{a_{i+1}}^{i-k}=\sum_{k=j+1}^{i}{a_{i+1}}^{k}$，可以 $\mathcal O(n^2)$ 预处理出来。

以上计算了答案式子中 $\prod_{w\in G(p)}w$ 部分。

---

对于没有断点的前缀 $i$，会对答案有 $\times 2$ 贡献，因此有转移式：

$$f_{i,0}\gets f_{i,0}\times([i\in S]+1)$$

以上计算了答案式子中 $2^{S\cap g(p)}$ 部分。

---

于是最终答案就是 $\sum_{j=0}^{n-1}f_{n,j}$。总时间复杂度 $\mathcal O(n^2)$。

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

const int N=5e3+5;
const ll MOD=998244353;
int T,n;ll a[N],dp[N][N],pw[N][N],fnl;char s[N];

void solve(){
	cin>>n;rep(i,1,n)cin>>a[i];rep(i,1,n)cin>>s[i];
	rep(i,1,n){
		pw[i][0]=1;
		rep(j,1,n)pw[i][j]=pw[i][j-1]*a[i]%MOD;
	}
	rep(i,1,n)rep(j,1,n)ckadd(pw[i][j],pw[i][j-1]);
	rep(i,1,n)rep(j,0,n)dp[i][j]=0;dp[1][0]=(s[1]=='1'?2:1);
	rep(i,1,n-1){
		rep(j,0,i-1){
			ckadd(dp[i+1][j+1],dp[i][j]*pw[i+1][j]%MOD);
			ckadd(dp[i+1][0],dp[i][j]*(pw[i+1][i]+MOD-pw[i+1][j])%MOD);
		}
		if(s[i+1]=='1')cktim(dp[i+1][0],2);
	}
	fnl=0;rep(j,0,n-1)ckadd(fnl,dp[n][j]);cout<<fnl<<'\n';
}

int main(){
	IOS;fin("sequence.in"),fout("sequence.out");
	cin>>T;while(T--)solve();
	return 0;
}
```
