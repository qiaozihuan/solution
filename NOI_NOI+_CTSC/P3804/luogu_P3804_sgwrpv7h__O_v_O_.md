### 算法介绍

#### 定义

字符串 $s$ 的 SAM 是一个接受 $s$ 所有后缀的最小 DFA（确定性有限状态自动机）。

可以理解为在 SAM 上走可以经过 $s$ 的所有后缀。

#### 字符串的 $\operatorname{endpos}$

设字符串 $s$ 的一个非空子串 $s'$ 在 $s$ 中所有结尾的位置构成的集合为 $\operatorname{endpos}$。

$\operatorname{endpos}$ 有一些性质：

- 对于 $s$ 的两个非空子串 $a,b(|a|\le |b|)$，如果 $\operatorname{endpos}(a)=\operatorname{endpos}(b)$，那么 $a$ 是 $b$ 的后缀；如果 $a$ 是 $b$ 的后缀，则 $\operatorname{endpos}(b)\subseteq \operatorname{endpos}(a)$，否则 $\operatorname{endpos}(a)\cap \operatorname{endpos}(b)=\empty$。\
这个十分显然，因为如果 $a$ 是 $b$ 的后缀，$b$ 出现的地方 $a$ 一定出现，$a$ 出现的地方 $b$ 不一定出现。

- 同一个 $\operatorname{endpos}$ 等价类中的字符串的长度互不相同且连续。\
考虑两个串 $x,y(|x|>|y|)$，她们在同一个等价类中。那么对于一个串 $z$ 满足 $|x|>|z|>|y|$ 且 $z$ 是 $x$ 后缀，因为 $x$ 出现的地方 $z$ 一定出现，所以 $z$ 的 $\operatorname{endpos}$ 包含 $x$ 的 $\operatorname{endpos}$；而 $z$ 出现的地方 $y$ 一定出现，所以 $z$ 的 $\operatorname{endpos}$ 属于 $y$ 的 $\operatorname{endpos}$。于是 $z$ 一定和 $x,y$ 在同一个等价类中。

放一张图：

![](https://cdn.luogu.com.cn/upload/image_hosting/t9r498lg.png)

#### Parent 树（后缀链接）

对于一个字符串，我们如果不断在前面添加字符，那么它的 $\operatorname{endpos}$ 会逐渐变小，添加不同的字符会使 $\operatorname{endpos}$ 划分为几个不交的集合。我们把这个划分建成一棵树的形态，这就是 parent 树，每个节点都对应了一些字符串和一个 $\operatorname{endpos}$ 集合（就是一个 $\operatorname{endpos}$ 等价类）。

反过来看，对于一个等价类中的串，它的父亲就应该是不在这个等价类中的最长后缀所在的节点（相当于不断删除这个等价类中最长串的开头字符，直到它的 $\operatorname{endpos}$ 变化，得到的串就是它的父亲节点）。

因为是不断划分的，所以这棵树最多有 $2n-1$ 个点。

另一个结论：一个节点中包含了一些长度连续的字符串，设最长串的长度为 $l_u$，最短串的长度为 $ml_u$，则有 $ml_u=l_{fa_u}+1$。

#### SAM 的构造

SAM 是一个 DAG，而 SAM 中的节点就是 parent 树上的节点（注意边和 parent 树上不一样）。现在要做的就是在树上添加边使得其能接受所有后缀。将一个节点连向另一个节点，表示这个节点中所有串在后面加上一个字符后会到达另一个 $\operatorname{endpos}$ 等价类（这里容易理解错，正确意思是这个节点的所有串同时加上一个字符后，它们的 $\operatorname{endpos}$ 集合两两还是一样的，只是可能和加上之前的 $\operatorname{endpos}$ 集合不同）。

现在考虑如何在线性复杂度内构造 SAM，我们将所有字符依次加入 SAM 中。在加入第 $i$ 个字符时，已经维护好了 $[1,i-1]$ 这个串构成的 SAM。我们记 $ls$ 表示前缀 $i-1$ 对应的节点。

当插入第 $i$ 个字符（假设是字符 $c$）时，新建一个点 $k$ 表示整个串对应的节点。我们从 $ls$ 开始，一直在 parent 上跳父亲，如果这个点没有 $c$ 的出边，就将其连向 $k$，直到跳到一个有 $c$ 出边的点 $p$，或者跳到了根节点。

为什么要这么做？考虑插入当前字符对后缀树的影响：对于串 $[1,i-1]$ 的每一个后缀 $[t,i-1]$，它的后面都添加了字符 $c$。我们从 $ls$ 开始跳父亲，相当于把 $[1,i-1]$ 的每一个后缀按不同的等价类分成了若干不交部分枚举。考虑枚举到了一个等价类（节点），它里面字符串的 $\operatorname{endpos}$ 集合都是 $S$。这时我们按照它有没有 $c$ 的出边分为两种情况：

- 它没有 $c$ 的出边。这说明集合 $S$ 中的每个位置后面都没有字符 $c$，而现在在最后添加了一个 $c$（ $S$ 中必然包含 $i-1$），所以直接把节点连向 $k$ 即可。

- 它有 $c$ 的出边。因为我们是从 $ls$ 开始向上跳父亲，所以我们枚举的集合 $S$ 会越来越大，再往上跳一定都有 $c$ 的出边，所以直接跳出循环即可。

如果是跳到了根节点且还没有出边，这就说明之前整个字符串没有字符 $c$，将 $k$ 的父亲设为 $1$。

否则，假设我们跳父亲跳到了 $p$，设它通过 $c$ 出边可以转移到 $q$（注意到 **$p$ 是 $s$ 最长的、且满足 $p+c$ 在前 $i-1$ 个字符组成的串中出现过的后缀**）。显然我们不应该在这里添加一个新的 $c$ 的转移。

然而，我们的难点在于，$k$ 的父亲应该连接到哪个状态呢？我们要把父亲连到一个状态上，且其中最长的一个字符串恰好是 $p+c$，即这个状态的 $l$ 应该是 $l_p+1$（父亲的定义是在前面删字符去到不同等价类，而因为上面标黑的那句话，$p+c$ 是最长的去到不同等价类里的一个后缀，于是易得此结论）。我们讨论 $l_p$ 和 $l_q$ 的关系：

- 如果 $l_q=l_p+1$，那么 $q$ 满足上面的条件，我们只需要将 $k$ 的父亲连向 $q$ 即可。

- 否则 $l_q>l_p+1$，这意味着 $q$ 中不止有长度为 $l_p+1$ 的串，还有更长的串。这种情况下，我们必须通过拆开 𝑞 来创建一个新节点，使得它的 $l$ 等于 $l_p+1$。\
我们如何拆开一个状态呢？我们复制 $q$，产生一个状态 $cl$，我们将 $l_{cl}$ 赋值为 $l_p+1$。由于我们不想改变遍历到 $q$ 的路径，我们将 $q$ 的所有转移复制到 $cl$。我们也把 $cl$ 的父亲连向 $q$ 的父亲，并把 $q$ 的父亲连向 $cl$。\
在拆开状态后，我们就可以把 $k$ 的父亲连向 $cl$ 了。最后，我们还需要把一些到 $q$ 的转移重定向到 $cl$。从 $p$ 开始跳父亲，直到根节点或者转移到不是状态 $q$ 停止，把一路上的全部重定向即可。

以上就是 SAM 的构建过程。

### 时间复杂度

对于复杂度，SAM 的点数最多为 $2n-1$，边数最多为 $3n-4$，构建的时间复杂度为 $\mathcal{O}(n)$。

### 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e6+1;
int cn=1,la=1,bu[N],so[N],an,su[N];string s;
struct A{int fa,le,ch[26];}t[N<<1];
void in(int c){
	int p=la,no=(++cn);
	su[no]=1;
	la=no,t[no].le=t[p].le+1;
	for(;p&&!t[p].ch[c];p=t[p].fa){
		t[p].ch[c]=no;
	}
	if(!p){
		t[no].fa=1;
		return;
	}
	int q=t[p].ch[c];
	if(t[p].le+1==t[q].le)t[no].fa=q;
	else{
		int nq=(++cn);t[nq]=t[q];
		t[nq].le=t[p].le+1;
		t[q].fa=t[no].fa=nq;
		for(;p&&t[p].ch[c]==q;p=t[p].fa){
			t[p].ch[c]=nq;
		}
	}
}
signed main(){
	ios::sync_with_stdio(0),cin>>s;
	for(int i=0;i<s.size();i++)in(s[i]-'a');
	for(int i=1;i<=cn;i++)bu[t[i].le]++;
	for(int i=1;i<=cn;i++)bu[i]+=bu[i-1];
	for(int i=1;i<=cn;i++)so[bu[t[i].le]--]=i;
	for(int i=cn;i>=1;i--){
		int no=so[i];
		su[t[no].fa]+=su[no];
		if(su[no]>1)an=max(an,su[no]*t[no].le);
	}
	cout<<an;
	return 0;
}
```
