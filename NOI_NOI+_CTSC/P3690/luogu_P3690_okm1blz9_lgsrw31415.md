# 动态树 LCT （Link - Cut - Tree）(

## 一、什么是 LCT ？

题目要求我们在一片动态森林上实现以下操作：

- 询问链上点权异或和
- 连接两点
- 断开两点
- 修改点权

很显然，如果没有连边和断边操作，这道题就会变成树链剖分的模板题，而加上连边和断边操作，我们就无法使用树链剖分，只能用 LCT 维护。

相信你已经猜到了，LCT 就是专门用来解决动态结构的树上问题的，非常的神奇。

## 二、LCT 的原理

### 1. 建立辅助树

LCT 的原理很简单，简单概括就是 splay 树 + 树链剖分。
倘若在进行连边与断边操作时，我们直接在原树上修改，就会影响我们先前做的处理，导致我们很难统计链上的信息。

因此我们建立一棵辅助树，使得原树与辅助树能够相互转换，就能够通过改变辅助树来改变原树的形态。

那么这棵辅助树该怎么建呢？

实际上我们还是使用树链剖分，不过由于树的结构是变化的，所以提前剖好所有的链没有意义，因此这里的树链剖分既不是重链剖分，也不是长链剖分。

我们给出一棵树。

![](https://cdn.luogu.com.cn/upload/image_hosting/obcjbxvx.png)

对它进行剖分，我们把剖出的边（加粗的）称为实边，其余的称为轻边，其中多条实边可以构成实链。（**注意：实边不一定要覆盖整棵树，也可以整棵树没有一条实边，全都是轻边**）

![](https://cdn.luogu.com.cn/upload/image_hosting/sa4d1jkz.png)

在剖好链之后，我们将每条实链的节点按从上到下的顺序建一棵 splay 树，其中 splay 树的中序遍历就是原树实链上从上到下的顺序，比如原树上的 $1 - 2 - 4$ 这条实链，建好后就长这样。

![](https://cdn.luogu.com.cn/upload/image_hosting/jhbry594.png)

再比如 $6 - 9$ 这条链，建好后就长这样。

![](https://cdn.luogu.com.cn/upload/image_hosting/brymktrc.png)

但是，现在还有一个问题，原树上的轻边怎么办呢？很简单，直接挂上去就行了，就比如说 $1 - 2 - 4$ 这条实链中 $1$ 还有一条轻边连接 $3$，直接在辅助树上连接。

![](https://cdn.luogu.com.cn/upload/image_hosting/3xvzsw82.png)

不过，实际上辅助树不应该这么连，因为 $3$ 在他所在的 splay 树上有它自己的父亲（除非它在 splay 树上是根节点）因此，应该将 $1$ 与 $3$ 所在 splay 树上的根节点连边。

![](https://cdn.luogu.com.cn/upload/image_hosting/5xwve8ga.png)

通过这些方法，我们就能建出辅助树，容易发现，由辅助树的形态可以还原出原树的形态，因此我们接下来直接在辅助树上操作就可以了。

![](https://cdn.luogu.com.cn/upload/image_hosting/hzqjl5wl.png)

### 2. $\text{access}(x)$ 操作

$\text{access}(x)$ 操作是 LCT 的核心操作之一，它的作用是在原树上建一条以原树根节点为起点，以 $x$ 为终点的一条实链。（**注意：不改变原树的形态**）

举个例子：$\text{access}(9)$ 

首先，我们将 $9$ 旋转到它所在 splay 树的根，并断开与右儿子的联系。不过这里没有右儿子。

![](https://cdn.luogu.com.cn/upload/image_hosting/6uxgcjme.png)

其次，我们将 $9$ 现在的父节点 $3$ （也是它在原树上的父节点）旋转到它所在 splay 树的根并将右儿子替换为 $9$。

（**为什么是右儿子？ 因为 $9$ 在原树上比 $3$ 深度多 $1$，因此在 splay 树上的中序遍历顺序也应该比 $3$ 多 $1$，也就是成为 $3$ 的右儿子。**）

![](https://cdn.luogu.com.cn/upload/image_hosting/76xaty89.png)

然后我们再不断进行以上操作直到找到根节点，这样，我们就建出一条起点为原树根节点，终点为 $9$ 的一条实链了。

![](https://cdn.luogu.com.cn/upload/image_hosting/ba1ro39f.png)

### 3. $\text{reverse}(x)$ 操作

$\text{reverse}(x)$ 操作在原理和实现上都非常简单，它的作用是将以 $x$ 为根的一棵 splay 树内部的所有结点的左右儿子全部翻转。（**对应到原树上就是将一条实链从上到下全部翻转**）

实现很简单，在 $x$ 打个翻转的懒标记，后面执行其他操作时将标记下传就行了。

我们以初始辅助树，$\text{reverse}(2)$ 为例：

![](https://cdn.luogu.com.cn/upload/image_hosting/4je317mc.png)

### 4. $\text{makeroot}(x)$ 操作

$\text{makeroot}(x)$ 操作也是 LCT 的核心操作之一，它的作用是将一个节点在原树上翻转到根。

$\text{makeroot}(x)$ 的实现并不难，我们先进行 $\text{access}(x)$ 操作，建一条从根到 $x$ 的实链，再把 $x$ 在辅助树上旋转到根，最后进行 $\text{reverse}(x)$ 操作就可以了。（**原本根在链顶端，$x$ 在链底端，翻转之后 $x$ 在链顶端，原本的根在链底端，相当于把 $x$ 替换到根的位置**）

![](https://cdn.luogu.com.cn/upload/image_hosting/16jfxmi9.png)

对应到原树上就是这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/4kyha9xi.png)

### 5. $\text{split}(x,y)$ 操作

$\text{split}(x,y)$ 操作的功能和 $\text{access}(x)$ 操作类似，不过它的功能是在辅助树上建立起一条起点为 $x$，终点为 $y$ 的一条实链。

很容易想到，$\text{access}(x)$ 操作和 $\text{split}(x)$ 操作类似，因此可以借助 $\text{access}(x)$ 来实现 $\text{split}(x,y)$ 操作。

首先，我们进行 $\text{makeroot}(x)$ 操作，使原树的根变为 $x$，再进行一次 $\text{access}(y)$ 操作，由于此时原树的根为 $x$ 因此 $\text{access}(y)$ 操作相当于建立一条起点为 $x$，终点为 $y$ 的一条实链，最后执行 $\text{splay}(y)$，把 $y$ 旋转到这条实链的根，方便后续操作。

我们以 $\text{split}(9,5)$ 为例：

![](https://cdn.luogu.com.cn/upload/image_hosting/v3q8i7vp.png)

### 6. $\text{link}(x,y)$ 操作与 $\text{cut}(x,y)$ 操作

接下来，就到我们最关心的内容了，**连边操作与断边操作！！** 这也是 LCT 相比于普通树链剖分的优势。

$\text{link}(x,y)$ 意思就是将原树上的 $x$，$y$ 之间连一条边，实现这个操作一点儿也不复杂。

我们现在加入一个新节点 $10$，以 $\text{link}(9,10)$ 为例：

首先 $\text{makeroot}(9)$，将 $9$ 翻转到它所在的树的根，由于它此时为根节点，因此它现在的父亲为 $0$，于是我们令 $9$ 的父亲为 $10$，便不会改变树上维护的信息。

![](https://cdn.luogu.com.cn/upload/image_hosting/deqbpoki.png)

对应到原树上就是这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/24z4pg2n.png)

$\text{cut}(x,y)$ 的作用与 $\text{link}(x,y)$ 的作用相反，作用是将原树上 $x$，$y$ 之间的边断开，$\text{cut}(x,y)$ 的实现比 $\text{link}(x,y)$ 复杂一些，为了方便操作，我们在原树上建一条从 $x$ 到 $y$ 的实链，此时，$x$，$y$ 直接相连，因此，在这条实链对应的 splay 树上，$x$ 为 $y$ 的左儿子且 $x$ 没有右儿子。**（如果不是，则说明 $x$ 和 $y$ 在原树上没有连边，直接退出）**

如果 $x$，$y$ 在原树上有连边，则直接断开 $x$，$y$ 之间的联系，让 $x$ 成为他所在树上的根，并更新 $y$ 所记录的这条实链上的信息。

我们使用刚才 $\text{link}(9,10)$ 之后的树，以 $\text{cut}(9,10)$ 为例：

![](https://cdn.luogu.com.cn/upload/image_hosting/r0eqcthl.png)

对应到原树上就是这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/zxm6tcgp.png)

### 7. 信息维护

LCT 上的信息是在实链内维护的，一条实链对应的 splay 树上的根节点维护这条实链上的信息，这也导致了 LCT 的缺点：**只能处理链上的信息，而不能处理子树的信息。** 如果想要维护子树上的信息，就只能使用更高级的动态树 SATT（Self - Adjusting Top Tree）。

### 8. 其他函数

除了上述重要函数外，还有 $\text{findroot}(x)$ 等函数，在后面的程序实现中会介绍的。

## 三、时间复杂度

以下证明来源于[oi-wiki](https://oi-wiki.org/ds/lct/#%E6%97%B6%E9%97%B4%E5%A4%8D%E6%9D%82%E5%BA%A6)

因为 LCT 中所有操作皆以 $\text{access}$ 操作为基本操作，因此我们只需求出 $\text{access}$ 操作的平摊复杂度，就能得到 LCT 所有操作的平摊复杂度。

$\text{access}$ 操作的时间复杂度主要来源于 $\text{splay}$ 操作与虚实链转换。

1.$\text{splay}$ 操作

- 由 splay 树的时间复杂度 分析易知，$\text{splay}$ 操作的均摊时间复杂度为 $O(\log n)$

2.虚实链转换

参考树链剖分，定义两种虚边：

- 重虚边：$v$ 连向父亲的虚边，其中 $size(v)\ge \frac{1}{2} size(parent(v))$
- 轻虚边：$v$ 连向父亲的虚边，其中 $size(v)\le \frac{1}{2} size(parent(v))$

对于虚边的处理，可以使用势能分析，定义势能函数 $\Phi$ 为所有重虚边的数量，定义均摊成本 $c_i = t_i + \Delta \Phi_i$，其中 $𝑡_𝑖$ 为实际操作的成本，$\Delta \Phi_i$ 为势能的变化。

- 走过重虚边后，会将重虚边转换为实边，该操作会减少 1 的势能，因为它通过加强重要连接来优化树的结构。且由于其实际操作成本为 $𝑂(1)$，抵消了势能的增加，故不会增加均摊成本，所有的均摊成本集中在轻虚边的处理上。

- 每次 $\text{access}$ 操作最多遍历 $O(\log n)$ 条轻虚边，因此至多消耗 $O(\log n)$ 的实际操作成本，转化得到 $O(\log n)$ 条重虚边，即势能以 $O(\log n)$ 的代价增加。

由此，最终访问虚边的均摊复杂度为实际操作成本和势能变化的和，即 $O(\log n)$。

综上所述，LCT 中 $\text{access}$ 操作的时间复杂度是 $\text{splay}$ 操作和虚边访问的复杂度之和，因此最后的均摊复杂度为 $O(\log n)$。

## 四.程序实现

#### 1.结构体定义
```cpp
#include<bits/stdc++.h>
#define ls ch[0]
#define rs ch[1]
using namespace std;
struct stu{
	int fa,ch[2];
  //虚边中子节点指向父亲，但父节点不指向儿子
  //只有实边的父亲儿子才会互相记录
	int val,sum;
	int tag;//reserve操作的翻转标记
}t[N];
```

#### 2.$\text{isroot}$ 操作（查找某节点是否为该节点所在 splay 树的根）
```cpp
bool isroot(int u){return t[t[u].fa].ls!=u&&t[t[u].fa].rs!=u;}
//当此节点为splay树的根时，它的父亲不会记录它
```

#### 3.$\text{pushup}$ 操作（信息上传）
```cpp
void pushup(int u){
	t[u].sum=t[t[u].ls].sum^t[t[u].rs].sum^t[u].val;
}
```
#### 4.$\text{reserve}$ 操作（翻转左右子树）
```cpp
void reverse(int u){
	if(!u)return;
	swap(t[u].ls,t[u].rs);//翻转左右子树
	t[u].tag^=1;//打标记
}
```

#### 5.$\text{pushdown}$ 操作（标记下传）
```cpp
void pushdown(int u){
	if(t[u].tag){
		reverse(t[u].ls);
		reverse(t[u].rs);
		t[u].tag=0;
	}
}
```

#### 6.$\text{push}$ 操作（标记全部下传）
```cpp
void push(int u){
	if(!isroot(u))push(t[u].fa);
  //一定要先遍历父亲再下传，否则父亲标记残留可能导致信息下传错误
	pushdown(u);
}//为后续splay准备
```

#### 7.$\text{rotate}$ 操作
```cpp
void rotate(int u){
	int f=t[u].fa;
	int g=t[f].fa;
	int k=(u==t[f].rs);
	if(!isroot(f)){
		if(t[g].ls==f)t[g].ls=u;
		else t[g].rs=u;
	}
	t[u].fa=g;
	t[f].ch[k]=t[u].ch[k^1];
	if(t[u].ch[k^1])t[t[u].ch[k^1]].fa=f;
	t[u].ch[k^1]=f;
	t[f].fa=u;
	pushup(f),pushup(u);//更新链上信息
}
```

#### 8.$\text{splay}$ 操作
```cpp
void splay(int u){
	push(u);
	while(!isroot(u)){
		int f=t[u].fa,g=t[f].fa;
		if(!isroot(f)){
			if((t[f].ls==u)==(t[g].ls==f))rotate(f);
			else rotate(u);
		}
		rotate(u);
	}
	pushup(u);//更新链上信息
}
```

#### 9.$\text{access}$ 操作
```cpp
void access(int u) {
    for(int child=0;u;child=u,u=t[u].fa)//让原先的u成为儿子，建立实边
    {
        splay(u);//将当前节点u旋转到其所在辅助助树的根位置
        t[u].ch[1] = child;//将u的右孩子设为child
        pushup(u);//更新链上信息
    }
}
```

#### 10.$\text{makeroot}$ 操作
```cpp
void makeroot(int u){
	access(u),splay(u),reverse(u);
}
```

#### 11.$\text{split}$ 操作
```cpp
void split(int x,int y){
	makeroot(x);
	access(y);
	splay(y);
}
```

#### 12.$\text{link}$ 操作
```cpp
void link(int x,int y){
	makeroot(x),t[x].fa=y;
}//连边时一定要判断两点是否连通！否则会产生环。
```

#### 13.$\text{cut}$ 操作
```cpp
void cut(int x,int y){
	split(x,y);
	if(t[y].ch[0]!=x||t[x].ch[1])return;//x和y之间没有连边
	t[x].fa=t[y].ch[0]=0;
	pushup(y);
}
```

#### 14.$\text{findroot}$ 操作（查找节点所在树上的根）
```cpp
int findroot(int u){
	access(u),splay(u);//access(u)后链的顶端就是根
	while(t[u].ls)u=t[u].ls;
	return u;
}
```

#### 完整程序
```cpp
#include<bits/stdc++.h>
#define ls ch[0]
#define rs ch[1]
using namespace std;
const int N=1e5+5;
int n,m,opt,x,y;
struct node{
	int ch[2],fa;
	int val,sum;
	int size,tag;
}t[N];
bool isroot(int u){return t[t[u].fa].ls!=u&&t[t[u].fa].rs!=u;}
bool son(int u){return t[t[u].fa].rs==u;}
void pushup(int u){
	t[u].size=t[t[u].ls].size+t[t[u].rs].size+1;
	t[u].sum=t[t[u].ls].sum^t[t[u].rs].sum^t[u].val;
}
void reverse(int u){
	if(!u)return;
	swap(t[u].ls,t[u].rs);
	t[u].tag^=1;
}
void pushdown(int u){
	if(t[u].tag){
		t[u].tag=0;
		reverse(t[u].ls);
		reverse(t[u].rs);
	}
}
void push(int u){
	if(!isroot(u))push(t[u].fa);
	pushdown(u);
}
void rotate(int u){
	int f=t[u].fa;
	int g=t[f].fa;
	int k=son(u);
	t[u].fa=g;
	if(!isroot(f))t[g].ch[son(f)]=u;
	t[f].ch[k]=t[u].ch[k^1];
	if(t[u].ch[k^1])t[t[u].ch[k^1]].fa=f;
	t[u].ch[k^1]=f;
	t[f].fa=u;
	pushup(f),pushup(u);
}
void splay(int u){
	push(u);
	while(!isroot(u)){
		int f=t[u].fa,g=t[f].fa;
		if(!isroot(f)){
			if(son(u)==son(f))rotate(f);
			else rotate(u);
		}
		rotate(u);
	}
	pushup(u);
}
void access(int u){
	for(int child=0;u;child=u,u=t[u].fa)
	{
		splay(u);
		t[u].rs=child;
		pushup(u);
	}
}
void makeroot(int u){
	access(u),splay(u),reverse(u);
}
void spilt(int x,int y){
	makeroot(x),access(y),splay(y);
}
void link(int x,int y){
	makeroot(x);
	t[x].fa=y;
}
void cut(int x,int y){
	spilt(x,y);
	if(t[x].rs||t[y].ls!=x)return;
	t[x].fa=t[y].ls=0;
	pushup(y);
}
int findroot(int u){
	access(u),splay(u);
	while(t[u].ls)u=t[u].ls;
	return u;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%d",&t[i].val);
		t[i].sum=t[i].val;
		t[i].size=1;
	}
	while(m--){
		scanf("%d%d%d",&opt,&x,&y);
		if(opt==0){
			spilt(x,y);
			printf("%d\n",t[y].sum);
		}
		if(opt==1&&findroot(x)!=findroot(y))link(x,y);
		if(opt==2)cut(x,y);
		if(opt==3){
			splay(x);
			t[x].val=y;
			pushup(x);
		}
	}
	return 0;
}
```
