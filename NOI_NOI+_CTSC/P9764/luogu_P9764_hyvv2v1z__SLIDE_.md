## Preface
NOIP 模拟赛 T2，赛时已经想出大致做法但因没学过欧拉路径虚空思考 2h 最后挂 0。
## Description
设 $a_i=p_{i,1},b_i=s_i-p_{i,m_i}$，即最左点到绳头距离以及最右点到绳尾距离。

给定 $n$ 个有序数对 $(a_i,b_i)$，要你重排这些数对，使得 $\forall 1\le i<n,b_i+a_{i+1}=d$，需要判断是否有解，若有解则输出任意合法构造。

其中，$d$ 是相邻点距离，可能在输入中给出，也可能不在，此时 $d$ 也由你构造。

## Solution
观察子任务 $4$ 的特殊性质 $\max m_i>1$，即 $d$ 在输入中给出，考虑此时怎么做。

首先对上面的方程移项
$$
a_{i+1}=d-b_i
$$
设 $h_i=a_i,t_i=d-b_i$，则
$$
t_i=h_{i+1}
$$
图论建模，在 $h,t$ 的值域上建图。连边
$$
h_i\rarr t_i
$$
经过一条边就相当于是加入了一个有序数对到答案。因为有 $t_i=h_{i+1}$，一个路径就是一段连续的答案。所以跑欧拉路径即可。

再考虑 $m_i=1$ 时怎么做，此时 $d$ 是不确定的。

你会发现，除去最终的 $a_1,b_n$ 后，剩下的**每个 $a$ 都有一个 $b$ 来匹配**。但问题是我们不知道哪个是最终的 $a_1,b_n$。

没关系，$a,b$ 各删掉一数后若满足条件，把 $a$ 升序排，$b$ 降序排，$a_i+b_i$ 必然是定值。而 $a,b$ 各删一个的影响是很少的，删前第 $i$ 小在删后只可能是第 $i$ 小或第 $i-1$ 小。所以随便找出相邻两个位置 $p,p+1$ 枚举两个 $a$ 两个 $b$ 得到四种 $d=a+b$，接着按上面讲的处理。

## Code
上面的 $a,b$ 在代码中 $x=a,y=-b$。
```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define mid ((l+r)>>1)
#define bmid ((l+r+1)>>1)
#define pb push_back
#define eb emplace_back
#define mp make_pair
#define fswap(a,b) ((a)^=(b)^=(a)^=(b))
#define int ll
using namespace std;
using ll= long long;
#ifndef ONLINE_JUDGE
template <typename tp>
void _debug(const tp& t) {cerr<<t<<'\n';}
template <typename tp,typename... args>
void _debug(const tp& t, const args&... rest) {cerr<<t<<' ';_debug(rest...);}
#define debug(...) _debug(#__VA_ARGS__ " =", __VA_ARGS__)
#else
#define debug(...) 0
#endif
constexpr int N=200005,H=N<<2,inf=1000000000,mod=1000000007;
int n,m[N],s[N],x[N],y[N];
int tot,ans[N],oud[N],ind[N],cur[N];
vector<pair<int,int> > g[N];
bool vis[N];
void dfs(int u) {
	// debug(u);
	for(;cur[u]<oud[u];cur[u]++) {
		auto t=g[u][cur[u]];
		if(!vis[t.se]) {
			vis[t.se]=1;
			dfs(t.fi);
			ans[++tot]=t.se;
		}
	}
}
inline void adde(int u,int v,int eid) {
	g[u].eb(v,eid),oud[u]++,ind[v]++;
}
#define val(x) (lower_bound(lsh.begin(),lsh.end(),x)-lsh.begin()+1)
int hh[N],tt[N];
vector<int> lsh;
void gao(const int d) {
	lsh.clear();
	for(int i=tot=0;i<N;i++)
		g[i].clear(),oud[i]=ind[i]=cur[i]=vis[i]=ans[i]=0;
	for(int i=1;i<=n;i++)
		hh[i]=x[i],tt[i]=y[i]+d,lsh.pb(hh[i]),lsh.pb(tt[i]);
	sort(lsh.begin(),lsh.end());
	lsh.erase(unique(lsh.begin(),lsh.end()),lsh.end());
	for(int i=1;i<=n;i++) {
		hh[i]=val(hh[i]),tt[i]=val(tt[i]);
		adde(hh[i],tt[i],i);
	}
	int s=-1,t=-1;
	for(int i=1;i<=lsh.size();i++) if(ind[i]^oud[i]) {
		if(ind[i]>oud[i]) {
			if(ind[i]!=oud[i]+1||~t) return;
			t=i;
		} else {
			if(oud[i]!=ind[i]+1||~s) return;
			s=i;
		}
	}
	if((!!~s)^(!!~t)) return;
	if(~s) dfs(s);
	else dfs(val(1));
	if(tot^n) return;
	reverse(ans+1,ans+n+1);
	cout<<"Yes\n";
	for(int i=1;i<=n;i++)
		cout<<ans[i]<<' ';
	exit(0);
}
signed main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	cin>>n;
	int d=-1; // x-y=d <=> x=y+d
	for(int i=1;i<=n;i++) {
		cin>>m[i]>>s[i]>>x[i];
		int la=y[i]=x[i];
		for(int j=1;j<m[i];j++) {
			cin>>y[i];
			if(!~d) d=y[i]-la;
			else if(y[i]-la!=d) return cout<<"No",0;
			la=y[i];
		}
		y[i]-=s[i];
	}
	if(~d) gao(d);
	else {
		if(n==1) return cout<<"Yes\n1",0;
		mt19937_64 rnd(20111102);
		const int i=rnd()%(n-1)+1,j=i+1;
		vector<int> vec1,vec2;
		for(int i=1;i<=n;i++) vec1.pb(x[i]),vec2.pb(y[i]);
		sort(vec1.begin(),vec1.end());
		sort(vec2.begin(),vec2.end());
		gao(vec1[0]-vec2[0]);
		gao(vec1[0]-vec2[1]);
		gao(vec1[1]-vec2[0]);
		gao(vec1[1]-vec2[1]);
	}
	cout<<"No";
	return 0;
}
```
