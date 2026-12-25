注意到，其实一个格子可以放很多棋子。也就是说，假设棋子可以重叠，那么“这两个棋子都会被移出盒子”这个限制其实是没有用的。

:::info[证明]
考虑这两个棋子。假设先手操作，后手必胜。

那么先手移动其中一枚棋子，后手可以照葫芦画瓢。

这样发现还是先手必败，后手必胜。

于是得出结论：重叠的两枚棋子删不删都是无所谓的。

发现和原题目限制等价。

证毕。
:::

所以，我们发现任何两枚棋子其实是独立的（因为重叠都没关系）。所以我们可以使用 $SG$ 函数。

发现，当一枚棋子在最靠右无法移动的时候，其 $SG=0$。可以归纳的得出，假设当前棋子在 $i$，那么共有 $\log_2{\frac n i}$ 个后继状态（棋子在 $i$ 这个状态也算）。显然任何两个状态 $SG$ 不相同，于是可以得出：

$$SG(i)=\log_2{\frac n i}$$

初始局面的 $SG$ 等于所有棋子的 $SG$ 的异或和。所以：

$$SG_{all}=\text{Xor}_{1\leq i \leq n}SG(i)$$

对其进行贡献拆分。$\log_2{\frac n i}=k$ 的 $i$ 有 $\lfloor\frac n {2^k}\rfloor - \lfloor\frac {n}{2^{k+1}}\rfloor$ 个。但是因为是异或，我们只关注其奇偶性。模 $2$ 之后你会发现，假设 $n$ 的二进制拆分是 $p_m,p_{m-1},...,p_0$，那么 $\lfloor\frac n {2^k}\rfloor - \lfloor\frac {n}{2^{k+1}}\rfloor$ 等价于 $[p_k=p_{k+1}]$。于是可以得出以下式子：

$$SG_{all}=\text{Xor}_{k=0 \to m}[p_k=p_{k+1}]\times k$$

做到这里，已经可以开始数位 $dp$ 了。

先二分答案，假设答案是 $n$。统计 $\leq n$ 的合法数字的个数。

设 $f_{i,j,k}$ 表示到第 $i$ 位，异或和为 $j$，第 $i$ 位填 $k$ 的方案数。

转移是显然的。然后就做完了。

时间复杂度 $O((\log_2{n})^3)$

PS：本题有 $O(\log n)$ 做法，建议查看其他题解（我不是很会证明）。

$Code:$

```cpp
#include<bits/stdc++.h>
#define int long long
#define ll long long
#define ld long double
#define ull unsigned long long
#define rep(i,n) for(int32_t i=1;i<=(n);++i)
#define re0d(i,n,d) for(int i=0;i<=(n);i+=d)
#define reb(i,n) for(int i=0;i<(n);++i)
#define re0(i,n) for(int i=0;i<=(n);++i)
#define re2(i,n) for(int i=2;i<=(n);++i)
#define lop(i,n) for(int i=(n);i;--i)
#define lob(i,n) for(int i=(n);~i;--i)
#define hh(i,a,b) for(register int32_t i=(a);i<=(b);++i)
#define hp(i,a,b) for(register int32_t i=(a);i>=(b);--i)
#define pb push_back
#define eb emplace_back
#define mem(a,b) memset(a,b,sizeof a)
#define cpy(a,b) memcpy(a,b,sizeof a)
#define ppct __builtin_popcount
#define pii pair<int,int>
#define X first
#define Y second
#define FILEIN(s) freopen(s".in","r",stdin)
#define FILEOUT(s) freopen(s".out","w",stdout)
#define FILE(s) freopen(s".in","r",stdin),freopen(s".out","w",stdout)
#define ls rt<<1
#define rs rt<<1|1
#define lson l,m,ls
#define rson m+1,r,rs
#define mod wqx
#define prq priority_queue
#define mkp make_pair
#define pair32 pair<int32_t,int32_t>
#define lb lower_bound
using namespace std;
int INDEX__;
const int mod=998244353;
void cmax(int&a,int b){if(a<b)a=b;}
void cmin(int&a,int b){if(a>b)a=b;}
double Time(){return 1.*clock()/CLOCKS_PER_SEC;}
inline void Add(int&a,int b){(a+=b)%=mod;}
void Del(int&a,int b){((a-=b)<0)&&(a+=mod);}
int p2w(int a){return a*a;}
int qp(int a,int b=mod-2){int s=1;a%=mod;for(;b;b>>=1,(a*=a)%=mod)if(b&1)(s*=a)%=mod;return s;}
const int N=64,INF=1e18;
struct clearablearray{
	int a[N],col[N];
	int&operator[](int x){if(col[x]!=INDEX__)col[x]=INDEX__,a[x]=0;return a[x];}
};
int f[40][N][2],k,MX;
int dfs(int bit,int xo,bool chs,bool op){
	if(bit==0)return xo==0;
	if(!op&&~f[bit][xo][chs])return f[bit][xo][chs];
	int ans=0;
	bool mx=op?((MX>>(bit-1))&1):1;
	re0(cc,mx)
		ans+=dfs(bit-1,xo^(cc==chs?0:(bit-1)),cc,op&&(mx==cc));
	if(!op)f[bit][xo][chs]=ans;
	return ans;
}
bool check(int n){
	// calc the number from 1~n
	mem(f,-1);MX=n;
	int ff=__lg(n)+1;
	return dfs(ff,0,0,1)-1>=k;
}
int solve(){
	cin>>k;
	int l=1,r=75'000'000'000ll,ans;
	while(l<=r){
		int mid=(l+r)>>1;
		if(check(mid))r=mid-1,ans=mid;
		else l=mid+1;
	}
	cout << ans << "\n";
	return 0;
}
main(){
	// FILEOUT("txt");
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    // cout << (&__st-&__ed)/1024./1024<<"MB\n";
	int T = 1;
	// cin >> T;
	while(T--)++INDEX__,solve();
	// cout<<Time()<<'\n';
	return 0;
}
/*
Things to check
Have you #define int long long
Is your MB enough
Is it multiple/single testcase?
Think Twice,Code Once
int64_t!=long long
*/
```
