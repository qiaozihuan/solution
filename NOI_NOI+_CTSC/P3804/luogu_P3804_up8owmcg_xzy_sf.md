## 后缀自动机  SAM

### 后缀自动机概述

后缀自动机，suffix automaton，是一个能解决许多字符串相关问题的有力数据结构，在此之前，我们考虑一下，如何在一个树上不重不漏地表示出一个字符串的所有子串？

我们转化一下问题，大家都知道，一个字符串的每个子串，都可以表示为**一个后缀的一段前缀**，表示前缀这个我们肯定会啊！这个就是用 trie 树。因此，我们把所有的后缀都拿到一起，建一棵 trie 树。

例如字符串 `aabab`，我们把 `b, ab, bab, abab, aabab` 放到一起建一棵 trie 树。

![](https://cdn.luogu.com.cn/upload/pic/48640.png)

其中红色结点表示根节点，黄色结点表示终止结点。

会发现这玩意，就叫它后缀 trie 树吧，有一些很优良的性质，可以用一句话概括起来：

**从源点到任意一个结点的路径，都对应着原串中的一个子串。而且不同的路径对应的子串两两本质不同**。

换言之，所有的子串，都可以**唯一对应**地表示为这棵树上，根到某个结点的路径，这就是**后缀 trie 树的本质**。

这样就很好了啊，那么在这棵树上，我们就可以判断一个串是否为该串子串，不同本质不同子串个数等等应用。

但是这个后缀自动机有一个很严重的问题，就是你会发现，它的点数和边数都是 $O(n^2)$，显然无法接受。因此，我们考虑合并一些重复的部分，例如：

![](https://cdn.luogu.com.cn/upload/image_hosting/d9lg6fq4.png)

我们考虑这样做：

![](https://cdn.luogu.com.cn/upload/image_hosting/5bp7u9ld.png)

你发现，这样的话整个图从一棵树变成了一个 DAG，而且它的性质并没有改变！

现在我们的目标就是，构造一个结点数和边数尽量少的大哥满足上面的性质。

### 结束位置 $\text{endpos}$ 和后缀链接 $\text{link}$

接下来，我们引入在构造过程中需要用到的，很重要的两个概念：结束位置 $\text{endpos}$ 和后缀链接 $\text{link}$。

其中，结束位置 endpos 指出了**结点能否合并的充要条件**，而后缀链接 link，便类似于 AC 自动机，是**失配指针的一个自然对应**。

#### 结束位置 endpos

你会发现，一个子串可能在一个字符串中出现多次，就如同上面图片中，被我们合并掉的 `bab`。这里，我们记 $\text{endpos}(t)$ 表示，$t$ 在字符串 $s$ 中**所有结束位置的集合**。例如字符串 `abcab` 中，$\text{endpos}(\mathtt{ab})=\{2,5 \}$。

这玩意有一车引理：

> $\text{Lemma 1}$
>
> 如果有两个子串 $u,w$ 的 $\text{endpos}$ 相同，且 $|u|\le |w|$，那么 $u$ 一定是 $w$ 的后缀。

这个非常好理解啊，比如在 `abcab` 中，$\text{endpos}(\mathtt{ab})=\text{endpos}(\mathtt{b})=\{2,4 \}$。如果 $\mathtt{ab}$ 在 $2,4$ 位置上结束了，那它的后缀肯定也会在这些位置上结束。

那么对于它的逆命题呢？

> $\text{Lemma 2}$
>
> 现有两个子串 $u,w(|u|<|w|)$，若 $u$ 为 $w$ 后缀，则 $\text{endpos}(w)\subseteq \text{endpos}(u)$；若 $u$ 不为 $w$ 后缀，则 $\text{endpos}(u)\cap \text{endpos}(w)=\varnothing$。

这个也好理解，对于一个结束位置 $i$，对于所有 $\text{endpos}$ 包含 $i$ 的子串，它们肯定都是相互为后缀的关系，而同时，子串越短，其 $\text{endpos}$ 所包含的元素肯定是越来越多，具有一定单调性的，所以它们的 $\text{endpos}$ 一定互为包含关系。

好，于是这里，可以看得出来，对于 $\text{endpos}$ 相同的子串，它们在原串当中的关系很紧密。因此，我们这里将 $\text{endpos}$ 相同的子串归为一类，称为**等价类**。就像是在元素周期表中，我们将最外层电子数相同的元素分到一族中一样，因为它们都具有相同的化学性质。

对于一个等价类中的元素呢，就有这样的性质：

> $\text{Lemma 3}$
>
> 对于任意一个 $\text{endpos}$ 等价类中，**内部的子串长度连续，而且短串都是长串的后缀**。

这个就非常好理解了。但我们 $\text{Lemma 3}$ 中，也能发现 $\text{endpos}$ 等价类中的子串都有紧密联系。

然后你就会发现，我们完全可以将一个 $\text{endpos}$ 等价类合并成一个状态啊。这么做的理由，就是你会发现这些等价类中的这些子串，从原点到达它们的路径是完全相同的，即它们在自动机上的性质是一样的。

形象的说一下，比如说 `abaab`。

![](https://cdn.luogu.com.cn/upload/image_hosting/rph1iaty.png)

在这个字符串中，$\text{endpos}(\mathtt{ab})=\text{endpos}(\mathtt{b})=\{2,5 \}$，属于一个等价类。然后你会发现，这两个子串对应的结点，它们的后面都是一样的！为啥一样？它们的终止位置在原串中都是一样的，那后面连的边肯定都是一样的啊。那把它们合并，何乐而不为呢。

#### 后缀链接 link

现在考虑一下，我们建出来的自动机的某个状态 $v$。我们知道，一个状态就对应着一个 $\text{endpos}$ 等价类，也就是说它代表了多个子串。我们设 $w$ 为这里面最长的一个，那么剩下的子串全都是 $w$ 的后缀。

当然这玩意是充分的，而非必要的。$w$ 的所有后缀里面，较长的几个会跟在这个等价类后面，然后你形象地思考，在 $w$ 的后缀变短的时候，会有一个瞬间，这个子串对应的等价类就可能会多几个元素。此时它就不属于这个等价类了，但是这个等价类是原等价类的超集。

总结出来，对于 $w$，及其所有后缀，按从长到短来看。它们对应的 $\text{endpos}$ 等价类是**阶梯一样逐渐扩展**的，例如字符串 `dabcbcc`，你考虑其中一个子串 `dabc` 及其所有后缀，它们对应的 $\text{endpos}$ 分别为：

- $\mathtt{dabc}\to \{4 \}$；
- $\mathtt{abc}\to \{4 \}$；
- $\mathtt{bc}\to \{4,6 \}$；
- $\mathtt{c}\to \{4,6,7 \}$。

设根节点的 $\text{endpos}=\{1,2,\dots,n \}$，相当于在我们的 SAM 上往下走时，实际上**每一步都在分割 $\text{endpos}$ 中的元素**。

你会发现分割的次数肯定不超过 $O(n)$，于是这就证明了：

> $\text{Lemma 4}$
>
> $\text{endpos}$ 等价类个数的级别为 $O(n)$。

于是，我们现在找到 $w$ 的后缀中，最长的那个 $t$，使得 $\text{endpos}(w)=\text{endpos}(t)$。于是我们将 $\{3 \}$ 所对应的状态，连接到 $t$ 所对应的状态，这个就叫做 **$v$ 的后缀链接 $\text{link}(v)$**。

如果我们此时再将后缀链接的定义结合前面分割的思想，就可以得到：

> $\text{Lemma 5}$
>
> 以 $\text{endpos}$ **集合为结点**，集合的**包含关系作为边**，这样构造的树与通过后缀链接 $\text{link}$ 构造出来的树相同。

也就是说，后缀链接构成的树，本质上是 $\text{endpos}$ 集合构成的一棵树。

#### 总结

这里，我们总结一下后缀自动机是如何做到存储所有子串信息的两种本质原理：

- SAM 本身可以看作是**字符串全体后缀的 trie 树**的压缩版本，因此，它存储了字符串全体**后缀的前缀**的信息，就相当于存储了所有子串的信息。
- SAM 的后缀链接树，可以看作是字符串**全体前缀的后缀路径**的压缩版本。因此，它存储了字符串全体**前缀的后缀**的信息，也相当于存储了所有子串的信息。

这里解释一下后者，它是怎么做到前缀的后缀路径的压缩的？你思考，假如说根节点是北京，你现在要从海南（即一个前缀），到另外一个大城市，肯定要转车是吧。那么当你看车程表时，你会关注上面的 xx 村，xx 屯吗？显然不会，因为它们没法转车，即它们在 SAM 上的性质和前面的车站的作用是本质相同的。因此我们干脆将这些村屯，和某一个大城市绑定在一起，这样我们选择在哪专车时，只需要跳到北边的第一个大城市（即 $\text{endpos}$ 发生变化的）就可以了。

在此之前引入一个

> $\text{Lemma 6}$
>
> 对于一个 $\text{endpos}$ 等价类 $A$，有最长的子串 $\text{len}(A)$ 与最短的子串 $\text{minlen}(A)$，设 $fa_A$ 表示 $A$ 的父亲类，则有
> $$
> \text{len}(fa_A)+1=\text{minlen}(A)
> $$

### 后缀自动机的构造

后缀自动机的构造是**在线**的，或者说是递增的。即它是一个字符加进去构造一次，一个字符加进去就构造一次，不断地调整。

我们知道，每个结点都实际上对应了一个 $\text{endpos}$ 等价类，因此我们维护以下内容：

- 最长子串的长度 `len`；
- 该结点的出边 `ch`；
- 后缀链接 `fa`。

一开始 SAM 只包含一个状态虚空子串 $1$，此时我们要加入一个字符 $c$，设在添加字符串之前，整个字符串对应的状态为 $last$，则我们第一步肯定是先新建结点，并且此时当前点的 `len` 一定为这个前缀的长度。

新建一个结点的原因是，当前的这个新前缀一定是一个之前没有出现过的新的 $\text{endpos}=\{n \}$ 等价类。

```cpp
int p=last; //次长前缀对应状态
int np=last=++tot; //最长前缀对应状态
node[np].len=node[p].len+1;
```

接下来，我们让整个字符串 $s$ 的状态 $last$ 沿后缀链接跳父亲，让这个新字符与自动机产生连接。如果当前状态尚未有 $c$ 字符的转移，那可以直接连接，与原先状态无冲突；否则就要停下，然后分讨。

```cpp
for(;p&&!node[p].ch[c];p=node[p].fa) node[p].ch[c]=np;
```

$\text{Case 1}$

最简单的情况就是，在原自动机与字符 $c$ 进行连接的时候，根本没有任何冲突，$p$ 直接跳到了虚点 $0$，那就没有任何问题了。当然这也意味着字符 $c$ 以前在字符串中没有出现过，那么以 $c$ 为终止结点的字符串肯定都属于一个等价类，后缀链接树上，$np$ 连接到 $0$。

```cpp
if(!p) node[np].fa=1;
```

$\text{Case 2}$

这也意味着，在原先的自动机中，$p$ 这个结点对于 $c$ 字符是有转移的，我们设原先转移到的结点为 $q$。

若 $\text{len}(q)=\text{len}(p)+1$，即 $p$ 对应的最长的字符串加上字符 $c$ 刚好就是 $q$ 对应的最长字符串。

那你就会发现啊，此时 $q$ 对应的最长的字符串，不就是当前整个新前缀的一个后缀吗？你想想，这个新前缀的一个后缀，在这个字符串里面居然早已出现过一次，说明它的 $\text{endpos}$ 除了当前 $n$，一定还有一个小于 $n$ 的值，那么此时在后缀链接树上，它就一定是 $np$ 的父亲啊！

于是我们直接连接：

```cpp
int q=node[p].ch[c];
if(node[q].len=node[p].len+1) node[np].fa=q;
```

$\text{Case 3}$

但很多时候对于一般的情况其实都是 $\text{len}(q)>\text{len}(p)+1$ 的，什么意思呢？就是说状态 $q$ 所对应的字符串，不仅仅有长度为 $\text{len}(p)+1$ 的后缀 $s+c$，还有其它更长的 $s^{\prime}+c$。

举个例子：

假如说现在 $p$ 对应了一个字符串 $\mathtt{aba}$，而 $q$ 对应了多个字符串 $\mathtt{abac},\mathtt{dabac},\mathtt{edabac}$。

我们现在拆分一下 $q$ 状态，因为现在的情况相当于是，$\mathtt{abac}$ 的 $\text{endpos}$ 集合多了一个元素 $n$，它现在需要脱离出 $q$ 状态。

因此我们克隆一个 $q$ 结点，并将其 $\text{len}$ 值修改成 $\text{len}(p)+1$，代表一个仅表示 $\mathtt{abac}$ 的子串状态。欸你会发现此时，这个结点就是 $np$ 结点想要后缀链接的状态了，所以我们直接指定即可。同时注意分离之后， $q$ 的后缀链接也会指向这个克隆点。

同时，由于是克隆，我们也要把一些指向 $q$ 的转移重新连接到这个克隆结点。此时只需要让 $p$ 继续往上跳，边跳边连接即可，代码如下：

```cpp
else{
    int nq=++tot; node[nq]=node[q];
    node[nq].len=node[p].len+1;
    node[q].fa=node[np].fa=nq;
    for(;p&&node[p].ch[c]==q;p=node[p].fa) node[p].ch[c]=nq;
}
```

因此我们就实现了 SAM 的动态构造了！

```cpp
void add(int c){
    int p=last; //次长前缀对应状态
    int np=last=++tot; //最长前缀对应状态
    node[np].len=node[p].len+1;
    for(;p&&!node[p].ch[c];p=node[p].fa) node[p].ch[c]=np;
    if(!p) node[np].fa=1;
    else{
        int q=node[p].ch[c];
		if(node[q].len=node[p].len+1) node[np].fa=q;
        else{
            int nq=++tot; node[nq]=node[q];
            node[nq].len=node[p].len+1;
            node[q].fa=node[np].fa=nq;
            for(;p&&node[p].ch[c]==q;p=node[p].fa) node[p].ch[c]=nq;
        }
    }
}
```

### 后缀自动机的应用

后缀自动机的应用广泛，其关键在于理解它利用 **前缀的后缀** 或 **后缀的前缀** 来表示所有子串信息的本质。

对于这道模板题，我们需要掌握如何求：

**子串出现次数（求结点 $\text{endpos}$ 大小）**

我们知道，在后缀链接树上，每往下走一步，都相当于分割一次集合。那么反过来，对于这棵树的叶子结点，往上走，实际就是在合并集合。因此一个结点的 $\text{endpos}$ 大小，实际上就是它在后缀链接树上子树的大小。

你会发现，叶子结点其实就是一段前缀字符串对应的结点，即 $np$。因此在建 SAM 时顺便赋上初值即可。

对于这道模板题，代码如下：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define INF 0x3f3f3f3f
#define il inline
#define llINF 0x3f3f3f3f3f3f3f3f
#define pii pair<int,int>
#define mpr make_pair
#define fi first
#define se second
using namespace std;
const int N=1e6+10;
struct Edge{
	int v,nxt;
}e[N<<1];
int head[N<<1],ecnt;
void add(int u,int v){
	e[++ecnt]=(Edge){v,head[u]};
	head[u]=ecnt;
}
ll f[N<<1];
struct Node{
	int len,fa;
	int ch[27];
	Node(){
		memset(ch,0,sizeof(ch));
		len=fa=0;
	}
}node[N<<1];
int last=1,tot=1;
void extend_sam(int c){
	int p=last;
	int np=last=++tot;
	node[np].len=node[p].len+1;
	f[tot]=1;
	for(;p&&!node[p].ch[c];p=node[p].fa) node[p].ch[c]=np;
	if(!p) node[np].fa=1;
	else{
		int q=node[p].ch[c];
		if(node[q].len==node[p].len+1) node[np].fa=q;
		else{
			int nq=++tot; node[nq]=node[q];
			node[nq].len=node[p].len+1;
			node[q].fa=node[np].fa=nq;
			for(;p&&node[p].ch[c]==q;p=node[p].fa) node[p].ch[c]=nq;
		}
	}
}
ll ans=0;
void dfs(int u){
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].v; dfs(v);
		f[u]+=f[v];
	}
	if(f[u]>1) ans=max(ans,f[u]*node[u].len);
}
char s[N];
int len;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>s; len=strlen(s);
	for(int i=0;i<len;i++) extend_sam(s[i]-'a');
	for(int i=2;i<=tot;i++) add(node[i].fa,i);
	dfs(1);
	cout<<ans<<"\n";
	return 0;
}
```
参考

- [史上最通俗的后缀自动机详解 - KesdiaelKen](https://www.luogu.com.cn/article/nr4sn9td)

- [SAM - oi-wiki](https://oi-wiki.org/string/sam/)
