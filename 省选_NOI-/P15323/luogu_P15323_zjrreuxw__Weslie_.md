赛前神奇交互题。

## 叶子结点的特殊性质。

我们考虑询问出来的这个东西没啥性质，因为牵扯到大量分讨。不妨考虑交互题定律：

- 询问没啥性质的，就去找有性质的特殊点。

我们看看这个题的性质是什么。OI/IOI 赛制优势：直接看数据范围就可以发现一些什么。我们看这个题的性质：

> 保证至多有一个度数为 $1$ 的点。

> 保证度数为 $1$ 的点数量不超过 $200$。

这是咋回事呢？我们注意到，树上度数为 $1$ 的点就是叶子。所以我们看看叶子结点有什么性质。

- 性质 $1$：询问所有的 $(1,x)$，答案最小的一定是叶子结点。

考虑证明这个性质。考虑对于点 $u$ 和它的父亲 $fa$，询问 $(1,fa)$ 得到的答案事实上包含 $(1,u)$ 的答案。原因是：$u$ 内所有点都在 $fa$ 子树内，所以也会被计入 $(1,fa)$ 答案中。

从而我们现在可以确定出一个叶子结点。

那如果我们只询问 $(1,x)$ 来确定行不行呢？这是不科学的。

假设 $x$ 在 $1$ 的儿子 $v$ 的子树内，则有 $(1,x)$ 的答案为：

$$(n-siz_v)siz_x$$

由于我们不知道 $v$，这个自然也求不了。

但是对于叶子结点 $p$，我们把它拎起来当根，则有上式中的 $v$ 是唯一的，且 $siz_v=n-1$。

所以 $(p,x)$ 的答案是 $siz_x$。这就很有性质了。

## 还原树

然后我们考虑求出来 $siz_x$ 之后确定每一条边。很显然有：

- 若 $u$ 是 $v$ 的父亲，则 $siz_u>siz_v$。

所以按照 $siz$ 从小到大排序。然后由于 $n\le 4000$，第 $i$ 个点直接暴力去找它前面的点里面哪些是它的儿子即可。

如果 $(x,y)$ 满足 $x$ 是 $y$ 的父亲，应该有：

$$ans_{(x,y)}=siz_y(n-siz_y)$$

其中 $ans_{(x,y)}$ 是询问 $(x,y)$ 获得的答案。原因就是 $y$ 子树内任取一个，子树外任取一个。

于是我们判断即可。

## 卡次数

你会发现写完了有一个点过不了。所以我们考虑优化一下：

- 询问记忆化：重复问过的 $(x,y)$ 不必再来一遍。
- 若 $u$ 是 $v$ 的父亲，则 $siz_u>siz_v$。所以 $siz_u=siz_v$ 的点不需要再问了。

::::success[Code]
```
#include<bits/stdc++.h>
using namespace std;
const int N=4005;
int query(int u, int v);
struct node{
	int pos,num;
	friend bool operator <(node _,node __){
		return _.num<__.num;
	}
}b[N];
struct Node{
	int pos,siz;
	friend bool operator <(Node _,Node __){
		return _.siz<__.siz;
	}
}a[N];
set<int>h;
int vis[N],ps[N];
int qry[N][N];
int quey(int x,int y){
	if(qry[x][y])return qry[x][y];
	return qry[x][y]=qry[y][x]=query(x,y);
}
std::vector<std::pair<int, int>> guess(int n){
	b[1].pos=1;b[1].num=n*(n-1)/2;
	for(int i=2;i<=n;i++){
		b[i].pos=i;
		b[i].num=quey(1,i);
	} 
	sort(b+1,b+n+1);
	int p=b[1].pos;
	for(int i=1;i<=n;i++){
		a[i].pos=i;
		if(i!=p)a[i].siz=quey(a[i].pos,p);
		else a[i].siz=n;
	}
	sort(a+1,a+n+1);
	for(int i=1;i<=n;i++){
		ps[a[i].pos]=i;
	}
	std::vector<std::pair<int, int>>g;
	vector<int>q;
	h.clear();
	for(int i=1;i<=n;i++){
		if(a[i].siz==1){
			h.insert(a[i].pos);
			continue;
		}
		q.clear();
		for(int y:h){
			if(a[i].siz==a[ps[y]].siz)continue;
			int t=quey(a[i].pos,y);
			if(t==(n-a[ps[y]].siz)*a[ps[y]].siz);else continue;
			g.push_back(make_pair(a[i].pos,y));
			q.push_back(y);
		}
		for(int y:q)h.erase(y);
		h.insert(a[i].pos);
	}
	return g;
} 
```

::::
