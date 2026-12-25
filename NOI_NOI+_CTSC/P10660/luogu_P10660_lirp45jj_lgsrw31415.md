一道 LCT 和数论的好题，挺有意思的。

## 题目大意

给定一个线性同余方程组，每个未知数都由另一未知数线性表示，要求支持实时查询某个未知数的解，以及更改某一方程的信息。

## 分析

每一个未知数 $x_i$ 都至少能用另外一个未知数 $x_{p_i}$ 表示，因此我们让 $p_i$ 成为 $i$ 的父亲，把关于 $x_i$ 的方程的信息存在 $i$ 上，就能使得每一个节点都能用自己的父亲及祖先来表示。

由于用于表示每个未知数的方程有且仅有一个，所以每个节点都有且仅有一个父亲，于是我们构建出的就是一棵基环树森林，每个环上的节点都可以用自己表示自己，进而求出该节点对应未知数的值，这样树上每个节点对应的未知数都能被求出来。

至于修改方程的操作，其实就是树上连边、断边和修改节点信息的操作，连边和断边自然能想到用 LCT 来维护，只不过 LCT 维护的是森林，因此我们取基环树环上的一个节点作为根，并把这个节点多连出去的那条边存在这个节点里，就可以维护基环树的信息了。

## 实现

这道题的代码与一般的 LCT 有很大的不同，主要是因为每个节点的父亲是固定的，不能随意更改，导致一般 LCT 的 $\text{makeroot}$ 和 $\text{reverse}$ 等操作无法使用，一旦使用就会破坏树上的信息。

没有了 $\text{makeroot}$ 操作，$\text{link}$ 操作和 $\text{cut}$ 操作就不能正常实现，因此必须进行修改。

注意到一次操作只会改变一个节点的父亲，因此我们在 $\text{link}$ 时保证这个节点在树上是根就可以了，不过，既然无法使用 $\text{makeroot}$ 操作，我们如何保证一个节点是根呢？

实际上，这是必然的，设修改父亲的节点是 $u$ ，仔细分析，发现使用 $\text{link}$ 操作只有两种情况：

- 在建树时连边：由于每个节点有且只有一个父亲，此时将节点 $u$ 与父亲连边，说明它此时没有父亲，因此它就是树上的根。
- 在修改时连边，其实这种情况本质上和刚才那种是一致的，在连边时，我们一定保证了 $u$ 此时没有父亲，因此也容易证明 $u$ 是树上的根。

还有需要注意的是，在连边时可能形成环，因此我们需要判断连的两点 $u$，$v$ 是否连通，如果发现连通，就不连这条边，而是把它存在根节点 $u$ 里，并计算出 $v$ 的答案存在 $u$ 里。

**注意：是把 $v$ 的答案存在 $u$ 里！因为我们在 $\text{access}$ 操作时所建的实链储存的信息包含了根节点的表达式，因此计算出来的表达式是用 $v$ 来表示当前节点，而不是 $u$，因此储存 $v$ 的信息更方便计算答案。**

$\text{cut}$ 操作稍微简单些，我们将操作的节点旋转到辅助树的根，再断开与左儿子的联系就可以了，不过由于这可能会让环断开，因此我们要将根节点与它的父亲再 $\text{link}$ 一遍，以保证 LCT 维护的始终是棵树。

还需要注意的是，如果断边的这个点是根节点的话需要特判，因为我们断开根节点与父亲的边又连上，跟没断开一样。

~~我就是因为这个问题调了好久。~~

然后就是合并表达式的问题，这个其实挺简单的，推一下就得出来了。

假设合并的两个表达式是 $y \equiv k_1x+b_1$ 和 $y \equiv k_2x+b_2$，这个顺序是从父节点到子节点的，复合起来就是这样：

$ y \equiv k_1(k_2x+b_2)+b_1 \equiv (k_1k_2) \cdot x+(k_1b_2+b_1)$

在查询时，我们将该节点旋转到根，将根节点父亲的答案带入根节点父亲与该节点的表达式中就能计算该节点的答案了。

还有无解和多解的情况，容易发现，如果一个节点无解，那么整棵树上的节点都无解，多解也一样。

还有一些细节，具体见代码部分。

## 优化

当你信心满满地提交一份程序，你可能会震惊的发现你的测试点全都 TLE 了，就像这样：

[评测记录](https://www.luogu.com.cn/record/241177309)

主要是因为常数太大了，我们需要一点小小的优化：如果需要同时找到这个节点所在树的根和将这个节点旋转到辅助树的根，我们只需要执行一次 $\text{findroot}$ 操作就行了，因为 $\text{findroot}$ 操作内部就包含 $\text{access}$ 操作和 $\text{splay}$ 操作。

虽然这只是一个很小的优化，但很多操作累积起来就是一个很大的优化了，足够我们通过此题。

## 代码

```cpp
#include<bits/stdc++.h>
#define ls ch[0]
#define rs ch[1]
using namespace std;
const int N=3e4+5;
const int mod=1e4+7;
int inv[N],k;
//线性递推预计算逆元 
void init(){
	inv[1]=1;
	for(int i=2;i<mod;i++)
		inv[i]=(mod-mod/i)*inv[mod%i]%mod;
}
//表达式 
struct stu{
	int k,b;
	//将表达式复合 
	stu operator * (stu y)const{
		stu x;
		x.k=k*y.k%mod;
		x.b=(b*y.k%mod+y.b)%mod;
		return x;
	}
}a[N];
struct lct{
	struct node{
		int fa,ch[2];
		int faa;//根节点额外储存的父亲 
		int ans;//根节点父亲的答案 
		stu val,sum;//该节点的表达式与链上的复合表达式 
	}t[N];
	void init(int n,stu a[]){
		//初始化
		for(int i=1;i<=n;i++)
		{
			t[i].fa=t[i].ls=t[i].rs=0;
			t[i].val=t[i].sum=a[i];
		}
		t[0].fa=t[0].ls=t[0].rs=0;
		t[0].val=t[0].sum=(stu){1,0};
	}
	bool isroot(int u){return u!=t[t[u].fa].ls&&u!=t[t[u].fa].rs;}
	bool son(int u){return u==t[t[u].fa].rs;}
	void pushup(int u){
		//其实这里的顺序不重要，先复合后面再复合前面结果是一样的 
		t[u].sum=(t[t[u].ls].sum*t[u].val)*t[t[u].rs].sum;
	}
	void rotate(int u){
		int f=t[u].fa,g=t[f].fa;
		k=son(u);
		t[u].fa=g;
		if(!isroot(f))t[g].ch[son(f)]=u;
		t[f].ch[k]=t[u].ch[k^1];
		if(t[u].ch[k^1])t[t[u].ch[k^1]].fa=f;
		t[u].ch[k^1]=f;
		t[f].fa=u;
		pushup(f),pushup(u);
	}
	void splay(int u){
		while(!isroot(u)){
			int f=t[u].fa,g=t[f].fa;
			if(!isroot(f)){
				if(son(u)==son(f))rotate(f);
				else rotate(u);
			}
			rotate(u);
		}
	}
	void access(int u){
		for(int child=0;u;child=u,u=t[u].fa){
			splay(u);
			t[u].rs=child;
			pushup(u);
		}
	}
	int findroot(int x){
		access(x),splay(x);
		while(t[x].ls)x=t[x].ls;
		return x;
	}
	void link(int x,int y){
		if(findroot(x)==findroot(y)){//x和y已经连通 
			//这里原本要将y旋转到根，但刚才findroot了，就不需要了 
			t[x].faa=y;//虽然没有连边，但需要记录信息 
			if((1-t[y].sum.k+mod)%mod==0){//无解和多解的情况 
				if(t[y].sum.b)t[x].ans=-1;
				else t[x].ans=-2;
				return;
			}
			t[x].ans=t[y].sum.b*inv[(1-t[y].sum.k+mod)%mod]%mod;//计算根节点父亲的值 
			return;
		}
		access(x),splay(x);
		t[x].fa=y;//正常连边 
	}
	void cut(int x){
		int g=findroot(x);
		if(x==g){//是根节点就直接删掉 
			t[x].faa=0;
			t[x].ans=0;
			return;
		}
		t[x].ls=t[t[x].ls].fa=0;
		pushup(x);
		link(g,t[g].faa);//将根节点与父亲连上，防止树断开 
	}
	void update(int x,int y,stu d){
		t[x].val=d;
		pushup(x);
		cut(x);
		link(x,y);
	}
	int sum(int x){
		int g=findroot(x);
		if(t[g].ans<0)return t[g].ans;//无解和多解 
		return (t[g].ans*t[x].sum.k%mod+t[x].sum.b)%mod;//计算该节点的答案 
	}
}lct;
int n,m,p[N];
int x,y,b,c;
char opt;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	init();
	cin>>n;
	for(int i=1;i<=n;i++)
		cin>>a[i].k>>p[i]>>a[i].b;
	lct.init(n,a);
	for(int i=1;i<=n;i++)
		lct.link(i,p[i]);
	cin>>m;
	while(m--){
		cin>>opt;
		if(opt=='A'){
			cin>>x;
			cout<<lct.sum(x)<<"\n";
		}else{
			cin>>x>>b>>y>>c;
			lct.update(x,y,(stu){b,c});
		}
	}
    return 0;
}
```
