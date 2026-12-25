# P7563 [JOISC 2021 Day4] 最悪の記者 4 (Worst Reporter 4)

[[JOISC 2021 Day4] 最悪の記者 4 (Worst Reporter 4)](https://www.luogu.com.cn/problem/P7563)

略去题面。

首先需要对 $h$ 离散化，下文 $h$ 默认为离散化后的结果，记 $m$ 表示离散化后的数字在 $[1,m]$ 之间。

接下来，我们按照部分分思考。

## Subtask 1

如果按照 $i$ 到 $a_i$ 建图，可以发现建的是一颗内向树（儿子节点连向父亲）。即儿子的 $h$ 大于父亲的。

既然建出了树，考虑树形 DP。

设 $f(u,i)$ 表示 $u$ 取 $i$ 时，使其子树全部符合条件所需要的代价。

记 $v$ 为 $u$ 的儿子，有转移：

$$
f(u,i) = ( \sum_v ( \min_{i \leq j \leq m} f(v,j) ) ) + [ h_u \not= i ] c_i
$$

时间复杂度 $O(nm)$。

## Subtask 2

与 Subtask 1 性状相同，数据范围加大，考虑进行优化。

观察状态转移方程，发现类似一个区间最值与区间修改问题，考虑将每一个 $f(u)$ 的第二维用线段树记录。

那么转移的过程不难想到需要用线段树合并完成。我们还需要继续简化。

如果将答案提前加上 $\sum_{i=1}^n c_i$ 那么转移方程可以变成：

$$
f(u,i) = ( \sum_v ( \min_{i \leq j \leq m} f(v,j) ) ) - [ h_u = i ] c_i
$$

然后就变成了区间最值与单点修改问题，单点修改好处理，关键是区间最值与合并过程。

首先，对于每一个 $v$ 一个个往 $u$ 上合并即可，现在我们专注于两个线段树之间的合并。

即对于两个线段树 $u$,$v$ 如何求出所有的：

$$
\min_{i \leq j \leq m} f(u,j) + \min_{i \leq j \leq m} f(v,j)
$$

设：

$$
g(i) = \min \{ f(u,i) + \min_{i \leq j \leq m} f(v,j) , f(v,i) + \min_{i \leq j \leq m} f(u,j) \}
$$

那么：

$$
f(u,i) = \min_{i \leq j \leq m} g(i)
$$

现在只需要维护 $g$ 通过区间查询得到 $f$。

尽管 $i$ 是变的，但是上界 $m$ 没有变。我们其实就是需要维护后缀，所以我们要优先走右子树。

当只有一个子树合并的时候，我们先维护该子树的后缀，再将另一个子树的后缀加上去，注意这里涉及区间修改，需要懒标记。

当走到了叶子节点，同样的，先维护后缀，然后看是 $u$ 的值加上 $v$ 的后缀，还是反过来。

附上代码片段，方便理解。

```cpp
void Merge(int &u,int v){
    if(!u&&!v) return;
    else if(!u) mnv=min(mnv,a[v].v),Update(v,mnu),u=v;
    else if(!v) mnu=min(mnu,a[u].v),Update(u,mnv),u=u;
    else if(a[u].l==a[u].r) {
        mnu=min(mnu,a[u].v),mnv=min(mnv,a[v].v);
        if(a[u].v+mnv<a[v].v+mnu)
            a[u].v+=mnv,u=u;
        else a[v].v+=mnu,u=v;
    }
    else{
        Pushdown(u),Pushdown(v);
        Merge(a[u].rs,a[v].rs);
        Merge(a[u].ls,a[v].ls);
        Pushup(u);
    }
}
```

对于 $- [ h_u = i ] c_i$ 的处理，由于我们维护的是 $g$，所以需要先查询出 $f$ 然后覆盖。

其他的操作比较常规，具体见文末代码。

## Subtask 3

现在由树变成了基环森林。首先环内的点的 $h$ 相同，可以缩点，DP 之后，环上的点要不取其中某一个值，要不取所有 $f$ 中的最小值。

找环使用拓扑排序，由于其有向性，可以写出非常简洁的代码，参考文末代码注释。

最后答案全部相加即可，记得加上 $\sum_{i=1}^n c_i$（上文提及过这一步转换）。

## 值得注意的

- 记得开 long long
- $f(u,i)$ 为负数
- Merge 记得初始化后缀

## 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
#define fi first
#define se second
#define ll long long
const int maxn=2*1e5+5;
int n;
int h[maxn],rh[maxn],rk;
unordered_map<int,int> mp;//离散化
int c[maxn];
ll ans;
namespace T{//线段树
	struct Tree{int l,r,ls,rs;ll v,t;};
	Tree a[maxn*60];
	int at;
	int rt[maxn],nrt[maxn];//节点的根，缩点的根
	ll mnu,mnv;//后缀
	inline void Update(int u,ll v){
		if(u) a[u].v+=v,a[u].t+=v;
	}
	inline void Pushup(int u){
		a[u].v=min(a[a[u].ls].v,a[a[u].rs].v);
	}
	inline void Pushdown(int u){//记得有懒标记
		if(a[u].t){
			Update(a[u].ls,a[u].t);
			Update(a[u].rs,a[u].t);
			a[u].t=0;
		}
	}
	void Insert(int &u,int l,int r,int p,ll v){//单点修改，这里选择直接覆盖
		if(!u) u=++at;
		a[u].l=l,a[u].r=r;
		if(a[u].l==a[u].r) a[u].v=v;
		else{
			int mid=(a[u].r-a[u].l)/2+a[u].l;
			Pushdown(u);
			if(p<=mid) Insert(a[u].ls,l,mid,p,v);
			else Insert(a[u].rs,mid+1,r,p,v);
			Pushup(u);
		}
	}
	void Merge(int &u,int v){//合并，正文中有详解
		if(!u&&!v) return;
		else if(!u) mnv=min(mnv,a[v].v),Update(v,mnu),u=v;
		else if(!v) mnu=min(mnu,a[u].v),Update(u,mnv),u=u;
		else if(a[u].l==a[u].r) {
			mnu=min(mnu,a[u].v),mnv=min(mnv,a[v].v);
			if(a[u].v+mnv<a[v].v+mnu)
				a[u].v+=mnv,u=u;
			else a[v].v+=mnu,u=v;
		}
		else{
			Pushdown(u),Pushdown(v);
			Merge(a[u].rs,a[v].rs);
			Merge(a[u].ls,a[v].ls);
			Pushup(u);
		}
	}
	ll Query(int u,int l,int r){//查询
		if(!u) return 0;
		else if(l<=a[u].l&&a[u].r<=r) return a[u].v;
		else{
			int mid=(a[u].r-a[u].l)/2+a[u].l;
			ll mn=0;
			Pushdown(u);
			if(l<=mid) mn=min(mn,Query(a[u].ls,l,r));
			if(mid<r) mn=min(mn,Query(a[u].rs,l,r));
			return mn;
		}
	}
	void RMerge(int &u,int v){//记得初始化前缀，注意 f 值为负数
		mnu=mnv=0;
		Merge(u,v);
	}
}
using namespace T;
namespace G{
	struct Edge{int u,v,nxt;};
	Edge e[maxn];//指向儿子
	int hd[maxn],et;
	int idg[maxn];//入度
	int to[maxn+5];//指向父亲
	queue<int> qi;
	int rng[maxn],tot;//环编号
	vector<pii> vp[maxn];//环内节点 h，c 信息，后面需要排序
	inline void Init(){
		memset(e,-1,sizeof(e));
		memset(hd,-1,sizeof(hd));
	}
	inline void Adde(int u,int v){
		e[et].u=u,e[et].v=v;
		e[et].nxt=hd[u],hd[u]=et++;
	}
	void Ring(int u){//找环（有向）
		rng[u]=tot;
		vp[tot].push_back(pii(h[u],c[u]));
		if(!rng[to[u]]) Ring(to[u]);
	}
	inline void Bfs(){//拓扑排序，找环
		int u;
		for(int i=1;i<=n;i++)
			if(!idg[i]) qi.push(i);
		while(!qi.empty()){
			u=qi.front(),qi.pop();
			if(!(--idg[to[u]])) qi.push(to[u]);
		}
		for(int i=1;i<=n;i++)
			if(!rng[i]&&idg[i]) tot++,Ring(i);
	}
	void Dfs(int u){//树上 DP
		int v;
		for(int i=hd[u];~i;i=e[i].nxt){
			v=e[i].v;
			Dfs(v);
			RMerge(rt[u],rt[v]);//合并，转移
		}
		Insert(rt[u],1,rk,h[u],Query(rt[u],h[u],rk)-c[u]);//单点修改
//		Modify(rt[u],1,rk,h[u],-c[u]);
	}
	inline void Calc(){
		ll res,sh,sc;
		for(int i=1;i<=n;i++)
			if(!idg[i]&&idg[to[i]])
				Dfs(i),RMerge(nrt[rng[to[i]]],rt[i]);//树上 DP ，合并到环上
		for(int i=1;i<=tot;i++){//统计环贡献的答案
			sort(vp[i].begin(),vp[i].end());//排序，使相同的 h 排在一起
			res=a[nrt[i]].v;//取全局最小
			sh=vp[i][0].fi,sc=vp[i][0].se;
			for(int j=1;j<(int)vp[i].size();j++){//选择 h 值
				if(sh==vp[i][j].fi) sc+=vp[i][j].se;
				else{
					res=min(res,Query(nrt[i],sh,rk)-sc);
					sh=vp[i][j].fi,sc=vp[i][j].se;
				}
			}
			res=min(res,Query(nrt[i],sh,rk)-sc);
			ans+=res;
		}
	}
}
using namespace G;
signed main(){
	Init();
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%d%d%d",&to[i],&h[i],&c[i]);
		Adde(to[i],i),idg[to[i]]++;
		rh[i]=h[i],ans+=c[i];
	}
	sort(rh+1,rh+n+1);//离散化
	for(int i=1;i<=n;i++)
		if(!mp[rh[i]]) mp[rh[i]]=++rk;
	for(int i=1;i<=n;i++) h[i]=mp[h[i]];
	Bfs(),Calc();
	printf("%lld",ans);
	return 0;
}
```

## 鸣谢

[ZillionX的题解](https://www.luogu.com.cn/blog/ZillionX/solution-p7563)

给了我很大的帮助。
