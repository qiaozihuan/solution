# 题解：P8314 Parkovi
## Part 1：题目大意
### Part 1.1：简化题意
有一个 $n$ 个节点的树，第 $i$ 条边连接着 $a_i$ 与 $b_i$ 两个点，权值为 $w_i$。

现在将其中 $k$ 个点染上色，使得未染色点距已染色点的**最大值最小**。

请你输出这个最大值，并且给出需要将哪些点染色。对于多组解的数据，只需输出一种可能的解。

### Part 1.2：限制
- 对于 $100\%$ 的数据，$1\le k\le n\le2\times10^5,1\le a_i,b_i\le n,1\le w_i \le 1\times10^9$。

- 时间 $3$ 秒，空间 $500$ MB。

## Part 2：思路
### Part 2.1：核心算法：二分答案
由题目要求：**最大值最小**，使用二分答案。

于是，我们只需要解决如何判定：是否有方案满足其最大值不超过 $c$（$c$ 为二分答案）。

如何判定呢？

### Part 2.2：判断可行性
那么我们如何判断某点该不该染色呢？

模仿 [P2899](https://www.luogu.com.cn/problem/P2899) 的贪心思想，我们需要使染色点尽可能靠近根节点，而不是叶子结点。

所以，我们得到 dfs 的核心：贪心。

### Part 2.3：dfs 贪心判断
#### Part 2.3.1：声明
为了记叙方便，提前声明一下变量：

1. $d\_mn_i$ 表示第 $i$ 个节点到其子树中已染色点的最近距离。初始值：$\infin$。

2. $d\_mx_i$ 表示第 $i$ 个节点到其子树中未染色点的最大距离。特别的，$-\infin$ 表示其子树中未染色点已全部被覆盖。

3. $i$ 表示当前节点编号，$fa$ 表示父亲节点编号，$to$ 表示遍历的子树根编号，$d$ 表示 $w_{x,fa}$，$c$ 表示二分答案中要求的最大值。

4. 如无特殊说明，$to\in son_x,to\ne fa$。

5. 节点 $x$ 被覆盖意为 $d\_mn_x\le c$。

#### Part 2.3.2：dfs
首先，找到 $d\_mn_i$：

$$d\_mn_i=\min\{d\_mn_{to}+w_{i,to}\}$$

接着，初始化 $d\_mx_i$：

$$d\_mx_i=\begin{cases}
0&d\_mn_i>c\\
-\infin&d\_mn_i\le c
\end{cases}$$

然后，更新 $d\_mx_i$：

$$d\_mx_i=\max_{d\_mn_i+d\_mx_{to}+w_{i,to}>c}\{d\_mx_{to}+w_{i,to}\}$$

注意限制条件：距根最近的公园距离 $d\_mn_i+$ 根到子树根距离 $w_{i,to}+$ 子树根到最远未覆盖点距离 $d\_mx_{to}>c$。

最后，判断是否建公园的依据：$d\_mx_i+d>c$（如果在父亲处建已经来不及了，因为 $w_{i,fa}>0$，所以 $d\_mx_i+d+w_{i,fa}>c$，父亲是覆盖不到这个节点的）。

#### Part 2.3.3：check 函数
``` cpp
int n,k;
inline bool check(ll t){
	rec.clear();		// 记得清空
	dfs(1,0,0,t);
	if(d_mx[1]!=-INF)		// 如果到了根 1 上，还有没被覆盖的节点，那根也必须建上公园
		rec.push_back(1);
	return rec.size()<=k;
}
```

### Part 2.4：最终答案
注意要建够 $k$ 个，乱建也行。

## Part 3：代码&注释
不开 `long long` 见祖宗。

``` cpp
#include<bits/stdc++.h>
using namespace std;

#define ll long long

#define N 200005
#define M 400005

const ll INF= 0x3f3f3f3f3f3f3f3fll;

int head[N],cnt=0;
struct EDGE{
	int to,next;
	ll val;
}edge[M];

inline void addEdge(int from,int to,ll val){
	edge[++cnt]={to,head[from],val};
	head[from]=cnt;
	return ;
}

vector<int>rec;

ll d_mn[N];			// 表示第 i 个节点到其子树中已染色点的最近距离。
ll d_mx[N];			// 表示第 $i$ 个节点到其子树中未染色点的最大距离。特别的，-INF 表示其子树中未染色点已全部被覆盖。
// x：当前点编号
// fa：父亲
// d1：父亲距 x 距离
// c：最大值
void dfs(const int x,const int fa,const ll d,const ll c){
	d_mn[x]=INF;
	for(int i=head[x];i;i=edge[i].next){
		int to=edge[i].to;
		if(to==fa) continue;
		
		// 没记错的话，这里应该叫后序递归
		// 因为要获取到子树的信息，要先走一遍子树
		dfs(to,x,edge[i].val,c);
		d_mn[x]=min(d_mn[x],d_mn[to]+edge[i].val);
	}
	
	if(d_mn[x]>c){		// 节点未被覆盖
		d_mx[x]=0;
	}else{				// 节点已被覆盖
		d_mx[x]=-INF;
	}
	
	for(int i=head[x];i;i=edge[i].next){
		int to=edge[i].to;
		if(to==fa) continue;
		if(d_mn[x]+d_mx[to]+edge[i].val>c){				// 距根最近的公园距离+根到子树根距离+子树根到最远未覆盖点距离>c
			d_mx[x]=max(d_mx[x],d_mx[to]+edge[i].val);
		}
	}
	
	// 建公园 
	if(d_mx[x]+d>c){			// 再建浅一点就会爆炸
		d_mn[x]=0,d_mx[x]=-INF;
		rec.push_back(x);
	}
}

int n,k;
inline bool check(ll t){
	rec.clear();		// 记得清空
	dfs(1,0,0,t);
	if(d_mx[1]!=-INF)		// 如果到了根 1 上，还有没被覆盖的节点，那根也必须建上公园
		rec.push_back(1);
	return rec.size()<=k;
}

signed main(){
	ios_base::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	
	cin>>n>>k;
	for(int i=1,a,b,c;i<n;++i){
		cin>>a>>b>>c;
		addEdge(a,b,c);
		addEdge(b,a,c);
	}
	
	/* 二分开始 */
	ll l=0,r=INF,mid,tp;		// tp 表示最终答案，其余应该一样
	vector<int>ans;
	while(l<=r){
		mid=(l+r)>>1;
		if(check(mid)){
			ans=rec;
			tp=mid;
			r=mid-1;
		}else{
			l=mid+1;
		}
	}
	
	cout<<tp<<'\n';
	
	int p=0;
	if(ans.size()<k){		// 没有建够，随便乱建一点
		set<int>ck;
		for(auto it:ans)
			ck.insert(it);    
		while(ans.size()<k){
			if(!ck.count(++p)) ans.push_back(p);
		}
	}
	for(auto it:ans){
		cout<<it<<' ';
	}
	return 0;
}
```
