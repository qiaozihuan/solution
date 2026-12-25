> 给定一棵 $n$ 个节点的树，第 $i$ 个节点的点权为 $a_i$，
>
> 你需要删除这棵树的若干条边从而形成若干个连通块，每个连通块的价值为其点权之和的平方。
>
> $\forall k\in [1,n]$，求把树分为 $k$ 个连通块时每个连通块价值之和的**最小值**。
>
> $1\le T\le 10,1\le n\le 300,1\le a_i\le 10^6$。

一开始写了个假算也就是从 $n$ 个孤立点开始贪心地合并连通块，很容易找出反例。

于是考虑树形 dp，令 $f_{u,i}$ 表示在 $u$ 子树中有 $i$ 个连通块的状态集合，我们发现只有根所在的连通块可以向上延伸。

于是对于每个状态我们封装一个点对，分别表示根所在连通块当前的点权和 $w$ 以及其余连通块的价值和 $sum$，而 $f_{u,i}$ 是一个 vector。

转移的时候我们取出 $f_{u,i}$ 的点对 $(w_1,sum_1)$ 和 $f_{v,j}$ 的点对 $(w_2,sum_2)$，我们枚举是否删除 $(u,v)$ 这条边：

- 若删除了 $(u,v)$，则转移到 $g_{u,i+j}$ 的点对 $(w_1,sum_1+sum_2+w_2^2)$（$v$ 所在的连通块已经结束）。
- 否则转移到 $g_{u,i+j-1}$ 的点对 $(w_1+w_2,sum_1+sum_2)$。

显然这样的点对是很多的，因为我们找最小值，所以对于一个点对 $(w,sum)$，如果 $\exist (w',sum')$ 使得 $w'<w\land sum'<sum$，那么 $(w,sum)$ 严格不优，我们把它弹出。

貌似很多人写了这个就过了但是我获得了 40pts 以及 MLE + TLE，于是考虑优化。

我们固定根所在连通块外部贡献的点权和 $W$，则对于有部分在子树内的连通块，答案是 $(w+W)^2+sum=w^2+W^2+2wW+sum$，因为固定 $W$ 的时候 $W^2$ 是常数，于是等价于求 $2wW+(w^2+sum)$ 的最小值，然后我们把这个式子看作 $b=-kx+y$ 的形式，求最小截距，有 $k=W$，$\begin{cases}x=-2w\\y=w^2+sum\end{cases}$，也就是求斜率为 $W(W\ge 0)$ 的扫描线从下往上平移时遇到的第一个点，我们维护关于 $(x,y)$ 的下凸壳即可。

具体地，我们按照 $x$ 从小到大排序，$x$ 相等的按照 $y$ 从小到大排序，因为下凸壳是**斜率递增**的，所以如果 $x$ 相等，我们只需保留 $y$ 最小的（特判是为了避免除以 $0$ 的情况），其余不可能成为最小值，然后如果 $x$ 比栈顶的 $x'$ 大，且 $y$ 比栈顶的 $y'$ 小，就弹出栈顶。

（因为 $Ans=-xW+y$，因为 $W\ge 0$，如果 $x>x'\land y<y'$，那么有 $-x<-x'\land y<y'$，这是一个严格偏序关系）

然后其他的正常算斜率并弹出无用的点即可。

凸包的点数在随机的时候期望是 $\mathcal{O}(\log n)$ 的，可以在 0.5s 内跑完，期望复杂度应该是 $\mathcal{O}(n^2\log n)$ 的，要是数据不随机的话应该会 TLE。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define ull unsigned long long
#define i128 __int128
#define ld long double
#define PII pair<ll,ll>
using namespace std;
const int MAXN = 3e2 + 10;
const ll inf = 0x3f3f3f3f3f3f3f3f;

int n;
int a[MAXN];
int siz[MAXN];
vector<int>G[MAXN];
vector<vector<PII> >f[MAXN];

PII Get(PII x){
	return {-2*x.first,x.first*x.first+x.second};
}

bool Chk(PII x,PII y,PII z){
	// (y.second-x.second)/(y.first-x.first)>=(z.second-y.second)/(z.first-y.first)
	return (i128)(y.second-x.second)*(z.first-y.first)>=(i128)(z.second-y.second)*(y.first-x.first); 
}

bool cmp(PII p,PII q){
	if(Get(p).first!=Get(q).first) return Get(p).first<Get(q).first;
	else return Get(p).second<Get(q).second; 
}

void dfs(int u,int fth){
	siz[u]=1;
	f[u].clear(),f[u].resize(siz[u]+1);
	f[u][1].push_back({a[u],0});
	for(int v:G[u]){
		if(v==fth) continue;
		dfs(v,u);
		vector<vector<PII> >g;
		g.resize(siz[u]+siz[v]+1);
		FL(i,1,siz[u]){
			FR(j,siz[v],1){
				for(auto &p:f[u][i]){
					for(auto &q:f[v][j]){
						g[i+j-1].push_back({p.first+q.first,p.second+q.second});
						g[i+j].push_back({p.first,p.second+q.second+q.first*q.first}); 
					}
				}
			}
		}
		siz[u]+=siz[v];
		f[u].resize(siz[u]+1);
		FL(i,1,siz[u]){
			int top=0;
			sort(g[i].begin(),g[i].end(),cmp);
			f[u][i].clear();
			for(auto &p:g[i]){
				if(top&&Get(p).first==Get(f[u][i][top-1]).first) continue;
				while(top&&Get(p).second<=Get(f[u][i][top-1]).second) f[u][i].pop_back(),top--;
				while(top>1&&Chk(Get(f[u][i][top-2]),Get(f[u][i][top-1]),Get(p))) f[u][i].pop_back(),top--;
				f[u][i].push_back(p),top++;
			}
			g[i].clear();
		}
	}
}

int main(){
	freopen("tree.in","r",stdin);
	freopen("tree.out","w",stdout);
	int Num;
	scanf("%d",&Num);
	while(Num--){
		scanf("%d",&n);
		FL(i,1,n) G[i].clear();
		FL(i,1,n) scanf("%d",&a[i]);
		FL(i,1,n-1){
			int u,v;
			scanf("%d%d",&u,&v);
			G[u].push_back(v);
			G[v].push_back(u);
		}
		dfs(1,0);
		FL(i,1,n){
			ll ans=inf;
			for(auto &p:f[1][i])
				ans=min(ans,p.first*p.first+p.second);
			printf("%lld ",ans);
		}
		puts("");
	}
}
```
