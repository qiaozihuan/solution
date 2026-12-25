## 分析
[P10602 [CEOI 2009] Harbingers](www.luogu.com.cn/problem/P10602)

可持久化李超树。

发现是“每个点到 $i$ 的最小贡献”，于是从叶子到根的线段树合并行不通，需要用可持久化李超树。记 $f_i$ 表示从 $1$ 到 $i$ 的最小贡献，$dis_i$ 为从根到 $i$ 的距离。有转移：

$f_i=\min\limits_{j \in anc(i)} f_j+w_i+v_i(dis_i-dis_j)$

分离常数可以确定这是一个一次函数，不难确定 $k$ 和 $b$。

初始化相关：在取最小值的题目不难发现区间中永久化的线段需要一个初值，由于是单点查询，与其去写 `build` 函数，不妨在访问到一个区间时，若区间内永久化标记为空，则将该线段赋值上去然后退出区间加。这样子就可以不用遍历整棵树，在需动态开点的线段树中尤其好用。查询时访问到不存在的节点直接返回相反极值即可。

分析复杂度：如果要在 $[l,r]$ 的定义域内插入线段而非全局插入，那么定位到这个区间 $[l,r]$ 本身就需要 $O(\log n)$ 的时间，于是复杂度就是 $O(n\log ^2 n)$ 的。在李超树优化动态规划中，线段的插入往往是在值域内的插入，于是就可以省去查找插入区间的 $O(\log n)$，复杂度是 $O(n\log n)$ 的。
## code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int maxn=1e5+10;
const int V=1e9;
const double INF=1000000000000000000;
const double eps=1e-9;

int n,m,cnt,tot;
ll t[maxn],spd[maxn],dis[maxn];
int s[maxn*2*50],root[maxn];
int lc[maxn*2*50],rc[maxn*2*50];
vector< pair<int,int> >G[maxn];
double f[maxn];
struct line {double k,b;}p[maxn];
#define lson (lc[now])
#define rson (rc[now])
#define mid ((l+r)>>1)
int cp(double x,double y) {
	if(x-y>eps)return -1;
	if(y-x>eps)return  1;
	return 0;
}
double calc(int u,int x) { return p[u].k*x+p[u].b; }
void add(double k,double b) { p[++cnt].k=k,p[cnt].b=b; }
void upd(int &now,int pre,int l,int r,int u) {
	now=++tot;
	s[now]=s[pre];
	if(!s[now]) { s[now]=u; return; }
	int &v=s[now];
	int bmid=cp(calc(u,mid),calc(v,mid));
	if(bmid==1) swap(u,v);
	if(l==r)return;
	int bl=cp(calc(u,l),calc(v,l)),br=cp(calc(u,r),calc(v,r));
	if(bl==1) upd(lson,lc[pre],l,mid,u);
	else lson=lc[pre];
	if(br==1) upd(rson,rc[pre],mid+1,r,u);
	else rson=rc[pre];
}
double query(int now,int l,int r,int x) {
	if(!now) return INF;
	double res=calc(s[now],x);
	if(l==r) return res;
	if(x<=mid) res=min(res,query(lson,l,mid,x));
	else res=min(res,query(rson,mid+1,r,x)); 
	return res;
}
void dfs(int u,int fa) {
	add(-dis[u],f[u]);
	upd(root[u],root[fa],0,V,cnt);
	for(auto [v,w]:G[u]) {
		if(v==fa)continue;
		dis[v]=dis[u]+w;
		f[v]=query(root[u],0,V,spd[v])+t[v]+spd[v]*dis[v];
		dfs(v,u);
	}
}
int main() {
	scanf("%d",&n);
	for(int i=1;i< n;i++) {
		int u,v,w;
		scanf("%d%d%d",&u,&v,&w);
		G[u].push_back({v,w});
		G[v].push_back({u,w});
	}
	for(int i=2;i<=n;i++) scanf("%lld%lld",&t[i],&spd[i]);
	dfs(1,0);
	for(int i=2;i<=n;i++) printf("%.0lf ",f[i]);
	return 0; 
}
```
