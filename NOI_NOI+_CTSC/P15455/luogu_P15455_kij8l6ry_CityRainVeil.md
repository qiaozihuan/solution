# P15455 [JOI 2026 SemiFinal] 新的桥梁 / New Bridge

### 题目分析

- 题意：由 $N$ 个孤点构成的图，编号为 $1\sim N$。有 $M$ 条可建的边，第 $j$ 条边为 $(a_j,b_j,c_j)$，表示在点 $a_j$ 和点 $b_j$ 间建一条**无向边**，代价为 $c_j$。当选择点 $s$ 作为起点时，进行以下操作至所有点互相可达，即操作 $N-1​$ 次。

  - 从所有满足一端与 $s​$ 联通（包括点 $s​$）且另一端不与 $s​$ 联通的边种选择 $c​$ 最小的一条建造。

  将从建立第一条边到点 $i$ 第一次与 $s$ 联通的操作次数记为 $D_{s,i}$，定义点 $i$ 的不便程度为
  $$
  H_i=\sum_{s=1}^nD_{s,i}
  $$
  根据定义可知 $D_{i,i}=0$。

  共 $Q$ 次询问，对于每次询问给出的一个整数 $x$，求出 $H_x$。

- 数据范围：保证 $c_1,c_2,\dots,c_N​$ 互不相同，且 $M​$ 条边全部建完时所有点一定互相可达。$2 \le N \le 3\times 10^5​$，$1 \le M \le 6\times 10^5​$，$1 \le Q \le N​$。

### 算法分析

- 根据操作定义可以发现无论 $s​$ 取哪个点，由于 $c_i​$ 各不相同，最后得到的 $N-1​$ 条边必然固定，即原图的最小生成树。其实这就是求最小生成树的 prim 算法。
- 所以可以先跑一遍，把最小生成树建出来。
- 根据数据范围可以看出，对于每次询问应该 $O(1)$ 解决，所以应该对于每个点预处理其 $H_i$。
- 另外预处理的时间复杂度应为 $O(N)$，所以应该同时预处理 $N$ 个点。由于是求和，所以不用考虑对于点 $i$ 当前的贡献是哪个点产生的，只需累加即可。
- 由于有最小生成树，考虑 kruskal 算法，其每次选出当前最小边权，合并两个集合。
- 设合并的两个集合为 $A$ 和 $B$，选中的边为 $u-v$，设最小生成树中 $u$ 一侧的点集 $L$，$v$ 一侧的点集为 $R$，**当 $s$ 在 $L$ 中时**，其会对 $B$ 中的所有点产生 $|A|·|L|$ 的贡献，因为 kruskal 算法决定了已经建的边的边权必然小于其他，结合操作定义，当联通 $R$ 中的点时，必然先经过 $A$ 中的这些边。
- 这里注意是对 $B​$ 中点产生贡献，不是 $R​$，因为当 $|B|<|R|​$ 时，后面必然会建立一条边使 $B​$ 与 $R​$ 中其他点联通，此时 $A​$ 和 $B​$ 及其余在此之前联通的点会对剩余点产生贡献，若在之前加会产生重复。
- 同样的，$A$ 中的所有点也要增加 $|B|·|R|$ 的贡献。
- 可结合图片理解：
- ![图例](https://cdn.luogu.com.cn/upload/image_hosting/zqk75reo.png)

- 如何累计贡献呢，我们只需要利用 kruskal 重构树，每次给 $u,v$ 所在子树的根节点权值增加贡献，最后一起传递回叶节点，最后对于询问输出对应点的权值即可。
- 代码：

```c++
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 3e5+10;
const int M = 6e5+10;

int n,m,q;
int dep[N<<1],sz[N<<1],len[N<<1],val[N<<1];

int fa[N<<1];

inline void init_forst(){
	for(int i=1;i<=2*n;++i) fa[i]=i;
}

int find(int x){
	return fa[x]=(x==fa[x]?x:find(fa[x]));
}

inline void join(int x,int y){
	int fx=find(x),fy=find(y);
	if(fx!=fy) fa[fx]=fy;
}

struct Eg{
	int u,v,w;
};

struct cmp{
	bool operator()(const Eg &x,const Eg &y)const{
		return x.w>y.w;
	}
};

priority_queue<Eg,vector<Eg>,cmp> eg;
vector<Eg> ae;

int head[N],cnte=1;
int headt[N<<1],cntt=1,tot;
struct Edge{
	int nxt;
	int to;
	int w;
}edge[M<<1],tree[N<<2];

void adde(int from,int to,int w){
	edge[++cnte].to=to;
	edge[cnte].w=w;
	edge[cnte].nxt=head[from];
	head[from]=cnte;
}

void addt(int from,int to,int w){
	tree[++cntt].to=to;
	tree[cntt].w=w;
	tree[cntt].nxt=headt[from];
	headt[from]=cntt;
}

void kruskal1(){
	init_forst();
	int cnt=0;
	while(!eg.empty()){
		if(cnt==n-1) break;
		Eg cur=eg.top();
		eg.pop();
		int x=cur.u,y=cur.v,w=cur.w;
		int fx=find(x),fy=find(y);
		if(fx==fy) continue;
		join(fx,fy);
		++cnt;
		ae.push_back(cur);
	}
	for(int i=0;i<ae.size();++i){
		adde(ae[i].u,ae[i].v,ae[i].w);
		adde(ae[i].v,ae[i].u,ae[i].w);
	}
}

void dfs(int x,int father){
	dep[x]=dep[father]+1;
	sz[x]=1;
	for(int i=head[x];i>1;i=edge[i].nxt){
		int y=edge[i].to;
		if(y==father) continue;
		dfs(y,x);
		sz[x]+=sz[y];
	}
}

void kruskal2(){
	init_forst();
	for(int i=1;i<=2*n;++i) len[i]=1;
	int cnt=0;
	tot=n;
	for(int i=0;i<ae.size();++i){
		if(cnt==n-1) break;
		Eg cur=ae[i];
		int x=cur.u,y=cur.v,w=cur.w;
		int fx=find(x),fy=find(y);
		if(fx==fy) continue;
		if(dep[x]>dep[y]){
			val[fx]+=(n-sz[x])*len[fy];//|R|*|B|
			val[fy]+=sz[x]*len[fx];//|L|*|A| 
		}else{
			val[fx]+=sz[y]*len[fy];
			val[fy]+=(n-sz[y])*len[fx];
		}
		val[++tot]=0;
		addt(fx,tot,0),addt(tot,fx,0);
		addt(fy,tot,0),addt(tot,fy,0);
		join(fx,tot),join(fy,tot);
		++cnt;
		len[tot]=len[fx]+len[fy];
	}
}

void down(int x,int father){
	for(int i=headt[x];i>1;i=tree[i].nxt){
		int y=tree[i].to;
		if(y==father) continue;
		val[y]+=val[x];
		down(y,x);
	}
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	
	cin>>n>>m>>q;
	int u,v,w;
	for(int i=1;i<=m;++i){
		cin>>u>>v>>w;
		eg.push({u,v,w});
	}
	kruskal1();
	dfs(1,0);
	kruskal2();
	down(tot,0);
	while(q--){
		int x;
		cin>>x;
		cout<<val[x]<<'\n';
	}
	return 0;
}
```

- 总体时间复杂度 $O(M\log M)$。
- 代码应该还算清晰吧，就是有些长。

### 注意

- 若当一个点和其余所有点合并时，由于相乘可能会超 `int`，要开 `long long`。
- 另外还要注意数组大小，重构树点数最大可达 $2N​$。

### 题目位置

- [P15455](https://www.luogu.com.cn/problem/P15455)
