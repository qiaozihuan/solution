#### 思路分析

神仙网络流，拼尽全力想 2h 依旧只会一半。

二分答案显然。

不难想到将时间序列化成 $2n-1$ 个小区间，这样方便考虑。

可以得到一个网络流算法。建立源点，将所有蛋糕与源点连边，权值为其重量，将每个老鼠拆成 $2n-1$ 个小区间，代表其在那段时间内所吃的蛋糕重量之和。再将那 $(2n-1)m$ 个点与汇点连边，权值为 $s_i \times len_j$，表示第 $i$ 个老鼠在第 $j$ 个时间区间内最多可以吃多少蛋糕。


但有一个问题，我们无法保证在一个时间点上蛋糕只被一个老鼠吃，这等价于在所有时间区间内一个蛋糕被所有老鼠吃的时间之和小于等于区间长度。但无法维护，因为网络流没法做除法。但这可以等价于被吃的数量小于等于 $s_{\max} \times len_i$。


然后就是神仙建图了，真的想不出来。考虑差分建图，将老鼠的速度做一个差分，对于一个区间 $j$，差分的下标为 $i$，则若蛋糕 $k$ 包含时间区间 $i$，则将其与点 $(i,j)$ 连边，权值为 $(s_i-s_{i-1})len_j$，因为蛋糕 $k$ 的连边权值总和等于 $s_{\max} \times len_j$，所以这样可以保证正确性。


对于一个点 $(i,j)$，将其与汇点连边，权值为 $(m-i+1)\times(s_i-s_{i-1})len_j$，这样可以对于一个区间 $j$ 保证所有老鼠在这个时间区间内吃的蛋糕总和小于等于 $\sum s_i \times len_j$，由于范围为实数，则其他情况均可调整得出。

#### 完整代码


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=3e3+10;
const int M=21;
const db inf=1e15;
const db eps=1e-4;
struct edge{
	int to;
	db w;
	int id;
};
int n,m,v[N],l[N],r[N],spd[N];
vector<edge>e[N];
queue<int>q;
int d[N],T,s,t=N-1;
int cur[N];
db ve[N];
int vt;
db len[N];
db flow=0;
bool bfs(){
	while (q.size()) q.pop();
	memset(d,0,sizeof d);
	d[s]=1;
	q.push(s);
	while (q.size()){
		int u=q.front();q.pop();
//		cout<<u<<' ';
		if (u==t) return 1;
		F(i,0,(int)e[u].size()-1){
			int v=e[u][i].to;
			db w=e[u][i].w;
			if (abs(w)<=eps || d[v]) continue;
			d[v]=d[u]+1;
			q.push(v);
		}
	}
//	cout<<'\n';
	return 0;
}
db dinic(int u,db mn){
//	cout<<u<<' '<<mn<<'\n';
	if (u==t) return mn;
	db sum=0;
	F(i,cur[u],(int)e[u].size()-1){
		cur[u]=i;
		int v=e[u][i].to;
		db w=e[u][i].w;
		if (abs(w)<=eps || abs(mn)<=eps || d[v]!=d[u]+1) continue;
		db f=dinic(v,min(mn,w));
		mn-=f;
		e[u][i].w-=f;
		e[v][e[u][i].id].w+=f;
		sum+=f;
		if (abs(mn)<=eps) break;
	}
	if (abs(sum)<=eps) d[u]=0;
	return sum;
}
bool check(db mid){
	vt=0;
	F(i,1,n) vt++,ve[vt]=l[i],vt++,ve[vt]=(db)r[i]+mid;
	sort(ve+1,ve+1+vt);
	F(i,1,vt-1) len[i]=ve[i+1]-ve[i];
	F(i,0,N-1) e[i].clear();
	F(i,1,n){
		e[s].pu({i,(db)v[i],(int)e[i].size()});
		e[i].pu({s,0,(int)e[s].size()-1});
	}
	F(i,1,vt-1){
		F(j,1,m){
			F(k,1,n){
				if (l[k]-eps<=ve[i] && ve[i+1]<=r[k]+eps+mid){
					e[k].pu({(i-1)*m+j+n,(db)(spd[j]-spd[j-1])*(db)len[i],0});
					e[(i-1)*m+j+n].pu({k,0,(int)e[k].size()-1});
				}
			}
			e[(i-1)*m+j+n].pu({t,
			(db)len[i]*(db)(spd[j]-spd[j-1])*(db)(m-j+1)
			,(int)e[t].size()});
			e[t].pu({(i-1)*m+j+n,0,(int)e[(i-1)*m+j+n].size()-1});
		}
	}
	flow=0;
	while (bfs()){
		memset(cur,0,sizeof cur);
		flow+=dinic(s,inf);
	}
	db s=0;
	F(i,1,n) s+=(db)v[i];
	return (flow+eps>=s);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>T;
	while (T--){
		cin>>n>>m;
		F(i,1,n) cin>>v[i]>>l[i]>>r[i];
		F(i,1,m) cin>>spd[i];
		sort(spd+1,spd+1+m);
		db l=0,r=inf,mid;
		while (r-l>eps){
			mid=(l+r)/2.0;
			if (check(mid)) r=mid;
			else l=mid;
		}
		printf("%lf\n",l);
	}
	return 0;
}
```
