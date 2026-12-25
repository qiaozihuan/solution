#### 思路分析

考虑写出一个正确性对且复杂度较优的算法，不难设计 dp 如下：$f_{u,i,w}$ 为考虑点 $u$ 的答案，且若 $u$ 的第 $i$ 位为 $w$ 时去计算能得到怎样的答案，显然这一位的答案只为 $0$ 或 $1$。

这样子是 $\mathcal{O}(nd\log V)$ 的，优化也比较容易，发现我们对每一位压个位转移把 $0$ 和 $1$ 分别拎出来加一起即可，复杂度 $\mathcal{O}(nd)$。


#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=(k);i<=(n);i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=1e5+10;
const int M=63;
const int K=21;
const int inf=1e18;
const int mod=998244353;
int dp[N][2][3];
vector<pair<int,int> >T[N];
int fw[N],a,b,nw[N],n,q;
int op;
int mx;
vector<pair<int,int> >qu[N];
int ans[N][3];
void DP(int u){
	F(i,0,(int)T[u].size()-1){
		int v=T[u][i].first;
		int g=T[u][i].second;
		DP(v);
		int h=fw[v];
		if (g==1) h=0;
		int o=0;
		o+=dp[v][1][0]&h;
		o+=dp[v][0][0]&(mx-h);
		dp[u][0][0]|=h|o;
		o=0;
		o+=dp[v][1][1]&h;
		o+=dp[v][0][1]&(mx-h);
		dp[u][0][1]&=h&o;
		o=0;
		o+=dp[v][1][2]&h;
		o+=dp[v][0][2]&(mx-h);
		dp[u][0][2]^=h^o;
		h=fw[v];
		if (!g) h=mx;
		if (g==2) h^=mx;
		o=0;
		o+=dp[v][1][0]&h;
		o+=dp[v][0][0]&(mx-h);
		dp[u][1][0]|=h|o;
		o=0;
		o+=dp[v][1][1]&h;
		o+=dp[v][0][1]&(mx-h);
		dp[u][1][1]&=h&o;
		o=0;
		o+=dp[v][1][2]&h;
		o+=dp[v][0][2]&(mx-h);
		dp[u][1][2]^=h^o;
	}
}
signed main(){	
//	freopen("bitwise.in","r",stdin);
//	freopen("bitwise.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>q;
	F(i,1,n) cin>>nw[i];
	F(i,1,n-1){
		cin>>a>>op;
		T[a].pu({i+1,op});
	}
	F(i,0,62) mx+=(1ll<<i);
	F(i,1,q) cin>>a>>b,qu[a].pu({b,i});
	F(i,0,100){
		F(j,1,n) fw[j]=nw[j]+j*i;
		F(k,1,n) F(w,0,1) dp[k][w][0]=dp[k][w][2]=0,dp[k][w][1]=mx;
//		F(k,1,n) F(w,0,1) F(j,0,62) dp[k][j][w][0]=dp[k][j][w][2]=0,dp[k][j][w][1]=1;
		DP(1);
		F(y,0,(int)qu[i].size()-1){
			F(p,0,2){
				int x=fw[qu[i][y].first];
				int f=0;
				f+=dp[qu[i][y].first][1][p]&x;
				f+=dp[qu[i][y].first][0][p]&(mx-x);
				ans[qu[i][y].second][p]+=f;
			}
		}
	}
	F(i,1,q){
		F(j,0,2) cout<<ans[i][j]<<" ";
		cout<<'\n';
	}
	return 0;
}
```
