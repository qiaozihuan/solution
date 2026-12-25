:::::success[Hint 1]
考虑菊花图时如何快速解决，进一步推广到一般图，我们不妨先假设所有边均还未知。
:::::
:::::success[Hint 2]
考虑对每个点赋权，然后通过反转边的方向实现本题。
:::::
#### 对应 Hint 1：  
考虑菊花图的时候怎么快速解决这个问题。我们不妨对于所有的叶子都放一个东西，那么这个叶子到根这条边的朝向可以直接通过这个叶子上还有没有东西体现，那么我们问一次即可。

这启发我们根据深度来进行放置，为了使得深度之间两两不干扰我们不妨考虑深度对 $3$ 取模的结果。

我们选出点数最大的一种深度对 $3$ 取模的结果，然后在这些点上放置东西，然后我们接下来分类讨论：
- 如果这个位置还有东西，那么其余所有边都是向外指向的。
- 如果这个位置没有东西，那么我们需要排除同一层其它点的影响（如果往父亲传送那么我们不一定能确认这个东西是谁传送来的），我们不妨：
  - 如果它的儿子中有东西，那么这个东西肯定是由它传送过去的，那么这条边的方向我们就确定了。
  - 否则，原来的东西一定往父亲走了，我们也能确定一条边的方向。

这样我们可以让边数减少 $\frac 13$，只要在存在边已知的情况下也能做到这一点我们就可以做完这道题。
#### 对应 Hint 2：
我们发现我们拥有反转一些边方向的能力，那么只要我们将已知的边全部反转，我们就可以继续获得信息，只要这个点还有边未知。

那么我们不妨按照每个点的相连的边是否全部已知来给每个点赋权 01，那么我们可以将点数最大的深度模 $3$ 修改成带权和最大，这样我们就能让边数每次减少 $\frac 13$ 了，操作次数是 $\log_{1.5}n$，可以通过。

这样我们就做完了这道题。  
时间复杂度为 $\Theta(n\log n)$，空间复杂度为 $\Theta(n)$。

:::::success[code]
```cpp
#include<bits/stdc++.h>
#include "grader.cpp" 
#define inl inline
//#define int long long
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
void Solve(int n,vector<int>a,vector<int>b);
vector<int>Query(vector<int>x,vector<int>y);
void Answer(vector<int>a);
const int N=1e5+5;
struct edges{
	int v,id;
	inl edges(){
		v=id=0;
	}
	inl edges(int v,int id):v(v),id(id){}
};
vector<edges>g[N]; 
int dep[N],val[N],sum[5],fa[N];
bool vis[N];
inl int addm(int a){
	if(a>=3) return a-3;
	return a;
}
inl void dfs(int u,int ft){
//	cout<<u<<endl;
//	system("pause"); 
	fa[u]=ft;
	dep[u]=addm(dep[ft]+1);
	at(x,g[u]){
		int v=x.v;
		if(v!=ft) dfs(v,u);
	}
}
void Solve(int n,vector<int>a,vector<int>b){
	rep(i,0,n-2){
		g[a[i]].eb(b[i],i);
//		cout<<i<<endl;
//		system("pause"); 
	}
	rep(i,0,n-2) g[b[i]].eb(a[i],i);
	dfs(0,n+1);
//	rep(i,0,n-1) cout<<dep[i]<<' ';
//	cout<<endl; 
	vector<int>ans(n-1); 
	rep(i,0,n-1) val[i]=1;
	bool flag=1;
	while(flag){
//		rep(i,0,n-2) cout<<vis[i]<<' ';
//		cout<<endl;
//		rep(i,0,n-2) cout<<ans[i]<<' ';
//		cout<<endl;
		rep(i,0,2) sum[i]=0;
		rep(i,0,n-1) sum[dep[i]]+=val[i];
		int id=0;
		rep(i,1,2)
			if(sum[id]<sum[i]) id=i;
		vector<int>p(n-1),q(n);
		rep(i,0,n-1)
			if(dep[i]==id){
				q[i]=1;
				at(x,g[i]){
					int j=x.v,id=x.id;
					if(vis[id]&&(!ans[id]&&i==a[id]||ans[id]&&i==b[id])) p[id]=1;
				}
			}
//		rep(i,0,n-2) cout<<p[i]<<' ';
//		cout<<endl;
//		rep(i,0,n-1) cout<<q[i]<<' ';
//		cout<<endl; 
		vector<int>res=Query(p,q);
//		rep(i,0,n-1) cout<<res[i]<<' ';
//		cout<<endl<<endl; 
		rep(i,0,n-1)
			if(dep[i]==id)
				if(res[i])
					at(x,g[i]){
						int j=x.v,id=x.id;
						if(!vis[id]){
							vis[id]=1;
//							cout<<i<<' '<<j<<' '<<id<<endl;
							if(i==a[id]) ans[id]=1;
							else ans[id]=0;
						}
					}
				else{
					bool flag=0; 
					at(x,g[i]){
						int j=x.v,id=x.id;
						if(j!=fa[i]&&!vis[id]&&res[j]){
							vis[id]=flag=1;
//							cout<<i<<' '<<j<<' '<<id<<endl;
							if(j==a[id]) ans[id]=1;
							else ans[id]=0;
						}
					}
					if(!flag)
						at(x,g[i]){
							int j=x.v,id=x.id;
							if(j==fa[i]&&!vis[id]&&res[j]){
								vis[id]=1;
	//							cout<<i<<' '<<j<<' '<<id<<endl;
								if(j==a[id]) ans[id]=1;
								else ans[id]=0;
							}
						}
				}
		rep(i,0,n-1){
			val[i]=0;
			at(x,g[i]){
				int j=x.v,id=x.id;
				if(!vis[id]) val[i]=1;
			} 
		}
		flag=0;
//		cout<<endl;
		rep(i,0,n-1) flag|=val[i];
	}
//	rep(i,0,n-2) cout<<ans[i]<<' ';
//	cout<<endl; 
	Answer(ans);
}
```
:::::
