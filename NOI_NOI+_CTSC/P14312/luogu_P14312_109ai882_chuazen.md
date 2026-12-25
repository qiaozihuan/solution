# 0 序言
本来打算寒假学懂的，但被一些事情耽搁了。

虽说寒假抽空了解了一下 K-D Tree 的思路，但到 2 月 6 日 前一直是口胡。

也就是那天把 P4148 做掉了，才发现了数据结构的快乐。

后来没多久就搁置了，一直到 10 月 26 日，发现这种算法出了真正的模板题——

遂打之。

# 1 算法详解
## 1-0 引入
**什么是 K-D Tree？**

K-D Tree 的全称为 K-Dimension Tree，直接翻译过来就是“K维树”。

区别于学过的线段树平衡树等数据结构，它可以高效处理 $k$ 维空间信息。

虽然 K-D Tree 的题目不是很多，在竞赛中大多不以正解出现；

但它不失为一个绝妙的骗分方式，以其绝妙的时间复杂度优势。

一般来说，$k=2$ 或 $k=3$，是一个比较小的常数。

**相比其他数据结构好哪里？**

首先空间小，比多维线段树或树套树的空间小很多；

其次可以在线，可以面对强制在线而卡掉 cdq 算法；

通过建树优化、二进制分组等优化方式，我们可以将复杂度控制在：

插入（平均）$O(\log n)$；查询 $O(n^{1-\frac{1}{k}})$。

接下来，我们先以弱化版模板 [P4148 简单题](https://www.luogu.com.cn/problem/P4148) 为例，简要介绍一下 K-D Tree 的基本思想。

## 1-1 基本操作
### 1-1-0 定义
（建议结合后面代码实现食用）

用结构体 ```pts``` 储存 K-D Tree 节点上的信息，记为 ```p[N]```；

```p[N].d[K]``` 记录该点 $K$ 维坐标；

```p[N].v``` 记录该点值；

```p[N].l``` 记录左儿子序号，```p[N].r``` 记录右儿子序号；

```p[N].sum``` 记录该点为子树根时的区间和；

```p[N].Min[K]``` 记录该点为子树根时区间 $K$ 维中每一维的最小边界；

```p[N].Max[K]``` 记录该点为子树根时区间 $K$ 维中每一维的最大边界。

```b[N]``` 表示需重构节点的编号，也就是后文的临时数组；

```rt[logN]``` 表示二进制分组下的每个 K-D Tree 根节点的标号。

当然按题目要求还有一些辅助的变量，这里只解释一些：

```n``` 一开始储存的是题目说的 _棋盘大小_ ，但对于K-D Tree来说是没用的，所以后面就改为存储 **插入点的个数** ；

```cnt``` 用来辅助临时数组 ```b[N]``` 的；

```X[K]``` 是查询区间 $K$ 维中每一维的最小边界；

```Y[K]``` 是查询区间 $K$ 维中每一维的最大边界；
```cpp
int n;
int opt,X[2],Y[2],val,ans;
struct pts{
	int d[2],v;
	int sum;
	int l,r,Min[2],Max[2];
}p[N];
int rt[H],b[N],cnt;
```
### 1-1-1 建树

#### 1-1-1-0 口胡
- K-D Tree 要满足二叉搜索树的性质。

这样做有利于查询的时候减少时间复杂度，原理不再赘述。

~~（什么是二叉搜索树？建议回普及组重修）~~

>1. 若其左子树不为空，则左子树上所有节点的值都小于根节点的值。
>2. 若其右子树不为空，则右子树上所有节点的值都大于根节点的值。
>3. 左子树和右子树也必须是二叉搜索树。
>4. 通常不允许有键值相等的节点

当然这个值不是每个点的权值，而是 $K$ 维坐标的值。

但有个问题：我们只能比较其中一维的大小，多维的怎么办？

因此，在建树过程中：

- 我们选取 $K$ 维其中一维进行比较。

举个例子：

>有 $6$ 个点要建树，分别是：
>
>$A(2,3),B(4,7),C(5,4),D(7,2),E(9,6),F(8,1)$
>
>那么画在图上就是这样的：
>
>![](https://oi-wiki.org/ds/images/kdt1.jpg)
>
>按上面的要求，我们依次进行下面几步 (one possible version)：
>
>1. 选择 $D$ 点作为根节点；
>2. 选择 $x$ 维度分割，所以 $A,B,C$ 三点作为左子树，$E,F$ 两点作为右子树，递归；
>3. 对于 $D$ 的左子树，选择 $C$ 点作为根节点；
>4. 选择 $y$ 维度分割，$A$ 为左子树，$B$ 为右子树；
>5. 对于 $D$ 的右子树，选择 $E$ 作为根节点；
>6. 选择 $y$ 维度分割，$F$ 为左子树，右子树为空。
>
>所以最后建出来的树是这个样子：
>
>![](https://oi-wiki.org/ds/images/kdt2.jpg)

从具象到抽象，建树过程就是这样的：

>1. 若当前超长方体中只有一个点，返回这个点。
>2. 选择一个维度，将当前超长方体按照这个维度分成两个超长方体。
>3. 选择切割点：在选择的维度上选择一个点，这一维度上的值小于这个点的归入一个超长方体（左子树），其余的归入另一个超长方体（右子树）。
>4. 将选择的点作为这棵子树的根节点，递归对分出的两个超长方体构建左右子树，维护子树的信息。

不过这样的话复杂度无法保证，在极端数据下退化成链或者是一直选择同一个维度，都会导致退化。

因此，我们提出两条非常有用的改进：

- **_轮流选择_  $k$ 个维度**，以保证在任意连续 $k$ 层里每个维度都被切割到；

- **每次在维度上选择切割点时选择该维度上的 _中位数_**，这样可以保证每次分成的左右子树大小尽量相等。

上面那个例子也是按这样的优化方法建树的。

#### 1-1-1-1 代码实现

首先，我们将要建树的节点放在临时数组里。这个节点是用结构体下标做索引的。

```cpp
b[cnt=1]=n;
```

然后，我们开始调用建树函数```build(int l,int r,int type)```。

意思就是把临时数组中下标为 $1 \sim \text{cnt}$ 的节点建树；

```type``` 是划分维度，取值为 $0 \sim K-1$。

```cpp
rt[i]=build(1,cnt,0);
```

建树过程具体思路已经讲过了，这里再讲一下**选取中位数**的方法：

对于临时数组，我们不仅要选出中位数，而且要把这一维度上比它小的放左边，比它大的放右边。

用 sort 排序操作的话，$O(n \log n)$ 的时间复杂度我们接受不了。

以下代码借鉴了快速排序的思想，但只需递归含有第 $k$ 大数的部分。

在满足大小关系的同时，我们把时间控制在了 $O(n)$。

```cpp
int kth(int left,int right,int k){
	int val=a[left],l_cnt=0,r_cnt=0;
	ufor(i,left+1,right){
		if(a[i]<=val)l[++l_cnt]=a[i];
		else r[++r_cnt]=a[i];
	}
	ufor(i,1,l_cnt)a[i+left-1]=l[i];
	a[left+l_cnt]=val;
	ufor(i,1,r_cnt)a[i+left+l_cnt]=r[i];
	if(r_cnt+1==k)return val;
	else if(r_cnt+1>k)return kth(right-r_cnt+1,right,k);
	else return kth(left,left+l_cnt-1,k-r_cnt-1);
}
```
不过有个好消息，这段代码可以被 ```algorithm``` 库中一个函数代替。

~~（众所周知用库解决必然码量小常数小）~~

```cpp
nth_element(a+left,a+k,a+right+1,[](int x,int y){return x<y;});
```

一共四个部分，第一个部分是起始地址，第二个部分是要以这么大作为分界，第三个部分是终止地址的后一位，第四部分是排序方式（这里用 Lambda 表达式）。

一般来说排序方式就是 ```[](int x,int y){return x<y;}```，但我们需要对 $K$ 维轮流排序，所以要按 ```type``` 的变化修改。

接下来就可以递归了。结合一下题目意思，就可以畅快地写下这段代码：

```cpp
#define mid ((l+r)>>1)
inline int build(int l,int r,int type){
	nth_element(b+l,b+mid,b+r+1,
		[type](int x,int y){return p[x].d[type]<p[y].d[type];});
	int x=b[mid];
	if(l<mid)p[x].l=build(l,mid-1,type^1);
	if(mid<r)p[x].r=build(mid+1,r,type^1);
	update(x);
	return x;
}
```
递归回来的时候需要 update。按题目意思，分别在 $K$ 维上维护 ```Min[],Max[]``` 以及该区间和 ```sum``` 即可。

```cpp
inline void update(int x){
	p[x].sum=p[p[x].l].sum+p[p[x].r].sum+p[x].v;
	ufor(i,0,1){
		p[x].Min[i]=p[x].d[i];
		p[x].Max[i]=p[x].d[i];
		if(p[x].l!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].l].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].l].Max[i]);
		}
		if(p[x].r!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].r].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].r].Max[i]);
		}
	}
}
```
#### 1-1-1-2 复杂度说明
找中位数的时间为 $O(n)$；

递归深度严格 $O(\log n)$。

因此 K-D Tree 建树的时间复杂度是 $O(n \log n)$。
### 1-1-2 插入
#### 1-1-2-0 口胡
插入不是个难事，就模仿二叉堆一点一点更新；

但问题是怎么维护它的平衡。

由于它要维护 $K$ 维上的信息，不便用 fhq 或 splay 等方式维护平衡。

因此我们引入一种优化方法：**二进制分组**

核心理念是建立若干棵 $2$ 的非负整数幂（即 $1,2,4,8,\cdots$）大小的 K-D Tree。

这些树的大小之和就是目前插入所有点的数量。类似于 $2$ 进制加法，一旦进位就拍扁重构。

为了简便，这里定义编号为 $i$ 的平衡树就是大小为 $2^i$ 的 K-D Tree。

那么接下来继续举例子：

>依次插入以下 $6$ 个点：
>
>$A(2,3),B(4,7),C(5,4),D(7,2),E(9,6),F(8,1)$
>
>>```p[1]``` 保存点 $A$；
>>
>>将点 $A$ 存入临时数组 ```b[1]```；
>>
>>查看 ```rt[0]``` 是否有树；
>>
>>```rt[0]``` 没有树，所以把 ```b``` 建树后插入 ```rt[0]```。
>
>>```p[2]``` 保存点 $B$；
>>
>>将点 $B$ 存入临时数组 ```b[1]```；
>>
>>查看 ```rt[0]``` 是否有树；
>>
>>```rt[0]``` 有树，所以把 ```rt[0]``` 上的树拍扁后将树上的 $1$ 个节点存入临时数组 ```b[2]```；
>>
>>查看 ```rt[1]``` 是否有树；
>>
>>```rt[1]``` 没有树，所以把 ```b``` 建树后插入 ```rt[1]```。
>
>>```p[3]``` 保存点 $C$；
>>
>>将点 $C$ 存入临时数组 ```b[1]```；
>>
>>查看 ```rt[0]``` 是否有树；
>>
>>```rt[0]``` 没有树，所以把 ```b``` 建树后插入 ```rt[0]```。
>
>>```p[4]``` 保存点 $D$；
>>
>>将点 $D$ 存入临时数组 ```b[1]```；
>>
>>查看 ```rt[0]``` 是否有树；
>>
>>```rt[0]``` 有树，所以把 ```rt[0]``` 上的树拍扁后将树上的 $1$ 个节点存入临时数组 ```b[2]```；
>>
>>查看 ```rt[1]``` 是否有树；
>>
>>```rt[1]``` 有树，所以把 ```rt[1]``` 上的树拍扁后将树上的 $2$ 个节点存入临时数组 ```b[3],b[4]```；
>>
>>查看 ```rt[2]``` 是否有树；
>>
>>```rt[2]``` 没有树，所以把 ```b``` 建树后插入 ```rt[2]```。
>
>>后略……其实可以发现二进制的影子。

从具象到抽象，插入过程就是这样：

>新增一棵大小为 $1$ 的 K-D Tree，然后不断将相同大小的树合并（直接拍扁重构）。实现的时候可以只重构一次。

#### 1-1-2-1 代码实现
思路根上面差不多，那我们跟着代码顺一遍。

先把新加入的点保存到 `p`，并加入到临时数组 `b`。

```cpp
p[++n].d[0]=X;
p[n].d[1]=Y;
p[n].v=val;
b[cnt=1]=n;
```
其次，我们从 $0$ 到 $\log n-1$ 遍历；

要么拍扁重构（有树），要么建树插入（无树）。

```cpp
ufor(i,0,H-1){
	if(rt[i]==0){
		rt[i]=build(1,cnt,0);
		break;
	}
	else append(rt[i]);
}
```

具体地，拍扁重构就是从这棵树的根节点开始，一个一个保存进临时数组。

由于再次建树时原有的数据会被覆盖，所以不用再清空整棵树。

但我们要注意的就是把拍扁的树从 `rt` 数组中删掉。

```cpp
inline void append(int &x){
	if(x==0)return;
	b[++cnt]=x;
	append(p[x].l);
	append(p[x].r);
	x=0;
}
```
#### 1-1-2-2 复杂度说明
因为重构自带 $O(\log n)$，

所以插入 $n$ 个点是均摊 $O(n\log^2 n)$ 的。

### 1-1-3 查询
每个题目查询的代码都不太一样，具体要看题目求什么。

但思路都差不多，即 **用分类讨论起到减少递归深度的作用**。
#### 1-1-3-0 口胡+代码实现
因为我们有 $\log n$ 棵树，所以我们对每一棵树都要查询。

```cpp
ans=0;
ufor(i,0,H-1)ans+=query(rt[i]);
write(ans),puts("");
```
对于每一棵树，把它分类成四种情况：

第零种，若该树为空，则直接略过；

```cpp
if(x==0)return 0;
```

第一种，该子树中的所有值都符合题意了，即完全在范围内，则返回维护过的权值和；

```cpp
flag=true;
ufor(i,0,1)if(!(X[i]<=p[x].Min[i]&&p[x].Max[i]<=Y[i]))flag=false;
if(flag)return p[x].sum;
```

第二种，该子树内有至少一维的信息完全没有在题意之下，即与查询范围完全不交，则返回 $0$；

```cpp
flag=false;
ufor(i,0,1)if(p[x].Max[i]<X[i]||p[x].Min[i]>Y[i])flag=true;
if(flag)return 0;
```

若以上两种都不是，那就先看该子树的根节点是否符合，再依次递归它的左右子树。即二叉搜索树递归条件。

```cpp
flag=true;
ufor(i,0,1)if(!(X[i]<=p[x].d[i]&&p[x].d[i]<=Y[i]))flag=false;
if(flag)ans+=p[x].v;
ans+=query(p[x].l)+query(p[x].r);
return ans;
```
#### 1-1-3-1 复杂度证明
- 首先我们来看一棵树上查询的时间复杂度：

设一个子树 $T$，它的大小为 $n$，存储的维度为 $k$；

由于建树的时候我们以中位数为根，分割的维度在 $1 \sim k$ 中循环；

所以递归深度在原来基础上加了 $k$ 后，我们得到了 $2^k$ 个相似于原有子树的子树 $T'$，其大小为 $\frac{n}{2^k}$。

注意到 $T$ 到每一个 $T'$ 都在 $k$ 维上各进行了一次划分；

而去掉完全包含和完全不包含的子树后，我们可以确定只有 $2^{k-1}$ 个子树会继续递归。

可以写出递归式 $T(n)=2^{k-1}T \left( \frac{n}{2^k} \right)+O(1)$

化简一下就得到了 $T(n)=O \left(n^{1-\frac{1}{k}} \right)$

- 接下来看二进制分组下的时间复杂度：

对于 $i$ 号树，大小为 $2^i$ 或 $0$，每一棵树就是 $O \left((2^i)^{1-\frac{1}{k}} \right)$ 或 $O(0)$。

所以总时间复杂度为 $O \left(\sum \limits_{i \ge 0}( \frac{n}{2^i})^{1-\frac{1}{k}} \right)=O \left(n^{1-\frac{1}{k}} \right)$。

也就是 $\log n$ 棵树均摊 $O \left(n^{1-\frac{1}{k}} \right)$。
### 1-1-4 AC 代码
::::success[**[AC 记录](https://www.luogu.com.cn/record/201647888)**]
```cpp
#include<bits/stdc++.h>
namespace chuazen{
	#define max(x,y) (x>y?x:y)
	#define min(x,y) (x<y?x:y)
	#define ufor(i,x,y) for(int i=x;i<=y;i++)
	#define dfor(i,x,y) for(int i=x;i>=y;i--)
	#define N 200005
	#define H 18
	char out[100];
	inline int read(){
		int x=0,f=1;
		char c=getchar();
		while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
		while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
		return f*x;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		int top=0;
		do{out[++top]=x%10+'0';x/=10;}while(x);
		while(top)putchar(out[top--]);
	}
}
using namespace std;
using namespace chuazen;
int n;
int opt,X[2],Y[2],val,ans;
struct pts{
	int d[2],v;
	int sum;
	int l,r,Min[2],Max[2];
}p[N];
int rt[H],b[N],cnt;
inline void update(int x){
	p[x].sum=p[p[x].l].sum+p[p[x].r].sum+p[x].v;
	ufor(i,0,1){
		p[x].Min[i]=p[x].d[i];
		p[x].Max[i]=p[x].d[i];
		if(p[x].l!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].l].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].l].Max[i]);
		}
		if(p[x].r!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].r].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].r].Max[i]);
		}
	}
}
#define mid ((l+r)>>1)
inline int build(int l,int r,int type){
	nth_element(b+l,b+mid,b+r+1,
		[type](int x,int y){return p[x].d[type]<p[y].d[type];});
	int x=b[mid];
	if(l<mid)p[x].l=build(l,mid-1,type^1);
	if(mid<r)p[x].r=build(mid+1,r,type^1);
	update(x);
	return x;
}
inline void append(int &x){
	if(x==0)return;
	b[++cnt]=x;
	append(p[x].l);
	append(p[x].r);
	x=0;
}
inline int query(int x){
	if(x==0)return 0;
	bool flag;int ans=0;//
	flag=true;
	ufor(i,0,1)if(!(X[i]<=p[x].Min[i]&&p[x].Max[i]<=Y[i]))flag=false;
	if(flag)return p[x].sum;//
	flag=false;
	ufor(i,0,1)if(p[x].Max[i]<X[i]||p[x].Min[i]>Y[i])flag=true;
	if(flag)return 0;//
	flag=true;
	ufor(i,0,1)if(!(X[i]<=p[x].d[i]&&p[x].d[i]<=Y[i]))flag=false;
	if(flag)ans+=p[x].v;
	ans+=query(p[x].l)+query(p[x].r);
	return ans;
}
signed main(){
	n=read();
	n=0;
	while(1){
		opt=read();
		if(opt==1){
			X[1]=read(),Y[1]=read(),val=read();
			X[1]^=ans,Y[1]^=ans,val^=ans;
			p[++n].d[0]=X[1],p[n].d[1]=Y[1],p[n].v=val;
			b[cnt=1]=n;
			ufor(i,0,H-1){
				if(rt[i]==0){
					rt[i]=build(1,cnt,0);
					break;
				}
				else append(rt[i]);
			}
		}
		else if(opt==2){
			X[0]=read(),X[1]=read(),Y[0]=read(),Y[1]=read();
			X[0]^=ans,X[1]^=ans,Y[0]^=ans,Y[1]^=ans;
			ans=0;
			ufor(i,0,H-1)ans+=query(rt[i]);
			write(ans),puts("");
		}
		else break;
	}
	return 0;
}
```
::::

## 1-2 进阶操作

~~之所以有这块纯粹是因为 [P14312 【模板】K-D Tree](https://www.luogu.com.cn/problem/P14312) 要用……~~

K-D Tree 不仅要支持 _单点插入_ 和 _区间查询_，有时候也要支持 _区间修改_。

~~话说我为什么没做到过区间修改的 K-D Tree……~~

联想到其他数据结构（啊没错就是线段树），区间修改通常有个 $\text{lazy\_tag}$ 来保证时间复杂度。

读到这里的 OIer 们可以先尝试自己打一下，毕竟思路是显然的，难点在于一些细节。

### 1-2-0 重新定义

首先这道题的输入和 P4148 有所不同，我们用 `dim` 作为维度数，`T` 作为操作次数；

其次，看到题目中维度数为 $2$ 或 $3$，所以结构体中所有和维度有关的数组大小至少为 $3$；

再次，既然要用 $\text{lazy\_tag}$ 优化，那么结构体里面必有懒标记 ```p[N].lzy```；

最后（这需要结合区间修改辅助理解）需要保存 **该子树内节点个数** ```qtt```(quantity)，用来更新整个区间的 ```sum``` 以达到 ```lzy``` 不下传的目的。

```cpp
#define D 3
int k,T,n;
int opt,X[D],Y[D],val,ans;
struct pts{
	int d[D],v;
	int sum,lzy,qtt;
	int l,r,Min[D],Max[D];
}p[N];
```

### 1-2-1 重新建树

这部分其实没有大的更改，建树返回时 update 函数更新 `qtt` 即可。

还有就是要注意维护 $K$ 个维度而不是两个……

```cpp
#define mid ((l+r)>>1)
int rt[H],b[N],cnt;
inline void update(int x){
	p[x].sum=p[p[x].l].sum+p[p[x].r].sum+p[x].v;
	p[x].qtt=p[p[x].l].qtt+p[p[x].r].qtt+1;//attention
	ufor(i,0,k-1){//k-Dimension
		p[x].Min[i]=p[x].d[i];
		p[x].Max[i]=p[x].d[i];
		if(p[x].l!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].l].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].l].Max[i]);
		}
		if(p[x].r!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].r].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].r].Max[i]);
		}
	}
}
inline int build(int l,int r,int type){
	nth_element(b+l,b+mid,b+r+1,
		[type](int x,int y){return p[x].d[type]<p[y].d[type];});
	int x=b[mid];
	if(l<mid)p[x].l=build(l,mid-1,(type+1)%k);
	if(mid<r)p[x].r=build(mid+1,r,(type+1)%k);//k-Dimension
	update(x);
	return x;
}
```

### 1-2-2 重新插入

读入的时候需要用 for 循环读入 $K$ 维坐标，别忘了取模；

在把原有的树拍扁（即 append 函数）时要把懒标记传递完毕，并且把 `qtt` 全部归为 `1`，防止重构树的时候造成数据污染。

那么这里也介绍一下懒标记传递 pushdown 函数：

```cpp
inline void pushdown(int x)
```

所有带懒标记的数据结构，懒标记永远是当前节点传递给子节点，并更新子节点的相关变量。

而与子节点有关的无非就 ```sum,v,lzy``` 三个变量。

更新 `sum` 时，由于其记录的是全子树的和，所以一次更新应该乘上节点个数；

更新 `v` 和 `lzy` 时，直接从当前 `lzy` 加上即可；

最后别忘了当前 `lzy` 归零。

```cpp
inline void pushdown(int x){
	if(!p[x].lzy)return;
	if(p[x].l){
		p[p[x].l].sum+=p[x].lzy*p[p[x].l].qtt;
		p[p[x].l].lzy+=p[x].lzy;
		p[p[x].l].v+=p[x].lzy;
	}
	if(p[x].r){
		p[p[x].r].sum+=p[x].lzy*p[p[x].r].qtt;
		p[p[x].r].lzy+=p[x].lzy;
		p[p[x].r].v+=p[x].lzy;
	}
	p[x].lzy=0;
}
```

所以拍扁过程中必须要把 `lzy` 传递完毕。

### 1-2-3 重新查询

查询的思路还是没有改变，分四类之后返回相应的值。

别忘了查询之前需要 pushdown。

（原先代码虽然思路清晰但看着有点乱，所以这里改了一下码风，配有注释）

```cpp
inline int query(int x){
	if(x==0)return 0;//该树为空
	pushdown(x);
	bool flag1=true,flag2=false,flag3=true;int ans=0;
	ufor(i,0,k-1){
		if(X[i]>p[x].Min[i]||p[x].Max[i]>Y[i])flag1=false;//子树中所有值符合题意
		if(Y[i]<p[x].Min[i]||p[x].Max[i]<X[i])flag2=true;//与查询范围完全不交
		if(X[i]>p[x].d[i]||p[x].d[i]>Y[i])flag3=false;//该子树根节点不符合
	}
	if(flag1)return p[x].sum;
	if(flag2)return 0;
	if(flag3)ans+=p[x].v;
	ans+=query(p[x].l)+query(p[x].r);
	return ans;
}
```

### 1-2-4 区间修改

有了前面的铺垫，这里应该也比较好写。

为了保证时间复杂度，还是分四类进行讨论。

pushdown 之后，分别更新 `sum,v,lzy` 即可。别忘了 update。

```cpp
inline void modify(int x){
 	if(x==0)return;//该树为空
	pushdown(x);
	bool flag1=true,flag2=false,flag3=true;
	ufor(i,0,k-1){
		if(X[i]>p[x].Min[i]||p[x].Max[i]>Y[i])flag1=false;//子树中所有值符合题意
		if(Y[i]<p[x].Min[i]||p[x].Max[i]<X[i])flag2=true;//与查询范围完全不交
		if(X[i]>p[x].d[i]||p[x].d[i]>Y[i])flag3=false;//该子树根节点不符合
	}
	if(flag1){
		p[x].sum+=val*p[x].qtt;
		p[x].lzy+=val;
		p[x].v+=val;
		return;
	}
	if(flag2)return;
	if(flag3)p[x].v+=val;
	modify(p[x].l),modify(p[x].r);
	p[x].sum=p[p[x].l].sum+p[p[x].r].sum+p[x].v;
}
```
### 1-2-5 AC 代码

::::success[[AC 记录](https://www.luogu.com.cn/record/243426125)]
别忘了要按照题目要求输入
```cpp
#include<bits/stdc++.h>
namespace chuazen{
	#define int unsigned long long
	#define max(x,y) (x>y?x:y)
	#define min(x,y) (x<y?x:y)
	#define ufor(i,x,y) for(int i=x;i<=y;i++)
	#define dfor(i,x,y) for(int i=x;i>=y;i--)
	#define getchar() ((p1==p2)&&(p2=(p1=in)+fread(in,1,1<<21,stdin),p1==p2)?EOF:*p1++)
	#define N 200005
	#define H 18
	#define D 3
	char *p1,*p2,in[1<<21],out[100];
	inline int read(){
		int x=0;char c;
		do{c=getchar();}while(c<'0'||c>'9');
		while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
		return x;
	}
	inline void write(int x){
		int top=0;
		do{out[++top]=x%10+'0';x/=10;}while(x);
		while(top)putchar(out[top--]);
	}
}
using namespace std;
using namespace chuazen;
int k,T,n;
int opt,X[D],Y[D],val,ans;
struct pts{
	int d[D],v;
	int sum,lzy,qtt;
	int l,r,Min[D],Max[D];
}p[N];
#define mid ((l+r)>>1)
int rt[H],b[N],cnt;
inline void pushdown(int x){
	if(!p[x].lzy)return;
	if(p[x].l){
		p[p[x].l].sum+=p[x].lzy*p[p[x].l].qtt;
		p[p[x].l].lzy+=p[x].lzy;
		p[p[x].l].v+=p[x].lzy;
	}
	if(p[x].r){
		p[p[x].r].sum+=p[x].lzy*p[p[x].r].qtt;
		p[p[x].r].lzy+=p[x].lzy;
		p[p[x].r].v+=p[x].lzy;
	}
	p[x].lzy=0;
}
inline void update(int x){
	p[x].sum=p[p[x].l].sum+p[p[x].r].sum+p[x].v;
	p[x].qtt=p[p[x].l].qtt+p[p[x].r].qtt+1;
	ufor(i,0,k-1){
		p[x].Min[i]=p[x].d[i];
		p[x].Max[i]=p[x].d[i];
		if(p[x].l!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].l].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].l].Max[i]);
		}
		if(p[x].r!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].r].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].r].Max[i]);
		}
	}
}
inline int build(int l,int r,int type){
	nth_element(b+l,b+mid,b+r+1,
		[type](int x,int y){return p[x].d[type]<p[y].d[type];});
	int x=b[mid];
	if(l<mid)p[x].l=build(l,mid-1,(type+1)%k);
	if(mid<r)p[x].r=build(mid+1,r,(type+1)%k);
	update(x);
	return x;
}
inline void append(int &x){
	if(x==0)return;
	p[x].qtt=1;
	pushdown(x);
	b[++cnt]=x;
	append(p[x].l);
	append(p[x].r);
	x=0;
}
inline void modify(int x){
 	if(x==0)return;//该树为空
	pushdown(x);
	bool flag1=true,flag2=false,flag3=true;
	ufor(i,0,k-1){
		if(X[i]>p[x].Min[i]||p[x].Max[i]>Y[i])flag1=false;//子树中所有值符合题意
		if(Y[i]<p[x].Min[i]||p[x].Max[i]<X[i])flag2=true;//与查询范围完全不交
		if(X[i]>p[x].d[i]||p[x].d[i]>Y[i])flag3=false;//该子树根节点不符合
	}
	if(flag1){
		p[x].sum+=val*p[x].qtt;
		p[x].lzy+=val;
		p[x].v+=val;
		return;
	}
	if(flag2)return;
	if(flag3)p[x].v+=val;
	modify(p[x].l),modify(p[x].r);
	p[x].sum=p[p[x].l].sum+p[p[x].r].sum+p[x].v;
}
inline int query(int x){
	if(x==0)return 0;//该树为空
	pushdown(x);
	bool flag1=true,flag2=false,flag3=true;int ans=0;
	ufor(i,0,k-1){
		if(X[i]>p[x].Min[i]||p[x].Max[i]>Y[i])flag1=false;//子树中所有值符合题意
		if(Y[i]<p[x].Min[i]||p[x].Max[i]<X[i])flag2=true;//与查询范围完全不交
		if(X[i]>p[x].d[i]||p[x].d[i]>Y[i])flag3=false;//该子树根节点不符合
	}
	if(flag1)return p[x].sum;
	if(flag2)return 0;
	if(flag3)ans+=p[x].v;
	ans+=query(p[x].l)+query(p[x].r);
	return ans;
}
signed main(){
	k=read(),T=read();
	while(T--){
		opt=read();
		if(opt==1){
			n++;
			ufor(i,0,k-1)p[n].d[i]=read()^ans;
			p[n].v=read()^ans;
			b[cnt=1]=n;
			ufor(i,0,H-1){
				if(rt[i]==0){
					rt[i]=build(1,cnt,0);
					break;
				}
				else append(rt[i]);
			}
		}
		else if(opt==2){
			ufor(i,0,k-1)X[i]=read()^ans;
			ufor(i,0,k-1)Y[i]=read()^ans;
			val=read()^ans;
			ufor(i,0,H-1)modify(rt[i]);
		}
		else{
			ufor(i,0,k-1)X[i]=read()^ans;
			ufor(i,0,k-1)Y[i]=read()^ans;
			ans=0;
			ufor(i,0,H-1)ans+=query(rt[i]);
			write(ans),puts("");
		}
	}
	return 0;
}
```
::::

## 1-3 注意事项

（嗯大概就是笔者写挂了好多次所以尝试总结一下吧）

每个变量的含义必须清晰而且变量名最好不要有重叠部分。不然非常有可能写成另外一个变量。

在修改、判断的时候要分四类讨论，而判断条件很容易写错，尤其是“所有符合”和“完全不交”要在 $K$ 个维度上全部判断。如果逻辑不断取反有困难，建议用最普通的展开。

对于 $\text{lazy\_tag}$ 不熟练的选手 ~~建议先打一些毒瘤题~~ 在传递操作的时候要格外注意，比如 `sum` 要乘以 `qtt`，`sum` 返回时要更新之类的，建议自己写对拍 ~~（因为样例太水了）~~。

~~嗯别问我为什么错误列举地这么具体~~

# 2 例题讲解
## 2-0 一些申明
正如前面所说，K-D Tree 算是一种暴力数据结构。

它的时间复杂度虽然比暴力好了不少，但相比于 CDQ 分治、树套数等算法还是比较劣的。

如若不是题目强制要求，这种算法大抵是用来骗分的；
但有一些时限比较宽，使用 K-D Tree 也并非是坏事 ~~（数据结构党狂喜）~~

但是，K-D Tree 单次查询的时间复杂度最坏会降到 $O(n)$ (according to OI-wiki)。所以还得辅之以必要的剪枝。

## 2-1 [P4390 [BalkanOI 2007] Mokia 摩基亚](https://www.luogu.com.cn/problem/P4390)
**题目大意**

相较于 [P4148](https://www.luogu.com.cn/problem/P4148)，不能说十分相似，只能说一模一样：

要支持实时插入和区域查询操作。

**解题思路**

这题甚至更简单，因为不用强制在线。

用 CDQ 分治也能做，用 K-D Tree 要记得二进制分组优化。

::::success[**[AC记录](https://www.luogu.com.cn/record/202809657)**]

```cpp
#include<bits/stdc++.h>
namespace chuazen{
	#define max(x,y) (x>y?x:y)
	#define min(x,y) (x<y?x:y)
	#define ufor(i,x,y) for(int i=x;i<=y;i++)
	#define dfor(i,x,y) for(int i=x;i>=y;i--)
	#define N 200005
	#define H 18
	char out[100];
	inline int read(){
		int x=0,f=1;
		char c=getchar();
		while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
		while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
		return f*x;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		int top=0;
		do{out[++top]=x%10+'0';x/=10;}while(x);
		while(top)putchar(out[top--]);
	}
}
using namespace std;
using namespace chuazen;
int n;
int opt,X[2],Y[2],val,ans;
struct pts{
	int d[2],v;
	int sum;
	int l,r,Min[2],Max[2];
}p[N];
int rt[H],b[N],cnt;
inline void update(int x){
	p[x].sum=p[p[x].l].sum+p[p[x].r].sum+p[x].v;
	ufor(i,0,1){
		p[x].Min[i]=p[x].d[i];
		p[x].Max[i]=p[x].d[i];
		if(p[x].l!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].l].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].l].Max[i]);
		}
		if(p[x].r!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].r].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].r].Max[i]);
		}
	}
}
#define mid ((l+r)>>1)
inline int build(int l,int r,int type){
	nth_element(b+l,b+mid,b+r+1,
		[type](int x,int y){return p[x].d[type]<p[y].d[type];});
	int x=b[mid];
	if(l<mid)p[x].l=build(l,mid-1,type^1);
	if(mid<r)p[x].r=build(mid+1,r,type^1);
	update(x);
	return x;
}
inline void append(int &x){
	if(x==0)return;
	b[++cnt]=x;
	append(p[x].l);
	append(p[x].r);
	x=0;
}
inline int query(int x){
	if(x==0)return 0;
	bool flag;int ans=0;//
	flag=true;
	ufor(i,0,1)if(!(X[i]<=p[x].Min[i]&&p[x].Max[i]<=Y[i]))flag=false;
	if(flag)return p[x].sum;//
	flag=false;
	ufor(i,0,1)if(p[x].Max[i]<X[i]||p[x].Min[i]>Y[i])flag=true;
	if(flag)return 0;//
	flag=true;
	ufor(i,0,1)if(!(X[i]<=p[x].d[i]&&p[x].d[i]<=Y[i]))flag=false;
	if(flag)ans+=p[x].v;
	ans+=query(p[x].l)+query(p[x].r);
	return ans;
}
signed main(){
	while(1){
		opt=read();
		if(opt==0)n=read(),n=0;
		else if(opt==1){
			X[1]=read(),Y[1]=read(),val=read();
			p[++n].d[0]=X[1],p[n].d[1]=Y[1],p[n].v=val;
			b[cnt=1]=n;
			ufor(i,0,H-1){
				if(rt[i]==0){
					rt[i]=build(1,cnt,0);
					break;
				}
				else append(rt[i]);
			}
		}
		else if(opt==2){
			X[0]=read(),X[1]=read(),Y[0]=read(),Y[1]=read();
			ans=0;
			ufor(i,0,H-1)ans+=query(rt[i]);
			write(ans),puts("");
		}
		else break;
	}
	return 0;
}
```

::::

## 2-2 [P4475 巧克力王国](https://www.luogu.com.cn/problem/P4475)
**题目大意**

给出 $n$ 个二元组 $(x_i,y_i)$ ，它们各自的权值是 $h_i$ ；

现有 $m$ 个查询，每次给出 $(a,b,c)$ ，求所有符合 $ax+by<c$ 的二元组权值之和 $\sum h$ 。

**解题思路**

其实这道题比板子还要板子：

题目要求先读入后查询，所以不用插入操作，也就不需要二进制重构了；

查找也只用算出二维平面内 $ax+by$ 与 $c$ 的关系，分类三类讨论再递归就好了。

::::warning[注意！]{open}

这道题是 K-D Tree 中为数不多的要开 ```long long``` 的题。

这道题要开 ```long long``` 是因为 $-10^9 \le a_i,b_i,x_i,y_i \le 10^9$ 而我们要算 $ax+by$；

一般题不开 ```long long``` 是因为数据范围在 $2 \times 10^5$ 左右，容易超时（```long long``` 比 ```int``` 慢，常数大）。

~~[不开 long long ](https://www.luogu.com.cn/record/203812314)见祖宗！~~
::::

::::success[**[AC记录](https://www.luogu.com.cn/record/203812428)**]

这里只提供与上题不太一样的 `query` 函数。
```cpp
inline bool calc(int x,int y){return x*a+y*b<c;}
inline int query(int x){
	if(x==0)return 0;
	int temp=calc(p[x].Min[0],p[x].Min[1])+calc(p[x].Min[0],p[x].Max[1])+calc(p[x].Max[0],p[x].Min[1])+calc(p[x].Max[0],p[x].Max[1]);
	if(temp==4)return p[x].sum;
	if(temp==0)return 0;
	int ans=0;
	if(p[x].d[0]*a+p[x].d[1]*b<c)ans+=p[x].v;
	ans+=query(p[x].l)+query(p[x].r);
	return ans;
}
```
~~看似一坨，实则一坨~~

就是看当前点划分出的 $4$ 个平面是否符合题意：

- 要么都符合，直接返回整个区间的权值；
- 要么都不符合，直接返回 $0$；
- 要么部分符合，先判断当前节点是否符合，然后递归左右节点。
::::

## 2-3 [P1429 平面最近点对（加强版）](https://www.luogu.com.cn/problem/P1429)

暴力枚举每个点的显然是不行的，需要剪枝。

**剪枝思路：**

1. 查询点到子树内所有点的最近距离大于等于目前答案 $\text{ans}$，则不搜；
2. 建树时，计算当前区间内点的均值和方差，选择方差较大的维度作为划分维度。

::::success[**[AC记录](https://www.luogu.com.cn/record/202099076)**]
```cpp
#include<bits/stdc++.h>
namespace chuazen{
	#define int long long
	#define max(x,y) (x>y?x:y)
	#define min(x,y) (x<y?x:y)
	#define ufor(i,x,y) for(int i=x;i<=y;i++)
	#define dfor(i,x,y) for(int i=x;i>=y;i--)
	#define N 200005
	#define H 18
	char out[100];
	inline int read(){
		int x=0,f=1;
		char c=getchar();
		while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
		while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
		return f*x;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		int top=0;
		do{out[++top]=x%10+'0';x/=10;}while(x);
		while(top)putchar(out[top--]);
	}
}
using namespace std;
using namespace chuazen;
int n;
double ans=2e18;
struct pts{
	int d[2],type;
	int sum;
	int l,r,Min[2],Max[2];
}p[N];
inline double dis(int x,int y){return (p[x].d[1]-p[y].d[1])*(p[x].d[1]-p[y].d[1])+(p[x].d[0]-p[y].d[0])*(p[x].d[0]-p[y].d[0]);}
inline double f(int x,int y){
	double res=0;
	if(p[x].d[0]<p[y].Min[0])res+=(p[x].d[0]-p[y].Min[0])*(p[x].d[0]-p[y].Min[0]);
	if(p[x].d[0]>p[y].Max[0])res+=(p[x].d[0]-p[y].Max[0])*(p[x].d[0]-p[y].Max[0]);
	if(p[x].d[1]<p[y].Min[1])res+=(p[x].d[1]-p[y].Min[1])*(p[x].d[1]-p[y].Min[1]);
	if(p[x].d[1]>p[y].Max[1])res+=(p[x].d[1]-p[y].Max[1])*(p[x].d[1]-p[y].Max[1]);
	return res;
}
inline void update(int x){
	ufor(i,0,1){
		p[x].Min[i]=p[x].d[i];
		p[x].Max[i]=p[x].d[i];
		if(p[x].l!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].l].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].l].Max[i]);
		}
		if(p[x].r!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].r].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].r].Max[i]);
		}
	}
}
#define mid ((l+r)>>1)
#define len (double)(r-l+1)
inline int build(int l,int r){
	if(l>r)return 0;
	if(l==r){update(l);return l;}//特判
	double avx=0,avy=0,vax=0,vay=0;int type;
	ufor(i,l,r)avx+=p[i].d[0],avy+=p[i].d[1];
	avx/=len,avy/=len;
	ufor(i,l,r)vax+=(p[i].d[0]-avx)*(p[i].d[0]-avx),vay+=(p[i].d[1]-avy)*(p[i].d[1]-avy);
	type=(vax>=vay)?0:1;//方差决定划分方式
	nth_element(p+l,p+mid,p+r+1,
		[type](pts x,pts y){return x.d[type]<y.d[type];});
	p[mid].type=type;
	if(l<mid)p[mid].l=build(l,mid-1);
	if(mid<r)p[mid].r=build(mid+1,r);
	update(mid);
	return mid;
}
inline void query(int l,int r,int x){
	if(l>r)return;
	if(mid!=x)ans=min(ans,dis(x,mid));
	if(l==r)return;//特判
	double disl=f(x,p[mid].l),disr=f(x,p[mid].r);
	if(disl<ans&&disr<ans){
		if(disl<disr){
			query(l,mid-1,x);
			if(disr<ans)query(mid+1,r,x);
		}
		else{
			query(mid+1,r,x);
			if(disl<ans)query(l,mid-1,x);
		}
	}//先查距离更短的
	else if(disl<ans)query(l,mid-1,x);
	else if(disr<ans)query(mid+1,r,x);//不查距离比答案长的
}
signed main(){
	n=read();
	ufor(i,1,n)p[i].d[0]=read(),p[i].d[1]=read();
	build(1,n);
	ufor(i,1,n)query(1,n,i);
	printf("%.4f",sqrt(ans));
	return 0;
}
```
::::
## 2-4 [P7883 平面最近点对（加强加强版）](https://www.luogu.com.cn/problem/P7883)
上一题的代码改一下数组长度和输出就好了；

因为该代码的时间复杂度是 $O(n \log n)$，比题目要求的 $O(n \log^2 n)$ 要优。

::::success[**[AC记录](https://www.luogu.com.cn/record/202099296)**]
```cpp
#include<bits/stdc++.h>
namespace chuazen{
	#define int long long
	#define max(x,y) (x>y?x:y)
	#define min(x,y) (x<y?x:y)
	#define ufor(i,x,y) for(int i=x;i<=y;i++)
	#define dfor(i,x,y) for(int i=x;i>=y;i--)
	#define N 200005
	#define H 18
	char out[100];
	inline int read(){
		int x=0,f=1;
		char c=getchar();
		while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
		while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
		return f*x;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		int top=0;
		do{out[++top]=x%10+'0';x/=10;}while(x);
		while(top)putchar(out[top--]);
	}
}
using namespace std;
using namespace chuazen;
int n;
double ans=2e18;
struct pts{
	int d[2],type;
	int sum;
	int l,r,Min[2],Max[2];
}p[N];
inline double dis(int x,int y){return (p[x].d[1]-p[y].d[1])*(p[x].d[1]-p[y].d[1])+(p[x].d[0]-p[y].d[0])*(p[x].d[0]-p[y].d[0]);}
inline double f(int x,int y){
	double res=0;
	if(p[x].d[0]<p[y].Min[0])res+=(p[x].d[0]-p[y].Min[0])*(p[x].d[0]-p[y].Min[0]);
	if(p[x].d[0]>p[y].Max[0])res+=(p[x].d[0]-p[y].Max[0])*(p[x].d[0]-p[y].Max[0]);
	if(p[x].d[1]<p[y].Min[1])res+=(p[x].d[1]-p[y].Min[1])*(p[x].d[1]-p[y].Min[1]);
	if(p[x].d[1]>p[y].Max[1])res+=(p[x].d[1]-p[y].Max[1])*(p[x].d[1]-p[y].Max[1]);
	return res;
}
inline void update(int x){
	ufor(i,0,1){
		p[x].Min[i]=p[x].d[i];
		p[x].Max[i]=p[x].d[i];
		if(p[x].l!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].l].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].l].Max[i]);
		}
		if(p[x].r!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].r].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].r].Max[i]);
		}
	}
}
#define mid ((l+r)>>1)
#define len (double)(r-l+1)
inline int build(int l,int r){
	if(l>r)return 0;
	if(l==r){update(l);return l;}//特判
	double avx=0,avy=0,vax=0,vay=0;int type;
	ufor(i,l,r)avx+=p[i].d[0],avy+=p[i].d[1];
	avx/=len,avy/=len;
	ufor(i,l,r)vax+=(p[i].d[0]-avx)*(p[i].d[0]-avx),vay+=(p[i].d[1]-avy)*(p[i].d[1]-avy);
	type=(vax>=vay)?0:1;//方差决定划分方式
	nth_element(p+l,p+mid,p+r+1,
		[type](pts x,pts y){return x.d[type]<y.d[type];});
	p[mid].type=type;
	if(l<mid)p[mid].l=build(l,mid-1);
	if(mid<r)p[mid].r=build(mid+1,r);
	update(mid);
	return mid;
}
inline void query(int l,int r,int x){
	if(l>r)return;
	if(mid!=x)ans=min(ans,dis(x,mid));
	if(l==r)return;//特判
	double disl=f(x,p[mid].l),disr=f(x,p[mid].r);
	if(disl<ans&&disr<ans){
		if(disl<disr){
			query(l,mid-1,x);
			if(disr<ans)query(mid+1,r,x);
		}
		else{
			query(mid+1,r,x);
			if(disl<ans)query(l,mid-1,x);
		}
	}//先查距离更短的
	else if(disl<ans)query(l,mid-1,x);
	else if(disr<ans)query(mid+1,r,x);//不查距离比答案长的
}
signed main(){
	n=read();
	ufor(i,1,n)p[i].d[0]=read(),p[i].d[1]=read();
	build(1,n);
	ufor(i,1,n)query(1,n,i);
	printf("%.0f",ans);
	return 0;
}
```
::::
## 2-5 [#2043.「CQOI2016」K 远点对](https://loj.ac/p/2043)/[P4357 [CQOI2016] K 远点对](https://www.luogu.com.cn/problem/P4357)
和前两题类似，采用差不多的剪枝办法。

需要提醒的是：

1. 我们用一个大小为 $k$ 的小根堆维护答案；
2. 由于点对是无序的，所以对于输入的 $k$ 要乘以二以去重。

::::success[**[AC记录](https://loj.ac/s/2261763)**]

~~下面代码洛谷过不了，被 #13 Hack 了~~

~~（所以我用了个 `clock()` 水过去了）（逃）~~
```cpp
#include<bits/stdc++.h>
namespace chuazen{
	#define int long long
	#define max(x,y) (x>y?x:y)
	#define min(x,y) (x<y?x:y)
	#define ufor(i,x,y) for(int i=x;i<=y;i++)
	#define dfor(i,x,y) for(int i=x;i>=y;i--)
	#define N 100005
	char out[100];
	inline int read(){
		int x=0,f=1;
		char c=getchar();
		while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
		while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
		return f*x;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		int top=0;
		do{out[++top]=x%10+'0';x/=10;}while(x);
		while(top)putchar(out[top--]);
	}
}
using namespace std;
using namespace chuazen;
int n,k;
priority_queue<int,vector<int>,greater<int> > ans;
struct pts{
	int d[2],type;
	int sum;
	int l,r,Min[2],Max[2];
}p[N];
inline int dis(int x,int y){return (p[x].d[1]-p[y].d[1])*(p[x].d[1]-p[y].d[1])+(p[x].d[0]-p[y].d[0])*(p[x].d[0]-p[y].d[0]);}
inline int f(int x,int y){
	int res=0;
	res+=max((p[x].d[0]-p[y].Max[0])*(p[x].d[0]-p[y].Max[0]),(p[x].d[0]-p[y].Min[0])*(p[x].d[0]-p[y].Min[0]));
	res+=max((p[x].d[1]-p[y].Min[1])*(p[x].d[1]-p[y].Min[1]),(p[x].d[1]-p[y].Max[1])*(p[x].d[1]-p[y].Max[1]));
	return res;
}
inline void update(int x){
	ufor(i,0,1){
		p[x].Min[i]=p[x].d[i];
		p[x].Max[i]=p[x].d[i];
		if(p[x].l!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].l].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].l].Max[i]);
		}
		if(p[x].r!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].r].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].r].Max[i]);
		}
	}
}
#define mid ((l+r)>>1)
#define len (double)(r-l+1)
inline int build(int l,int r){
	if(l>r)return 0;
	if(l==r){update(l);return l;}//特判
	double avx=0,avy=0,vax=0,vay=0;int type;
	ufor(i,l,r)avx+=p[i].d[0],avy+=p[i].d[1];
	avx/=len,avy/=len;
	ufor(i,l,r)vax+=(p[i].d[0]-avx)*(p[i].d[0]-avx),vay+=(p[i].d[1]-avy)*(p[i].d[1]-avy);
	type=(vax>=vay)?0:1;//方差决定划分方式
	nth_element(p+l,p+mid,p+r+1,
		[type](pts x,pts y){return x.d[type]<y.d[type];});
	p[mid].type=type;
	if(l<mid)p[mid].l=build(l,mid-1);
	if(mid<r)p[mid].r=build(mid+1,r);
	update(mid);
	return mid;
}
inline void query(int l,int r,int x){
	if(l>r)return;
	int temp=dis(x,mid);
	if(temp>ans.top())ans.pop(),ans.push(temp);
	if(l==r)return;//特判
	int disl=f(x,p[mid].l),disr=f(x,p[mid].r);
	if(disl>ans.top()&&disr>ans.top()){
		if(disl>disr){
			query(l,mid-1,x);
			if(disr>ans.top())query(mid+1,r,x);
		}
		else{
			query(mid+1,r,x);
			if(disl>ans.top())query(l,mid-1,x);
		}
	}//先查距离更长的
	else if(disl>ans.top())query(l,mid-1,x);
	else if(disr>ans.top())query(mid+1,r,x);//不查距离比前k个短的
}
signed main(){
	n=read();k=read();k<<=1;
	ufor(i,1,k)ans.push(0);
	ufor(i,1,n)p[i].d[0]=read(),p[i].d[1]=read();
	build(1,n);
	ufor(i,1,n)query(1,n,i);
	write(ans.top());
	return 0;
}
```
::::

## 2-6 [P2479 [SDOI2010] 捉迷藏](https://www.luogu.com.cn/problem/P2479)
**题目大意**

求出一个点上最短点对和最长点对之差。

数学语言就是：求 $\min \limits _{1 \le i \le n} \left( \max \limits _{1 \le j \le n,j \ne i}dis(i,j)-\min \limits _{1 \le j \le n.j \ne i}dis(i,j) \right)$，其中 $dis(i,j)=|x_i-x_j|+|y_i-y_j|$

**解题思路**

写两个查询函数，一个搜最大值，一个搜最小值。

结合前面两道题的代码就好。

::::success[**[AC记录](https://www.luogu.com.cn/record/202228356)**]
```cpp
#include<bits/stdc++.h>
namespace chuazen{
	#define int long long
	#define max(x,y) (x>y?x:y)
	#define min(x,y) (x<y?x:y)
	#define ufor(i,x,y) for(int i=x;i<=y;i++)
	#define dfor(i,x,y) for(int i=x;i>=y;i--)
	#define N 100005
	char out[100];
	inline int read(){
		int x=0,f=1;
		char c=getchar();
		while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
		while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
		return f*x;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		int top=0;
		do{out[++top]=x%10+'0';x/=10;}while(x);
		while(top)putchar(out[top--]);
	}
}
using namespace std;
using namespace chuazen;
int n;
int maxx,minn,ans=1e18+5;
struct pts{
	int d[2],type;
	int sum;
	int l,r,Min[2],Max[2];
}p[N];
inline int dis(int x,int y){return abs(p[x].d[1]-p[y].d[1])+abs(p[x].d[0]-p[y].d[0]);}
inline int f1(int x,int y){
	int res=0;
	if(p[x].d[0]<p[y].Min[0])res+=p[y].Min[0]-p[x].d[0];
	if(p[x].d[0]>p[y].Max[0])res+=p[x].d[0]-p[y].Max[0];
	if(p[x].d[1]<p[y].Min[1])res+=p[y].Min[1]-p[x].d[1];
	if(p[x].d[1]>p[y].Max[1])res+=p[x].d[1]-p[y].Max[1];
	return res;
}
inline int f2(int x,int y){
	int res=0;
	res+=max(abs(p[x].d[0]-p[y].Max[0]),abs(p[x].d[0]-p[y].Min[0]));
	res+=max(abs(p[x].d[1]-p[y].Min[1]),abs(p[x].d[1]-p[y].Max[1]));
	return res;
}
inline void update(int x){
	ufor(i,0,1){
		p[x].Min[i]=p[x].d[i];
		p[x].Max[i]=p[x].d[i];
		if(p[x].l!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].l].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].l].Max[i]);
		}
		if(p[x].r!=0){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].r].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].r].Max[i]);
		}
	}
}
#define mid ((l+r)>>1)
#define len (double)(r-l+1)
inline int build(int l,int r){
	if(l>r)return 0;
	if(l==r){update(l);return l;}//特判
	double avx=0,avy=0,vax=0,vay=0;int type;
	ufor(i,l,r)avx+=p[i].d[0],avy+=p[i].d[1];
	avx/=len,avy/=len;
	ufor(i,l,r)vax+=(p[i].d[0]-avx)*(p[i].d[0]-avx),vay+=(p[i].d[1]-avy)*(p[i].d[1]-avy);
	type=(vax>=vay)?0:1;//方差决定划分方式
	nth_element(p+l,p+mid,p+r+1,
		[type](pts x,pts y){return x.d[type]<y.d[type];});
	p[mid].type=type;
	if(l<mid)p[mid].l=build(l,mid-1);
	if(mid<r)p[mid].r=build(mid+1,r);
	update(mid);
	return mid;
}
inline void query1(int l,int r,int x){
	if(l>r)return;
	if(x!=mid)minn=min(minn,dis(x,mid));
	if(l==r)return;//特判
	int disl=f1(x,p[mid].l),disr=f1(x,p[mid].r);
	if(disl<minn&&disr<minn){
		if(disl<disr){
			query1(l,mid-1,x);
			if(disr<minn)query1(mid+1,r,x);
		}
		else{
			query1(mid+1,r,x);
			if(disl<minn)query1(l,mid-1,x);
		}
	}
	else if(disl<minn)query1(l,mid-1,x);
	else if(disr<minn)query1(mid+1,r,x);
}
inline void query2(int l,int r,int x){
	if(l>r)return;
	maxx=max(maxx,dis(x,mid));
	if(l==r)return;//特判
	int disl=f2(x,p[mid].l),disr=f2(x,p[mid].r);
	if(disl>maxx&&disr>maxx){
		if(disl>disr){
			query2(l,mid-1,x);
			if(disr>maxx)query2(mid+1,r,x);
		}
		else{
			query2(mid+1,r,x);
			if(disl>maxx)query2(l,mid-1,x);
		}
	}
	else if(disl>maxx)query2(l,mid-1,x);
	else if(disr>maxx)query2(mid+1,r,x);
}
signed main(){
	n=read();
	ufor(i,1,n)p[i].d[0]=read(),p[i].d[1]=read();
	build(1,n);
	ufor(i,1,n){
		minn=1e18;query1(1,n,i);
		maxx=-1;query2(1,n,i);
		ans=min(ans,maxx-minn);
	}
	write(ans);
	return 0;
}
```
::::

## 2-7 [P4169 [Violet] 天使玩偶/SJY摆棋子](https://www.luogu.com.cn/problem/P4169)
**题目大意**

要支持两种操作：

1. 插入一个点；
2. 搜索离一个点最近点的曼哈顿距离。

~~思路显然:-)~~

用二进制重构（模板题）插入和查询方法，并用前几题的剪枝优化。

::::warning[一些事项……]{open}
K-D Tree节点大小应该设为 $6 \times 10^5$ 。。。
::::

::::success[**[AC记录](https://www.luogu.com.cn/record/202299704)**]
```cpp
#include<bits/stdc++.h>
namespace chuazen{
	#define int long long
	#define max(x,y) (x>y?x:y)
	#define min(x,y) (x<y?x:y)
	#define ufor(i,x,y) for(int i=x;i<=y;i++)
	#define dfor(i,x,y) for(int i=x;i>=y;i--)
	#define N 600005
	#define H 20
	char out[100];
	inline int read(){
		int x=0,f=1;
		char c=getchar();
		while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
		while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
		return f*x;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		int top=0;
		do{out[++top]=x%10+'0';x/=10;}while(x);
		while(top)putchar(out[top--]);
	}
}
using namespace std;
using namespace chuazen;
int n,m,minn;
struct pts{
	int d[2],type;
	int l,r,Min[2],Max[2];
}p[N];
int all,b[N],cnt,rt[H];
inline int sq(int x){return x*x;}
#define mid ((l+r)>>1)
#define len (double)(r-l+1)
inline void update(int x){
	ufor(i,0,1){
		p[x].Max[i]=p[x].d[i];
		p[x].Min[i]=p[x].d[i];
		if(p[x].l){
			p[x].Max[i]=max(p[x].Max[i],p[p[x].l].Max[i]);
			p[x].Min[i]=min(p[x].Min[i],p[p[x].l].Min[i]);
		}
		if(p[x].r){
			p[x].Max[i]=max(p[x].Max[i],p[p[x].r].Max[i]);
			p[x].Min[i]=min(p[x].Min[i],p[p[x].r].Min[i]);
		}
	}
}
inline int build(int l,int r){
	if(r<l)return 0;
	if(l==r){update(b[l]);return b[l];}
	double av[2]={0,0},va[2]={0,0};
	ufor(i,l,r)ufor(j,0,1)av[j]+=p[b[i]].d[j];
	ufor(j,0,1)av[j]/=len;
	ufor(i,l,r)ufor(j,0,1)va[j]+=sq(p[b[i]].d[j]-av[j]);
	int type=(va[0]>va[1])?0:1;
	nth_element(b+l,b+mid,b+r+1,[type](int x,int y){return p[x].d[type]<p[y].d[type];});
	p[b[mid]].type=type;
	if(l<mid)p[b[mid]].l=build(l,mid-1);
	if(mid<r)p[b[mid]].r=build(mid+1,r);
	update(b[mid]);
	return b[mid];
}
inline void append(int &x){
	if(x==0)return;
	b[++cnt]=x;
	append(p[x].l);
	append(p[x].r);
	x=0;
}
inline void add(int x,int y){
	p[++all].d[0]=x,p[all].d[1]=y;
	b[cnt=1]=all;
	ufor(i,0,H-1){
		if(rt[i]==0){
			rt[i]=build(1,cnt);
			break;
		}
		else append(rt[i]);
	}
}
inline int dis(int x,int y,int t){return abs(p[t].d[0]-x)+abs(p[t].d[1]-y);}
inline int f(int x,int y,int t){
	int res=0;
	if(x<p[t].Min[0])res+=p[t].Min[0]-x;
	if(x>p[t].Max[0])res+=x-p[t].Max[0];
	if(y<p[t].Min[1])res+=p[t].Min[1]-y;
	if(y>p[t].Max[1])res+=y-p[t].Max[1];
	return res;
}
inline void query(int x,int y,int t){
	if(t==0)return;
	minn=min(minn,dis(x,y,t));
	int disl=f(x,y,p[t].l),disr=f(x,y,p[t].r);
	if(disl<minn&&disr<minn){
		if(disl<disr){
			query(x,y,p[t].l);
			if(disr<minn)query(x,y,p[t].r);
		}
		else{
			query(x,y,p[t].r);
			if(disl<minn)query(x,y,p[t].l);
		}
	}
	else if(disl<minn)query(x,y,p[t].l);
	else if(disr<minn)query(x,y,p[t].r);
}
inline int ask(int x,int y){
	int ans=1e18;
	ufor(i,0,H-1){
		minn=1e18;
		query(x,y,rt[i]);
		ans=min(ans,minn);
	}
	return ans;
}
signed main(){
	n=read(),m=read();
	int opt,x,y;
	while(n--)x=read(),y=read(),add(x,y);
	while(m--){
		opt=read(),x=read(),y=read();
		if(opt==1)add(x,y);
		else write(ask(x,y)),puts("");
	}
	return 0;
}
```
::::
## 2-8 [P2093 [国家集训队] JZPFAR](https://www.luogu.com.cn/problem/P2093)
先建树，后查询离一个点第 $k$ 远的点。

与 2-5 所述类似。

::::warning[注]{open}
用```nth_element```的时候会打乱原有顺序……[就像这样](https://www.luogu.com.cn/record/202666129)

所以记得记录一下原有序号，用于排序。
::::

::::success[**[AC记录](https://www.luogu.com.cn/record/202681607)**]
```cpp
#include<bits/stdc++.h>
namespace chuazen{
	#define int long long
	#define max(x,y) (x>y?x:y)
	#define min(x,y) (x<y?x:y)
	#define ufor(i,x,y) for(int i=x;i<=y;i++)
	#define dfor(i,x,y) for(int i=x;i>=y;i--)
	#define N 100005
	char out[100];
	inline int read(){
		int x=0,f=1;
		char c=getchar();
		while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
		while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
		return f*x;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		int top=0;
		do{out[++top]=x%10+'0';x/=10;}while(x);
		while(top)putchar(out[top--]);
	}
}
using namespace std;
using namespace chuazen;
int n,m,k,rt;
struct pts{
	int d[2],id;
	int l,r,Min[2],Max[2];
}p[N];
struct save{
	int ans;
	int id;
	inline const friend bool operator > (save x,save y){
		if(x.ans!=y.ans)return x.ans>y.ans;
		return x.id<y.id;
	}
	inline const friend bool operator < (save x,save y){
		if(x.ans!=y.ans)return x.ans<y.ans;
		return x.id>y.id;
	}
};
priority_queue<save,vector<save>,greater<save> > q;
inline int sq(int x){return x*x;}
#define mid ((l+r)>>1)
#define len (double)(r-l+1)
inline void update(int x){
	ufor(i,0,1){
		p[x].Max[i]=p[x].d[i];
		p[x].Min[i]=p[x].d[i];
		if(p[x].l){
			p[x].Max[i]=max(p[x].Max[i],p[p[x].l].Max[i]);
			p[x].Min[i]=min(p[x].Min[i],p[p[x].l].Min[i]);
		}
		if(p[x].r){
			p[x].Max[i]=max(p[x].Max[i],p[p[x].r].Max[i]);
			p[x].Min[i]=min(p[x].Min[i],p[p[x].r].Min[i]);
		}
	}
}
inline int build(int l,int r){
	if(r<l)return 0;
	if(l==r){update(l);return l;}
	double av[2]={0,0},va[2]={0,0};
	ufor(i,l,r)ufor(j,0,1)av[j]+=p[i].d[j];
	ufor(j,0,1)av[j]/=len;
	ufor(i,l,r)ufor(j,0,1)va[j]+=sq(p[i].d[j]-av[j]);
	int type=(va[0]>va[1])?0:1;
	nth_element(p+l,p+mid,p+r+1,[type](pts x,pts y){return x.d[type]<y.d[type];});
	if(l<mid)p[mid].l=build(l,mid-1);
	if(mid<r)p[mid].r=build(mid+1,r);
	update(mid);
	return mid;
}
inline int dis(int x,int y,int t){return sq(p[t].d[0]-x)+sq(p[t].d[1]-y);}
inline int f(int x,int y,int t){
	int res=0;
	res+=max(sq(p[t].Min[0]-x),sq(p[t].Max[0]-x));
	res+=max(sq(p[t].Min[1]-y),sq(p[t].Max[1]-y));
	return res;
}
inline void query(int x,int y,int t){
	if(t==0)return;
	int temp=dis(x,y,t);
	save p0={temp,p[t].id};
	if(p0>q.top())q.pop(),q.push(p0);
	save p1={f(x,y,p[t].l),p[p[t].l].id},p2={f(x,y,p[t].r),p[p[t].r].id};
	if(p1>q.top()&&p2>q.top()){
		if(p1>p2){
			query(x,y,p[t].l);
			if(p2>q.top())query(x,y,p[t].r);
		}
		else{
			query(x,y,p[t].r);
			if(p1>q.top())query(x,y,p[t].l);
		}
	}
	else if(p1>q.top())query(x,y,p[t].l);
	else if(p2>q.top())query(x,y,p[t].r);
}
inline int ask(int x,int y){
	while(!q.empty())q.pop();
	ufor(i,1,k)q.push({-1,0});
	query(x,y,rt);
	return q.top().id;
}
signed main(){
	n=read();
	ufor(i,1,n)p[i].d[0]=read(),p[i].d[1]=read(),p[i].id=i;
	rt=build(1,n);
	m=read();int x,y;
	while(m--){
		x=read(),y=read(),k=read();
		write(ask(x,y)),puts("");
	}
	return 0;
}
```
::::

## 2-9 [P3810 【模板】三维偏序（陌上花开）](https://www.luogu.com.cn/problem/P3810)

**题目大意**

给出 $n$ 个三元组 $(a_i,b_i,c_i)$ ；

对于每一个 $i \in [1,n]$ ，求 $a_i \ge a_j,b_i \ge b_j,c_i \ge c_j,i \neq j$ 的数量 $ans_i$ ；

输出每一个 $ans_i \in [1,n]$ 时满足题意的 $i$ 的数量。

**解题思路**

思路来源于[这篇博客](https://www.luogu.com.cn/article/x3rur1yz)

由于这道题时间有限，所以不能直接用 3-D Tree 去做，时间 $O(n^{\frac{5}{3}})$ 会 TLE。

而我们发现三维偏序和出入顺序无关，所以先按第一维排序，接下来只用做 2-D Tree 的插入和搜索就好了。

具体地，把第一维排好序，然后把第一维相同的三元组一股脑插进 K-D Tree 里面，再依次查询新插入的点，最后统计答案。

时间约为 $O(n^{\frac{3}{2}})$ ，但常数有点大（二进制分组自带 $\log$），要[卡卡常](https://www.luogu.com.cn/record/list?user=821073&pid=P3810&page=1)。

~~（也不知道谁这么好心第一遍把题解复制上去了）~~

::::success[**[AC记录](https://www.luogu.com.cn/record/204353190)**]

#8 $999ms!!!$

```cpp
#include<bits/stdc++.h>
namespace chuazen{
	#define int unsigned int
	#define max(x,y) (x>y?x:y)
	#define min(x,y) (x<y?x:y)
	#define ufor(i,x,y) for(register int i=x;i<=y;i++)
	#define dfor(i,x,y) for(register int i=x;i>=y;i--)
	#define N 200005
	#define H 20
	#define getchar() ((p1==p2)&&(p2=(p1=in)+fread(in,1,1<<21,stdin),p1==p2)?EOF:*p1++)
	char *p1,*p2,in[1<<21],out[100];
	inline int read(){
		int x=0,f=1;
		char c=getchar();
		while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
		while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
		return f*x;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		int top=0;
		do{out[++top]=x%10+'0';x/=10;}while(x);
		while(top)putchar(out[top--]);
	}
}
using namespace std;
using namespace chuazen;
int n,k;
int ans[N];
struct pts{
	int d0,d[2],sum;
	int l,r;
	int Min[2],Max[2];
}p[N];
int rt[H],cnt,b[N];
#define mid ((l+r)>>1)
inline void update(int x){
	p[x].sum=1+(p[x].l!=0?p[p[x].l].sum:0)+(p[x].r!=0?p[p[x].r].sum:0);
	ufor(i,0,1){
		p[x].Min[i]=p[x].d[i];
		p[x].Max[i]=p[x].d[i];
		if(p[x].l){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].l].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].l].Max[i]);
		}
		if(p[x].r){
			p[x].Min[i]=min(p[x].Min[i],p[p[x].r].Min[i]);
			p[x].Max[i]=max(p[x].Max[i],p[p[x].r].Max[i]);
		}
	}
}
inline int build(int l,int r,int type){
	nth_element(b+l,b+mid,b+r+1,[type](int x,int y){return p[x].d[type]<p[y].d[type];});
	int x=b[mid];
	if(l<mid)p[x].l=build(l,mid-1,type^1);
	if(mid<r)p[x].r=build(mid+1,r,type^1);
	update(x);
	return x;
}
inline void append(int &x){
	if(x==0)return;
	b[++cnt]=x;
	append(p[x].l);
	append(p[x].r);
	x=0;
}
inline void insert(int x){
	b[cnt=1]=x;
	ufor(i,0,H-1){
		if(rt[i])append(rt[i]);
		else{rt[i]=build(1,cnt,0);break;}
	}
}
inline int query(int x,int l,int r){
	if(p[x].Max[0]<=l&&p[x].Max[1]<=r)return p[x].sum;
	if(p[x].Min[0]>l||p[x].Min[1]>r)return 0;
	int res=0;
	if(p[x].d[0]<=l&&p[x].d[1]<=r)res++;
	if(p[x].l)res+=query(p[x].l,l,r);
	if(p[x].r)res+=query(p[x].r,l,r);
	return res;
}
inline int find(int x){
	int res=0;
	ufor(i,0,H-1){
		if(!rt[i])continue;
		res+=query(rt[i],p[x].d[0],p[x].d[1]);
	}
	return res;
}
signed main(){
	n=read(),k=read();
	ufor(i,1,n)p[i].d0=read(),p[i].d[0]=read(),p[i].d[1]=read();
	sort(p+1,p+n+1,[](pts x,pts y){return x.d0<y.d0;});
	int i=1,j=1,w;
	while(i<=n){
		while(j<=n&&p[i].d0==p[j].d0)insert(j),j++;
		while(i<j){
			w=find(i)-1;
			ans[w]++,i++;
		}
	}
	ufor(i,0,n-1)write(ans[i]),puts("");
	return 0;
}
```
::::

## 2-10 [P3769 [CH弱省胡策R2] TATT](https://www.luogu.com.cn/problem/P3769)

**题目大意**

有 $n$ 个四元组 $(a_i,b_i,c_i,d_i)$，要求找到一个最长的单调不下降序列，输出其长度。

注：四元组单调不下降是指每一维都单调不下降；序列顺序与输入顺序无关。

**解题思路**

思路来源于[这篇博客](https://www.luogu.com.cn/article/ap76w2o7)

~~本来以为和三维偏序差不多，结果还是看了题解……~~

首先是一个人人想得到的操作：

- 按第一维 $a_i$ 排序，分析剩余三维 $b,c,d$。

其次是一个大部分人（不包括我）想得到的操作——列出状态转移方程：

- $$dis_i=\max _{b_j \le b_i,c_j \le c_i,d_j \le d_i}dis_j+1$$

这步操正确是因为题目中“路径最长”满足状态转移，而之所以想得到大概也是因为这个。

有了这步，我们显然可以得出：

- 用 K-D Tree 优化找到每个点 $i$ 所对应的点 $j$。

那把板子套上就好了

——哦，还得有个剪枝。

# 3 后记
## 3-0 资料来源
[Kimi](https://kimi.moonshot.cn)

[豆包](https://www.doubao.com/chat/)

[DeepSeek](https://chat.deepseek.com)

[OI-wiki : K-D Tree](https://oi-wiki.org/ds/kdt/)

[myee 的博客](https://www.luogu.com.cn/article/x3rur1yz)

[zhengruizhe 的博客](https://www.luogu.com.cn/article/ap76w2o7)
## 3-1 更新日志
2025.1.5，被通知要学习并为同学们讲解 K-D Tree 相关知识；

2025.2.3，开始接触该算法，在 Kimi 和 Oi-Wiki 的讲解下开始口胡 P4148。

2025.2.6，过了 P4148，开始编写这篇文章；

2025.2.8，将 ```#1 算法详解``` 所有内容编辑完成，开始做 K-D Tree 有关题目；

2025.2.9，已做完 $4$ 道有关题目并整理到这篇文章中，申请全站推荐；

2025.2.10，被管理员打回，原因是缺了空格；

2025.2.23，已整理 $9$ 道有关题目，规范了文章格式和排版。

2025.10.26，发现 K-D Tree 出板子了，所以更新一下 ~~（其实是复习一下，半年没学又忘了）~~；

2025.10.31，被管理员打回 $\times 2$，遂修改；

2025.11.7，被管理员打回 $\times 3$，遂大改。
