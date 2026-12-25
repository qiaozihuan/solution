考虑如果只有前 $4$ 个操作，我们应该怎么做。

显然，如果只有前 $4$ 个操作，我们直接对整棵树树链剖分，对于每条链维护线段树，对于每个线段树上的结点维护 `mx` 表示区间最大值，`mn` 表示区间最小值，`sum` 表示区间和，`addtag` 表示加的懒标记即可。

但是现在来了个 $5$ 号操作，这怎么办呢？

我们想想，什么数据结构能够维护区间翻转？就是平衡树了。我们把维护每条链的线段树换成平衡树，多加一个 `val` 表示当前结点的权值，再多维护一个 `revtag` 表示区间翻转标记即可。

但是我们不仅要维护一条链上的翻转操作，还要把多条链一起翻转，这怎么办呢？

我们考虑把多条链上的平衡树合在一起，合成一棵“大”平衡树，然后翻转这棵“大”平衡树，最后拆分。“合”平衡树和“拆”平衡树让我们想到 FHQ Treap 这种平衡树。于是树链剖分 + FHQ Treap，本题就做完了。

---

还是剖一下代码吧。数据结构不讲代码讲什么。

我们先要考虑清楚，每个平衡树结点要维护的信息。每个平衡树结点要维护以下信息：

-	`siz` 表示结点的子树大小。这是为了合树拆树而维护的。我们拆树的时候，会按照每条链的长度把原来的平衡树一棵一棵拆出来。

-	`ch` 表示结点的左右儿子。

-	`val` 表示结点的权值。注意这是平衡树而不是线段树，每个结点都对应区间上的一个点，所以每个结点都有权值。

-	`mx` 和 `mn` 分别表示区间的最大值和最小值。

-	`dat` 表示一个随机生成的数，用于维护平衡树的堆性质。

-	`sum` 表示区间和。

-	`addtag` 表示区间加标记，`revtag` 表示区间翻转标记。

先明确我们的平衡树要维护好这些，自然就可以写出平衡树部分的代码。注意，下面平衡树拆树的部分是把平衡树的前 `val` 个树拆出来，而不是按照权值拆分。

```cpp
std::mt19937 rnd(std::random_device{}());
namespace FHQTreap{
	struct TreapNode{
		int siz,ch[2];
		long long val,mx,mn,dat;
		long long sum;
		long long addtag;
		bool revtag;
	}tr[MAXN];
	int tot=0;
	#define ls(u) tr[u].ch[0]
	#define rs(u) tr[u].ch[1]
	void New(){
		tr[++tot].siz=1;
		tr[tot].dat=rnd();
	}
	inline void pushup(int &u){
		tr[u].siz=tr[ls(u)].siz+tr[rs(u)].siz+1;
		tr[u].sum=tr[ls(u)].sum+tr[rs(u)].sum+tr[u].val;
		tr[u].mx=tr[u].mn=tr[u].val;
		if(ls(u)){
			tr[u].mx=std::max(tr[u].mx,tr[ls(u)].mx);
			tr[u].mn=std::min(tr[u].mn,tr[ls(u)].mn);
		}
		if(rs(u)){
			tr[u].mx=std::max(tr[u].mx,tr[rs(u)].mx);
			tr[u].mn=std::min(tr[u].mn,tr[rs(u)].mn);
		}
	}
	inline void add_addtag(int u,long long k){
		if(!u){
			return;
		}
		tr[u].mx+=k;tr[u].mn+=k;tr[u].val+=k;
		tr[u].sum+=tr[u].siz*k;tr[u].addtag+=k;
	}
	inline void add_revtag(int u){
		if(!u){
			return;
		}
		std::swap(ls(u),rs(u));
		tr[u].revtag=!tr[u].revtag;
	}
	inline void pushdown(int u){
		if(tr[u].addtag){
			add_addtag(ls(u),tr[u].addtag);
			add_addtag(rs(u),tr[u].addtag);
			tr[u].addtag=0;
		}
		if(tr[u].revtag){
			add_revtag(ls(u));
			add_revtag(rs(u));
			tr[u].revtag=false;
		}
	}
	void Split(int u,int val,int &L,int &R){
		if(u==0){
			L=R=0;
			return;
		}
		pushdown(u);
		if(tr[ls(u)].siz<val){
			L=u;
			Split(rs(u),val-tr[ls(u)].siz-1,rs(u),R);
		}
		else{
			R=u;
			Split(ls(u),val,L,ls(u));
		}
		pushup(u);
	}
	int Merge(int L,int R){
		if(L==0||R==0){
			return L|R;
		}
		if(tr[L].dat<tr[R].dat){
			pushdown(L);
			rs(L)=Merge(rs(L),R);
			pushup(L);
			return L;
		}
		else{
			pushdown(R);
			ls(R)=Merge(L,ls(R));
			pushup(R);
			return R;
		}
	}
}
```

如果一会不知道哪里错了，查看是不是写漏了 `pushdown` 或 `pushup`。实在不行，也可以多加几个 `pushdown` 和 `pushup` 在代码里。

接下来我们要放细节最多的部分，就是合树和拆树。前面提到，翻转一条 $u$ 到 $v$ 的路径的时候，我们要把路径所涉及的所有链上的平衡树都合起来。但在 $u$ 和 $v$ 不断往上跳的过程中，它们迟早会跳到同一条链上，这个时候就要单独把 $u$ 到 $v$ 这部分所对应的区间拆出来。

我们先来看拆树。

```cpp
void Split(int u,int v){
	Rt=t1=t2=0;
	rever=false;
	int rt1=0,rt2=0,tmp;
	while(tr[u].topnode^tr[v].topnode){
		if(tr[tr[u].topnode].depth>tr[tr[v].topnode].depth){
			a[++t1][0]=tr[u].topnode;//a表示u这边的信息，a[i][0]表示u这边每条链的链顶，a[i][1]表示每条链被拆出的长度
			FHQTreap::Split(root[tr[u].topnode],a[t1][1]=tr[u].depth-tr[tr[u].topnode].depth+1,tmp,root[tr[u].topnode]);
			rt1=FHQTreap::Merge(tmp,rt1);//两棵“大”树都是从上（深度浅的地方）往下（深度深的地方）记录序列
			u=tr[tr[u].topnode].fathernode;
		}
		else{
			b[++t2][0]=tr[v].topnode//b表示v这边的信息
			FHQTreap::Split(root[tr[v].topnode],b[t2][1]=tr[v].depth-tr[tr[v].topnode].depth+1,tmp,root[tr[v].topnode]);
			rt2=FHQTreap::Merge(tmp,rt2);
			v=tr[tr[v].topnode].fathernode;
		}
	}
	if(tr[u].depth>tr[v].depth){
		std::swap(u,v);
		rever=true;
	}
	TTTTTTT=tr[u].topnode,lllllll=tr[v].depth-tr[u].depth+1;//变量名逐渐失控
	FHQTreap::Split(root[tr[v].topnode],tr[v].depth-tr[tr[v].topnode].depth+1,root[tr[v].topnode],D);
	FHQTreap::Split(root[tr[u].topnode],tr[u].depth-tr[tr[u].topnode].depth,U,root[tr[u].topnode]);
	FHQTreap::add_revtag(rt1);//执行了这一步之后，整个序列才能合起来，正确的序列应该是u从深往浅，v从浅往深
	if(rever){
		FHQTreap::add_revtag(root[tr[u].topnode]);
	}
	Rt=FHQTreap::Merge(FHQTreap::Merge(rt1,root[tr[u].topnode]),rt2);//最后合成的“大”树是u-中-v的，这个后面有用
}
```

接下来考虑合树。合树就是把每棵树被拆掉的部分合并回去。这就是我们要记录每棵树被拆掉部分的 `siz` 的原因。

```cpp
void Merge(){//把乱序的Treap全部Merge回来
	int tmp;
	for(int i=1;i<=t1;++i){//处理u这边被拆掉的树
		FHQTreap::Split(Rt,a[i][1],tmp,Rt);
		FHQTreap::add_revtag(tmp);//由于前面有一步FHQTreap::add_revtag(rt1)，所以现在要反转回来
		root[a[i][0]]=FHQTreap::Merge(tmp,root[a[i][0]]);
	}
	FHQTreap::Split(Rt,lllllll,tmp,Rt);//由于大树顺序是u-中-v，所以中在v前面被处理
	if(rever){
		FHQTreap::add_revtag(tmp);
	}
	root[TTTTTTT]=FHQTreap::Merge(FHQTreap::Merge(U,tmp),D);
	for(int i=t2;i>=1;--i){
		FHQTreap::Split(Rt,b[i][1],tmp,Rt);
		root[b[i][0]]=FHQTreap::Merge(tmp,root[b[i][0]]);
	}
}
```

至于树链剖分和主函数就不讲了，应该都会。

对于每一条链，有 $O(\log n)$ 条链，这说明有 $O(\log n)$ 棵平衡树，合和拆平衡树的复杂度是 $O(\log n)$，所以总复杂度是 $O(n\log^2 n)$。

本来还想提醒一下常数，看了眼数据范围，算了，大家爱咋写咋写吧。
