定义 $(u,k)$ 表示从点 $u$ 出发，经过顺时针第 $k + 1$ 条边走到的点。很显然，首先要求存在第 $k + 1$ 条边。

对于点对 $(u,v)$，若其是“相同的”，则我们可以取任意个无限长的正整数序列 $P$，对于 $i = 1,2,3,\cdots$，不断进行：

$$
\begin{aligned}
u \gets (u,P_i \bmod deg_u)\\
v \gets (v,P_i \bmod deg_v)
\end{aligned}
$$

则 $i$ 在任意取值时，当前的 $u,v$ 的 $deg$ 总是相等。


注意到 $n \le 100$，我们充分发扬人类智慧，对于每个点对 $(u,v)$ 随机取 $10^4$ 个 $P$。

我们多交几次，发现[过了](https://www.luogu.com.cn/record/275318817)，很感动。

::::success[代码]
因为我首先把这个思路给了[zrl123456](https://www.luogu.com.cn/user/1115784)，请他实现了，所以这里理所应当地先放他的代码。

```cpp line-numbers
#include<bits/stdc++.h>
#define inl inline
#define int long long
#define lll __int128
#define fst ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define rep(i,x,y) for(int i=x;i<=(y);++i) 
#define per(i,x,y) for(int i=x;i>=(y);--i)
#define rpr(i,x,y,z) for(int i=x;i<=(y);i+=z)
#define epe(i,x,y,z) for(int i=x;i>=(y);i-=z)
#define repe(i,x,y) for(i=x;i<=(y);++i) 
#define endl '\n'
#define INF 1e16
#define pb push_back
#define pob pop_back
#define pf push_front
#define pof pop_front 
#define fi first
#define se second
#define lcm(x,y) x/__gcd(x,y)*y
#define ull unsigned long long
#define prr make_pair
#define pii pair<int,int> 
#define gt(s) getline(cin,s)
#define at(x,y) for(const auto &x:y)
#define ff fflush(stdout)
#define mt(x,y) memset(x,y,sizeof(x))
#define idg isdigit
#define fp(s) string ssss=s;freopen((ssss+".in").c_str(),"r",stdin);freopen((ssss+\
".out").c_str(),"w",stdout);
#define sstr stringstream 
#define all(x) x.begin(),x.end()
#define mcy(a,b) memcpy(a,b,sizeof(b))
#define ui unsigned
#define si signed
#define eb emplace_back
#define pff(x) ((x)*(x))
#define eush emplace
#define double long double
#define pdi pair<double,int>
#ifdef __unix__
#define gc getchar_unlocked
#else
#define gc _getchar_nolock
#endif
#ifdef __unix__
#define pc putchar_unlocked
#else
#define pc _putchar_nolock
#endif
using namespace std;
const int N=105;
vector<int>g[N];
int idx[N][N];
struct dsus{
	int fa[N];
	inl dsus(){
		mt(fa,0); 
	}
	inl void init(int n){
		rep(i,1,n) fa[i]=i;
	}
	inl int find(int u){
		if(fa[u]==u) return u;
		return fa[u]=find(fa[u]);
	}
	inl void merge(int u,int v){
		int fu=find(u),fv=find(v);
		if(fu!=fv) fa[fu]=fv;
	}
}dsu;
mt19937 rnd(time(0));
vector<int>p[N];
signed main(){
	fst;
	int n;
	bool ans=0;
	cin>>n;
	mt(idx,-1);
	rep(u,1,n){
		int k;
		cin>>k;
		rep(i,1,k){
			int v;
			cin>>v;
			g[u].pb(v);
			idx[u][v]=i-1;
		} 
	}
	dsu.init(n);
	rep(u,1,n)
		rep(v,u+1,n)
			if(dsu.find(u)!=dsu.find(v)&&g[u].size()==g[v].size()){
				bool flag=!g[u].size();
				rep(i,0,(int)g[v].size()-1){
					int nowu=g[u][0],nowv=g[v][i],topu=idx[nowu][u],topv=idx[nowv][v];
					bool vis=1;
					if(g[nowu].size()!=g[nowv].size()) continue;
					rep(j,1,10000){
						if(!g[nowu].size()){
							int op=rnd()%(int)g[u].size();
							nowu=g[u][op];
							nowv=g[v][(i+op)%(int)g[u].size()];
							topu=idx[nowu][u];
							topv=idx[nowv][v];
							continue;
						}
						int op=rnd()%(int)g[nowu].size(),lstu=nowu,lstv=nowv;
						nowu=g[nowu][(topu+op)%(int)g[nowu].size()];
						nowv=g[nowv][(topv+op)%(int)g[nowv].size()];
						topu=idx[nowu][lstu];
						topv=idx[nowv][lstv];
						if(g[nowu].size()!=g[nowv].size()){
							vis=0;
							break;
						}
					}
					if(vis) {
                        flag = 1;
                        break;
                    }
				}
				if(flag){
					dsu.merge(u,v);
				}
			}
	rep(i,1,n) p[dsu.find(i)].pb(i);
	sort(p+1,p+n+1,[&](vector<int>x,vector<int>y){
		if(y.empty()) return false;
		if(x.empty()) return true;
		return x[0]<y[0];
	});
	rep(i,1,n)
		if(p[i].size()>=2){
			at(x,p[i]) cout<<x<<' ';
			cout<<endl;
			ans=1;
		}
	if(!ans) cout<<"none"<<endl;
	return 0;
}
```

下面是我写的。

```cpp line-numbers
#include<bits/stdc++.h>
#define endl '\n'
//#define MSOD

using namespace std;
using ll = long long;
mt19937 RD(time(0));

const int N = 1e2 + 5;

int n;
int id[N][N];
vector<int> G[N], G1[N];
struct DSU {
	int fa[N];
	DSU(int n) {iota(fa + 1, fa + n + 1, 1);}
	int fnd(int x) {return (x == fa[x] ? x : fa[x] = fnd(fa[x]));}
	void mrg(int u, int v) {
		int fu = fnd(u), fv = fnd(v);
		if(fu != fv) fa[fu] = fv;
		return;
	}
}; 
void TEST() {
	cin>>n;
	memset(id, -1, sizeof id);
	for(int u = 1 ; u <= n ; u ++) {
		int c;
		cin>>c;
		for(int i = 1, v ; i <= c ; i ++) {
			cin>>v;
			G[u].push_back(v);
			id[u][v] = i - 1;
		}
	}
	DSU d(n);
	for(int u = 1 ; u <= n ; u ++) {
		for(int v = u + 1 ; v <= n ; v ++) {
			if(d.fnd(u) != d.fnd(v) && G[u].size() == G[v].size()) {
				bool flg = G[u].empty();
				for(int i = 0 ; i < (int)G[u].size() ; i ++) {
					int uu = G[u][0], vv = G[v][i];
					int tpu = id[uu][u], tpv = id[vv][v];
					bool vis = true;
					if(G[uu].size() != G[vv].size()) continue;
					for(int j = 1 ; j <= 10000 ; j ++) {
						if(G[uu].empty()) {
							int rnk = RD() % (int)G[u].size();
							uu = G[u][rnk], vv = G[v][(i + rnk) % (int)G[u].size()];
							tpu = id[uu][u], tpv = id[vv][v];
							continue;
						}
						int rnk = RD() % (int)G[uu].size(), lstu = uu, lstv = vv;
						uu = G[uu][(tpu + rnk) % (int)G[uu].size()];
						vv = G[vv][(tpv + rnk) % (int)G[vv].size()];
						tpu = id[uu][lstu], tpv = id[vv][lstv];
						if(G[uu].size() != G[vv].size()) {
							vis = false;
							break;
						}
					}
					if(vis) {
						flg = 1;
						break;
					}
				}
				if(flg) d.mrg(u, v);
			}
		}
	}
	for(int i = 1 ; i <= n ; i ++) G1[d.fnd(i)].push_back(i);
	sort(G1 + 1, G1 + n + 1, [&](vector<int> x, vector<int> y) -> bool {
		if(y.empty()) return false;
		if(x.empty()) return true;
		return x[0] < y[0];
	});
	bool emp = true;
	for(int i = 1 ; i <= n ; i ++) {
		if(G1[i].size() >= 2) {
			for(auto j : G1[i]) cout<<j<<" ";
			cout<<endl;
			emp = false;
		}
	}
	if(emp) cout<<"none"<<endl;
	return;
} 

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
::::
