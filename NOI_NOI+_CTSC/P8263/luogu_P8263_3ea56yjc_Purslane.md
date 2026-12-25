# Solution

我之前只会 fhq。现在不得不开坑学一个新的平衡树：$\text{Weight Balanced Leafy Tree}$（$\text{WBLT}$）。下面是学习笔记和这题的题解。

## 什么是 $\text{Weight Balanced Leafy Tree}$

首先定义 $\text{Leafy Tree}$。它是一种只在叶子节点处维护信息，非叶子节点维护区间信息，每个非叶子节点至少有两个儿子节点的数据结构。比如，线段树就是一种 $\text{Leafy Tree}$，而 $\text{treap}$ 以及 $\text{fhq-treap}$ 都不是 $\text{Leafy Tree}$。而顾名思义，$\text{Weighted Balanced Leafy Tree}$ 就是利用 $\text{weight}$（子树内叶子节点的大小）来平衡树的形态，保证复杂度的数据结构。对，这是一种**平衡树**。

![](https://s11.ax1x.com/2024/01/20/pFEr10O.png)

如图，这就是一个 $\text{Leafy Tree}$，红色的节点是叶子，绿色的节点表示整个区间。

## 基于 $\text{Leafy Tree}$ 实现 $\text{Binary Search Tree}$ 的方法

考虑基本的 $\text{BST}$ 需要实现哪些操作：按照中序遍历维护序列大小（也即叶子结点权值大小）；插入，删除。

实现第一种功能，我们可以在每个节点维护**整个区间（或者这个叶子节点）的最大值**，需要满足 $\text{mx}_{lson} \le \text{mx}_{rson}$。但是很显然，满足这个条件并不是这棵树是 $\text{BST}$ 的充分条件，理论上必须有 $\text{mx}_{lson} \le \text{mn}_{rson}$ 才是充分的。不过我们只需要在插入的过程中始终满足 $\text{BST}$ 的性质即可。

对于第二种功能，我们可以考虑像普通的 $\text{BST}$ 一样不断选择一个子树走下去。比如，假设我们当前要插入 $val$。当 $val > \text{mx}_{lson}$ 的时候走向右节点，否则走向左节点。这样会一直走到一个叶子结点，而且 $val$ 不大于当前这个节点的权值。那么考虑新开一个非叶子结点来表示新插入的节点和当前节点的整体。效果如下图所示。嫩绿色的点表示新开的节点。

![](https://s11.ax1x.com/2024/01/20/pFEr6hj.png)

而对于删除操作，我们可以精准定位到该值对应的节点（也是类似于平衡树上二分的操作），然后删除这个点。但是你发现可能出现问题的是非叶子节点，因为它们也许就没有两个儿子了（而且这个问题的只有删掉的这个叶子的父亲才可能出现）。我们直接把这个父亲用原有节点的兄弟替代即可。效果差不多是这样的。

![](https://s11.ax1x.com/2024/01/20/pFErhuV.png)

（应该能看出来我删掉了哪个节点）

## 利用 $\text{Weight}$ 使 $\text{Leafy Tree}$ 拥有正确的形态

肉眼可见，上文中我画的几张图长得都不大匀称。因此我们引入一个平衡因子 $\alpha$。定义 $w_u$ 为 $u$ 节点所表示的区间中**叶子结点的个数**。若 $\dfrac{\min\{w_{lson},w_{rson}\}}{w_u} \ge \alpha$，那么就称节点 $u$ 是平衡的，否则称节点 $u$ 是不平衡的。

因此如果 $\dfrac{min\{w_{lson},w_{rson}\}}{w_u} < \alpha$，必定有一个节点拥有很多的叶子节点，另一个很少。这时候我们就要进行**旋转操作**。旋转的基本思想是：**把过重的那个子树的两个儿子分开，把其中一个和较轻的子树合并称一个新的区间（也就是拿一个新的非叶子节点把他们连接起来）**。和 $\text{Splay}$ 的左旋右旋不一样，我们只会对重的儿子进行操作。效果如图所示。

![](https://s11.ax1x.com/2024/01/20/pFEsGrV.png)

不过呢，可能有一个问题。在上面这种操作中，如果 $\text{B}$ 子树内有特别多的节点，虽然 $\text{A}$ 和 $\text{B}$ 是平横的，但是再加上 $\text{C}$ 之后可能会导致新的失衡。可以画个图感性理解一下。

![](https://s11.ax1x.com/2024/01/20/pFEsdPJ.png)

这时候就有必要引入双旋操作。我们不加证明的断定：如果重儿子拆掉的、将于轻儿子合并的子树在重儿子中的占比超过 $\dfrac{1-2\alpha}{1-\alpha}$，那么将进行双旋。也就是先让这个占比超过 $\dfrac{1-2\alpha}{1-\alpha}$ 的子树给拆开，和它的兄弟（在上图中是 $\text{C}$ ）合并（也就是对 $\text{BC}$ 这个子树进行单旋），然后再对整棵树进行单旋。效果如图所示。

![](https://s11.ax1x.com/2024/01/20/pFEsyqK.png)

> 证明？等哪天我闲下来了（差不多省选之后）再来补一补吧。记得提醒我。

> 注：一般，$\alpha = 1 - \dfrac{\sqrt 2}{2}$。

## $\text{Weight Balanced Leafy Tree}$ 的区间操作

我们很容易设计出一个类似线段树的打 tag 的操作（但是注意在旋转的时候，要把所有儿子情况出现改变的点的 tag 都下传，比如上图中的红色，紫色和 $\text{B}$。）

但是 $\text{WBLT}$ 是可以进行分裂与合并的。

先考虑合并。假设我们要把 $u$ 和 $v$ 合并起来，$u$ 在 $v$ 的左侧。

如果两棵树之间用一个非叶子节点连接起来，就是平衡的，那么直接这样合并。否则不妨假设 $u$ 比 $v$ 小。那么我们要把 $u$ 和 $v$ 的**左子树**合并，这相当于我们直接合并之后做了一次单旋操作。

但是这样可能还是让合并后的左子树不平衡。于是我们可以考虑再进行双选操作，其实就是 $u$ 和 $v$ 的左子树的左子树合并，$v$ 的左子树的右子树和 $v$ 的右子树合并，它们整体再合并。

考虑分裂。其实就是按照 $\text{fhq-treap}$ 那么写。不过要用我们的 $\text{merge}$ 函数合并而不是直接把某个子树过继给另一个树。

## $\text{Weight Balanced Leafy Tree}$ 的可持久化操作

如果没有旋转操作，基本和可持久化 $\text{fhq-treap}$ 是一样的。

但是你发现旋转操作并不是和 $\text{splay}$ 那样大规模改变树的形态。从宏观上，它只不过是几个点的左儿子和右儿子的下标出现了改变。其实本质相同。

## 复杂度略谈

树高是 $O(\log_{\frac{1}{\alpha}} n) = O( \log n)$ 的。（准确来说，你通过一系列操作实现这个目标。）

合并的复杂度是 $O(|\log_{\frac{1}{\alpha}} \dfrac{w_1}{w_2} |)$ 的。

证明略。

## 这道题怎么做

我们发现，真正有趣的是操作 $1$ 和操作 $2$。考虑先用 $\text{split}$ 操作分裂出的这个区间赋值 $k$ 次。我们考虑**倍增优化**，通过合并两个一样的树（注意，在可持久化平衡树中，这样不会出现任何矛盾），得到这一段复制 $2^k$ 之后的结果。

带反转复制的时候，考虑最开始多一个 $1$ 只相当于多反转一次。所以我们记录一个表示翻转的 tag。

> 实现的时候发现这里有点细节。考虑维护 $S_i$ 为这个字符串带反翻转 $2^i$ 次的结果，$T_i$ 表示这个字符串的反串翻转 $2^i$ 次的结果。那么 $S_{i+1} = \text{merge} ( S_i,T_i)$，$T_{i+1} = \text{merge} (T_i,S_i)$。

不过要注意，我们对于这棵树的一切操作，都得返回副本。

几个注意点：

1. $\text{WBLT}$ 和 $\text{fhq-treap}$ 的分裂是有区别的，注意边界情况的差异。
2. 可持久化的时候不要进行垃圾回收。谁知道你会不会一不小心把我没用上，但是别人用上的节点给删了。
3. 用 1 GB，空间开大一点，就不用精细实现了。
4. 这道题其实不需要 rotate 操作。
5. 记得及时 push_down，只要这个点的子树被修改了就要下传标记。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5e7+10,MAXM=4e5+10;
const double alpha=1.0-sqrt(2.0)/2.0;
struct Node {int lson,rson,sze,sum;bool flp;}t[MAXN];
int rt,n,q,tot,rev[MAXM],ori[MAXM];
int get_node(void) {return ++tot;}
int push_up(int u,int v) {
	int rt=get_node();
	return t[rt]={u,v,t[u].sze+t[v].sze,t[u].sum+t[v].sum,0},rt;
}
int add_tag(int u) {
	if(!u) return 0;
	int rt=get_node();
	return t[rt]=t[u],swap(t[rt].lson,t[rt].rson),t[rt].flp^=1,rt;	
}
void push_down(int u) {
	if(t[u].flp) t[u].flp=0,t[u].lson=add_tag(t[u].lson),t[u].rson=add_tag(t[u].rson);
	return ;
}
int merge(int u,int v) {
	if(!u||!v) return u|v;
	if(t[u].sze>=(t[u].sze+t[v].sze)*alpha&&t[v].sze>=(t[u].sze+t[v].sze)*alpha) return push_up(u,v);
	if(t[u].sze<=t[v].sze) {
		push_down(v);
		int l=t[v].lson,r=t[v].rson;
		if(t[r].sze>=(t[u].sze+t[v].sze)*alpha&&t[l].sze+t[u].sze>=(t[u].sze+t[v].sze)*alpha) return merge(merge(u,l),r);
		push_down(l);
		int ll=t[l].lson,rr=t[l].rson;
		return merge(merge(u,ll),merge(rr,r));
	}
	else {
		push_down(u);
		int l=t[u].lson,r=t[u].rson;
		if(t[l].sze>=(t[u].sze+t[v].sze)*alpha&&t[r].sze+t[v].sze>=(t[u].sze+t[v].sze)*alpha) return merge(l,merge(r,v));
		push_down(r);
		int ll=t[r].lson,rr=t[r].rson;
		return merge(merge(l,ll),merge(rr,v));
	}
}
void split(int u,int v,int &x,int &y) {
	if(!u) return x=y=0,void();
	if(!v) return x=0,y=u,void();
	if(v==t[u].sze) return x=u,y=0,void();
	push_down(u);
	if(v<=t[t[u].lson].sze) return split(t[u].lson,v,x,y),y=merge(y,t[u].rson),void();
	return split(t[u].rson,v-t[t[u].lson].sze,x,y),x=merge(t[u].lson,x),void();
}
int find_pos(int u,int v) {
	push_down(u);
	if(t[u].lson==0) return 1;
	if(t[t[u].lson].sum>=v) return find_pos(t[u].lson,v);
	return find_pos(t[u].rson,v-t[t[u].lson].sum)+t[t[u].lson].sze;
}
void del(int l,int r) {
	int A,B,C;
	split(rt,r,A,C),split(A,l-1,A,B);
	return rt=merge(A,C),void();
}
int nflp[50],flp[50];
void copy(int l,int r,int k,int op) {
	int A,B,C;
	split(rt,r,A,C),split(A,l-1,A,B);
	nflp[0]=B;
	int empt=0;
	int mx=log2(k)+1;
	if(op==0) {
		ffor(i,1,mx) nflp[i]=merge(nflp[i-1],nflp[i-1]);
		ffor(i,0,mx) if(k&(1<<i)) empt=merge(empt,nflp[i]);
		return rt=merge(merge(A,empt),C),void();
	}
	else {
		flp[0]=add_tag(B);
		ffor(i,1,mx) flp[i]=merge(flp[i-1],nflp[i-1]),nflp[i]=merge(nflp[i-1],flp[i-1]);
		int empt=0,cnt=0;
		roff(i,mx,0) if(k&(1<<i)) {
			if(cnt) empt=merge(empt,flp[i]);
			else empt=merge(empt,nflp[i]);
			cnt^=1;
		}
		return rt=merge(merge(A,empt),C),void();
	}
}
void build(int k,int l,int r) {
	tot=max(tot,k);
	int mid=l+r>>1;
	if(l==r) return t[k]={0,0,1,ori[l],0},void();
	build(k<<1,l,mid),build(k<<1|1,mid+1,r);	
	t[k]={k<<1,k<<1|1,t[k<<1].sze+t[k<<1|1].sze,t[k<<1].sum+t[k<<1|1].sum,0};
	return ;
}
string S;
void output(int rt) {
	if(t[rt].lson==0) return cout<<t[rt].sum,void();
	output(t[rt].lson),output(t[rt].rson);
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>S,S="&"+S;
	ffor(i,1,n) ori[i]=S[i]-'0';
	build(1,1,n),rt=1;
	cin>>q;
	ffor(i,1,q) {
		int op; cin>>op;
		if(op==1) {int l,r,k;cin>>l>>r>>k,copy(l,r,k,0);}
		if(op==2) {int l,r,k;cin>>l>>r>>k,copy(l,r,k,1);}
		if(op==3) {int l,r;cin>>l>>r,del(l,r);}
		if(op==4) {
			int pos; cin>>pos;
			if(pos>t[rt].sum) cout<<-1<<'\n'; else cout<<find_pos(rt,pos)<<'\n';	
		}
	}
	return 0;
}
```

第一次打 $\text{WBLT}$，借鉴了 Rainbow 的代码。
