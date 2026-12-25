# 前置知识

- [**自动机的相关概念**](https://oi-wiki.org/string/automaton/)
- [**字典树的相关概念（广义后缀自动机的前置知识）**](https://oi-wiki.org/string/trie/)
# 正文
## 1. 从 endpos 开始
我们如何把一个字符串的所有子串都用一个自动机表示出来呢？也就是说，从起始节点开始走，每一条路径都是这个字符串的一个子串，且这个字符串的所有子串都可以用这个自动机上从根节点开始的路径表示。

就像这样：
![](https://cdn.luogu.com.cn/upload/image_hosting/dw14hn25.png)

我们很快想到了一个朴素的方法：一个字符串的子串相当于这个字符串的一个后缀的一个前缀，所以只要把这个字符串所有后缀都插到一棵 trie 上就行了。但是这样时间复杂度和空间复杂度都是 $\mathcal O(n^2)$，直接炸掉。  

现在我们需要优化它。

注意到一个字符串中会有许多子串是相同的，能不能把它们放到一起处理？

于是，我们将一个子串 $t$ 在字符串 $s$ 中的所有结束位置记为 $\text{endpos}(t)$，如在 $s=“\texttt{ababc}”$ 中，$\text{endpos}(“\texttt{ab}”)=\{2,4\}$。然后将 $\text{endpos}$ 相同的子串归为一类，如 $“\texttt{b}”$ 和 $“\texttt{ab}”$ 是一类的。这样，相同的子串就被扔到一起了。

显然，这些 $\text{endpos}$ 等价类有一些奇妙的性质。比如说一个字符串 $“\texttt{abcabcabd}”$，我们把其中一个等价类 $\{“\texttt{c}”,“\texttt{bc}”,“\texttt{abc}”\}$ 拿出来，发现：

1. 这个等价类中，所有字符串都是等价类中最长字符串的后缀，这个根据定义就可以证明。

2. 将这个等价类中的字符串长度排序，则组成了连续的若干自然数。这也是很容易证明的。这里我们先将等价类 $i$ 中，长度最大字符串的长度设为 $mxlen(i)$，简记为 $len(i)$，同时将长度最小字符串的长度记为 $mnlen(i)$。

我们将每个 $\text{endpos}$ 等价类看成是一个节点，利用这些节点和给出的字符串，尝试给它们添加转移。方法如下：

- 假设有字符串 $“\texttt{abceabdabca}”$，则有其中一个等价类 $\{“\texttt{b}”,“\texttt{ab}”\}$。
- 找到这个等价类的出现位置 $\{2,6,9\}$，这些位置的后面一位为 $\{3,7,10\}$，代表的字符为 $\{'\texttt{c}','\texttt{d}'\}$。
- 我们就添加这个等价类对 $'\texttt{c}','\texttt{d}'$ 的转移，它们应指向 $“\texttt{abc}”$ 和 $“\texttt{abd}”$ 所在的等价类。
- 对所有等价类都像上述这样做。
- 注意空串也在一个等价类中，特别地，其出现位置为 $\{0,1,...,len\ ($字符串的长度$)\}$。
  
我们发现，一个节点向其他节点的转移数最多只有 $|\sum|$ 个（$|\sum|$ 为字符集大小）。

证明很简单，假设有一个等价类 $\{“\texttt{c}”,“\texttt{bc}”,“\texttt{abc}”\}$ 中有一个转移 $'\texttt{d}'$，且 $“\texttt{cd}”$ 和 $“\texttt{bcd}”$ 不在一个等价类里，那说明 $“\texttt{c}”$ 和 $“\texttt{bc}”$ 的 $\text{endpos}$ 不同，根据定义，$“\texttt{c}”$ 和 $“\texttt{bc}”$ 不在一个等价类里，假设不成立，证毕。

然后，我们就用这些节点建了一个自动机。以 $“\texttt{ababc}”$ 为例：
![](https://cdn.luogu.com.cn/upload/image_hosting/k329pkk8.png)

这个自动机是满足条件的吗？

假设我们要表示子串 $“\texttt{babc}”$，那我们可以从起始节点走到 $“\texttt{b}”$ 所在的等价类，再走到 $“\texttt{ba}”$ 所在等价类 $\dots\ \dots$ 最后走到 $“\texttt{babc}”$ 所在等价类。可以发现所有子串都可以这样表示出来。

那有没有可能，这个自动机上的某一路径不代表任何一个子串呢？我们发现，我们走的所有路径都会在其路径终点表示的等价类内，所以并不会。所以这个自动机是满足条件的。

我们现在还不能证明这是否是节点最少的自动机，但事实上，这就是后缀自动机。现在，我们需要用代码实现它。

## 2. 代码实现
直接像上述方法实现显然会超时，我们考虑增量法。也就是说，将字符串中的字符从左往右一个个加到后缀自动机里。记上一个添加的字符所在的位置（也就是上一个前缀所在的节点）为 $lst$，这个字符为 $x$，一开始 $lst=0$。

因为以 $x$ 结尾的前缀在之前从未出现过，所以我们直接新增一个节点 $u$（即新开一个等价类，将这个前缀放到这个等价类里）。
```cpp
#define nxt(x) sam[x].nxt
#define link(x) sam[x].link
#define len(x) sam[x].len
struct node{
    int nxt[27]; // 转移
    int link; // 后缀链接，稍后会讲到
    int len; // 等价类中字符串的最大长度
}sam[maxn];
int lst=0,cnt=0;
void insert(int x){
    int u=++cnt;
    len(u)=len(lst)+1; // 就像这样
}
```
然后考虑之前的哪些结点要添加向 $u$ 的转移。我们发现，这些节点（的等价类）中一定会有 $lst$ 所代表前缀的后缀。比如说字符串 $“\texttt{bcdabcd}”$，我们在插入 $'\texttt{a}'$ 时，$t(u)=“\texttt{bcda}”$，$lst$ 所代表的前缀为 $“\texttt{bcd}”$，我们就要找到 $“\texttt{bcd}”,“\texttt{cd}”,“\texttt{d}”$ 所在的节点（等价类），然后给它们添加转移。

这时我们就需要一个链接（link），设 $t(u)$ 为这个等价类 $u$ 中最长字符串，$link(u)$ 就指向 $t(u)$ 的所有后缀中，长度最长且不和 $t(u)$ 在一个等价类中的后缀所在的等价类，若没有则 $link(u)=0$。看着比较绕，举个例子：假设 $t=“\texttt{abcabc}”$，$\{“\texttt{abcabc}”,“\texttt{abcab}”,“\texttt{abca}”\}$ 在等价类 $x$ 中，$\{“\texttt{abc}”\}$ 在等价类 $y$ 中，$\{“\texttt{ab}”,“\texttt{a}”\}$ 在等价类 $z$ 中，则 $link(x)=y,link(y)=z,link(z)=0$。特别地，$link(0)=-1$。我们在遍历的时候不断跳 $link$ 添加转移就行了。

如果跳到了 $p$ ，满足 $p$ 这个等价类存在 $x$ 的转移，我们就停下。如果一直跳到了 $-1$，就说明 $t(u)$ 的后缀中没有不属于 $u$ 的，直接把 $link(u)$ 指向 $0$。
```cpp
int p=lst;
while(p!=-1&&!nxt(p)[x])nxt(p)[x]=u,p=link(p);
if(p==-1){link(u)=0;return;}
```
否则设 $q$ 为 $p$ 的 $x$ 转移。

我们能直接把 $link(u)$ 设为 $q$ 吗？不太行。  
如果 $len(q)\neq len(p)+1$，这意味着 $t(q)$ 并非 $t(u)$ 的后缀，不符合对 $link(u)$ 的定义。举个例子，设 $t(u)=“\texttt{babc}”$，假设我们跳到了 $p$，且 $t(p)=“\texttt{ab}”$，这时 $p$ 有一个向 $'\texttt{c}'$ 的转移到 $q$，但 $len(q)\neq len(p)+1$，也就是说 $t(q)$ 可以是 $“\texttt{dabc}”$，或者 $“\texttt{adabc}”$，但不是 $“\texttt{babc}”$ 的一个后缀，所以 $link(u)\neq q$。但如果 $len(q)=len(p)+1$，（在这个例子中）说明 $t(q)=“\texttt{abc}”$，我们直接将 $link(u)$ 设为 $q$。
```cpp
int q=nxt(p)[x];
if(len(q)==len(p)+1){link(u)=q;return;}
```
现在来讨论 $len(q)\neq len(p)+1$ 的情况。

还是那个例子，我们发现 $“\texttt{abc}”$ 这个子串的 $\text{endpos}$ 已经与 $t(q)$ 的 $\text{endpos}$ 不一样了，所以考虑把 $“\texttt{abc}”$ 单独剥出来作为一个等价类，记为 $new$（也就是把 $q$ 中字符串长度 $\in[mnlen(q),len(p)+1]$ 的部分拿出来）。  

这个等价类应该有些什么？由于这个等价类是从 $q$ 中剥出来的，所以 $q$ 的转移 $new$ 也要有，同时 $len(new)=len(p)+1$。还有别的转移吗？没有了，因为多出来的那个 $\text{endpos}$ 是在当前最后一位，后面没有别的字符了。  
接下来考虑 $link$ 的变化。显然 $t(new)$ 为 $t(q)$ 的后缀，且 $t(new)$ 为 $t(q)$ 的不属于 $q$ 中的后缀中最长的（因为 $new$ 是从 $q$ 中脱出来的），所以 $link(q)=new$。同时 $link(new)=$ 原来的 $link(q)$。

这时根据 $link(u)$ 的定义，$link(u)$ 应指向 $new$。
```cpp
int neww=++cnt;sam[neww]=sam[q];
link(u)=link(q)=neww,len(neww)=len(p)+1;
```

我们还要考虑有哪些等价类会转移到 $new$。  
这些等价类只会在 $t(p)$ 的后缀中，所以我们继续跳 $link$ 修改即可。注意只能将连向 $q$ 的转移修改。
```cpp
while(p!=-1&&nxt(p)[x]==q)nxt(p)[x]=neww,p=link(p);
```

最后，我们把 $lst$ 设为 $u$：
```cpp
lst=u; // 实际上这一行可以放在开头
```

结束了吗？实际上结束了。通过以上步骤，我们成功建造了一台后缀自动机。  
代码如下：

```cpp
#define mxn 1000010
#define nxt(x) sam[x].nxt
#define link(x) sam[x].link
#define len(x) sam[x].len
struct node{int nxt[27],link,len,val;}sam[mxn<<1];
int cnt=0,lst=0;
void insert(int x){
    int u=++cnt,p=lst;
    len(u)=len(lst)+1,lst=u;
    while(p!=-1&&!nxt(p)[x])nxt(p)[x]=u,p=link(p);
    if(p==-1)return link(u)=0,void();
    int q=nxt(p)[x];
    if(len(q)==len(p)+1)return link(u)=q,void();
    int neww=++cnt;sam[neww]=sam[q];
    link(u)=link(q)=neww,len(neww)=len(p)+1;
    while(p!=-1&&nxt(p)[x]==q)nxt(p)[x]=neww,p=link(p);
}
```
## 3. 举例
还是看不懂？举个例子吧。比方说我们建 $“\texttt{ababb}”$ 的后缀自动机，过程如下（黑色边为转移，红色边为 $link$）：

一开始加入 $'\texttt{a}'$ 和 $'\texttt{b}'$：
![](https://cdn.luogu.com.cn/upload/image_hosting/2di4xvc8.png)  
然后加入 $'\texttt{a}'$，由于 $len(1)=len(0)+1$，所以 $link(3)=1$：
![](https://cdn.luogu.com.cn/upload/image_hosting/21updyk8.png)  
然后加入 $'\texttt{b}'$，由于 $len(2)=len(1)+1$，所以 $link(4)=2$：
![](https://cdn.luogu.com.cn/upload/image_hosting/5ag4m2sy.png)  
最后加入 $'\texttt{b}'$，我们发现 $len(2)\neq len(0)+1$，所以要新建一个等价类（这个等价类中只有 $“\texttt{b}”$），并修改转移和 $link$：   
![](https://cdn.luogu.com.cn/upload/image_hosting/8x3arsvv.png)
## 4. parent tree
我们观察上面的后缀自动机，发现一个很重要的事实：这些后缀 $link$ 构成了一棵树！其实也不难证明，首先每个节点只有一个 $link$，且都是连向比自己 $len$ 小的点（也就是向上连），所以构成了一棵树。  
这颗树是有名字的，叫做 **parent tree**。以初始节点为根，每个节点的父亲就是它的后缀 $link$。我们把上面的后缀自动机的 $\text{endpos}$ 用红色字标出来：
![](https://cdn.luogu.com.cn/upload/image_hosting/ebsdwj6s.png)  
我们发现，在 parent tree 上，一个节点的后缀 $link$ 的 $\text{endpos}$ 是包含这个节点的 $\text{endpos}$ 的，这可以根据后缀 $link$ 的定义证明。当然 parent tree 还有许多性质，比如说对于两个节点 $u,v$，其最长公共后缀的长度为 $len(lca(u,v))$ (这个 $lca$ 是在 parent tree 上)，这里不再赘述。
## 5. 一些证明
后缀自动机的空间复杂度如何？通过代码分析，每次插入一个字符最多建两个新节点，所以节点最多 $2n-2$ 个（因为插入第 $1,2$ 个字符时不会新加节点，所以减 $2$），空间复杂度 $\mathcal O(n|\sum|)$。

后缀自动机的时间复杂度如何？因为节点最多 $\mathcal O(n)$ 个，所以转移数最多 $\mathcal O(n|\sum|)$ 个（下面会证明转移数为 $\mathcal O(n)$ 个）。所以新建转移的复杂度为 $\mathcal O(n|\sum|)$，但是对于修改转移的复杂度还需进一步分析。

一些定义：
- 设插入第 $i$ 个字符时，需要跳 $link$ 修改转移的次数为 $c_i$ 次；
- 设插入第 $i$ 个字符时，所在的点（即代表的字符串前缀所在的等价类）为 $pos_i$；
- 在 parent tree 中，设第 $i$ 个节点到根有 $dis_i$ 个点，第 $i$ 个节点到根的链为 $path(i)$。

我们发现：
- 对于 $path(pos_{i+1})$ 上的除根以外的任一点，一定有从 $path(pos_{i})$ 上的点向这个点的转移（至少一条）。  
- $path(pos_{i})$ 上的任一点也都会有向 $path(pos_{i+1})$ 上的除根以外的点的转移（至多一条）。
  
这是容易证明的。因此 $dis_{pos_{i+1}}\leq dis_{pos_i}+1$（$+1$ 是因为有根节点）。

同时，$path(pos_i)$ 上会有 $c_i$ 个点向 $path(pos_{i+1})$ 上的同一个点转移（即向 $q$ 的转移）。  
所以 $dis_{pos_{i+1}}\leq dis_{pos_i}+1-(c_i-1)$，即 $c_i\leq dis_{pos_i}-dis_{pos_{i+1}}+2$。  
对于每一个 $c_i$ 都有这样的关系，加起来则有：  
$\sum_{i=1}^{n}c_i\leq dis_{pos_n}+dis_{pos_1}+2\times n$  
因为 $len(pos_n)\leq n$，所以 $dis_{pos_n}\leq n$，$\sum_{i=1}^n c_i$ 为 $\mathcal O(n)$ 级别，即修改转移为 $\mathcal O(n)$ 级别的复杂度。

事实上，后缀自动机的转移数也是 $\mathcal O(n)$ 级别，下面给出证明。  
我们从自动机的转移中抽出一颗生成树，由起点到每个节点的最长路径组成。因为最多 $2n-1$ 个节点，所以树边为 $2n-2$ 条。怎么统计非树边呢？我们对任意一条非树边 $u\stackrel{c}\rightarrow v$，取出这样一个字符串 $x+c+y$，$x$ 代表从起点到 $u$ 的**最长**路径（注意根据这颗生成树的性质，走过的应全都是树边），$y$ 代表从 $v$ 走到终点的**任意一条**路径（可以走过非树边）。可以发现这个字符串代表了这个字符串的一个后缀（因为它走到了终点）。一条非树边可以对应多个后缀，一个后缀能从多条非树边对应吗？其实是不行的，因为一个后缀只有一条路径，假设对应了两条非树边，在后面的那一条就不符合**最长路径**这一要求了。所以非树边的数量 $\leq$ 后缀的数量，去掉这整个字符串（都是由树边组成），即 $\leq n-1$ 个。  

最终得到转移数 $\leq 3n-3$ 个。

最后一个问题，如何证明后缀自动机的节点数是满足条件的自动机中最少的？这里有一个定理：Myhill-Nerode 定理，可以直接得出这个结论。这个定理的证明涉及到形式语言理论，这里不再赘述。
## 6. 一些补充和应用
1. 一个 $\text{endpos}$ 等价类对应多少字符串？  
容易得到，是 $len(u)-len(link(u))$ 个。  

2. 一个 $\text{endpos}$ 等价类出现了多少次？  
我们把 $pos_{1\sim n}$ 的权值设为 $1$，则出现次数为其在 parent tree 上子树权值和，可以通过 parent tree 中 $\text{endpos}$ 的包含关系证明。

3. 一个字符串中有多少不同子串？  
建出后缀自动机，由于每一条路径都是一个不同子串，所以将除了根节点以外的点权值设为 $1$，bfs 跑一遍即可。  
当然也可以从等价类的角度考虑，不同子串的个数等于 $\sum_{i=1}^{cnt}len(i)-len(link(i))$，其中 $cnt$ 为等价类个数。后一种更易于动态维护。

4. 怎么求两个串的最长公共子串？  
对短一点的串建后缀自动机，用另一个长一点的串从左往右匹配，有转移就 $lcs+1$，没有就跳 $link$ 找转移，如果能找到就将 $lcs$ 设为 $len(p)+1$，找不到设为 $0$，取最大 $lcs$。其实还可以拓展到 $n$ 个串的最长公共子串。

5. 后缀自动机容易刻画后缀，能不能用来刻画前缀？  
对一个串倒着建后缀自动机，前缀就变成了后缀。

6. 字符集过大怎么办？  
用 map 存转移，复杂度多一个 $\log$。
---

说了这么多，来看一下题目让我们干什么吧！其实就是求满足 $len>1$ 的等价类中 $len \times$其出现次数 的最大值，用上面的方法求就行了。

代码如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define mxn 1000010
#define nxt(x) sam[x].nxt
#define link(x) sam[x].link
#define len(x) sam[x].len
#define val(x) sam[x].val
#define I inline
#define pb push_back
#define ll long long
struct node{int nxt[27],link,len,val;};
node sam[mxn<<1];vector<int> t[mxn<<1];
char s[mxn];int n,c,lst;ll ans;
I void insert(int x){
    int u=++c,p=lst;
    len(u)=len(lst)+1,lst=u,val(u)=1;
    while(p!=-1&&!nxt(p)[x])nxt(p)[x]=u,p=link(p);
    if(p==-1)return link(u)=0,void();
    int q=nxt(p)[x];
    if(len(q)==len(p)+1)return link(u)=q,void();
    int cl=++c;sam[cl]=sam[q];
    link(u)=link(q)=cl,len(cl)=len(p)+1,val(cl)=0;
    while(p!=-1&&nxt(p)[x]==q)nxt(p)[x]=cl,p=link(p);
}
I void dfs(int u){
    for(int v:t[u])dfs(v),val(u)+=val(v);
    if(val(u)>1)ans=max(ans,1ll*val(u)*len(u));
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>s+1,n=strlen(s+1),link(0)=-1;
    for(int i=1;i<=n;i++)insert(s[i]-'a'+1);
    for(int i=1;i<=c;i++)t[link(i)].pb(i);
    dfs(0),cout<<ans;
    return 0;
}
```
## 7. 广义后缀自动机
都看了后缀自动机，不妨再看一下广义后缀自动机？  
广义后缀自动机其实就是对多个串建后缀自动机，分为离线和在线，这里先介绍在线版本。

在线版本就是每次插入一个串前，先把 $lst$ 设为 $0$。插入函数和后缀自动机差不多，但是要加特判。 

假设 $lst$ 存在对 $x$ 的转移，设这个转移为 $q$。如果 $len(q)=len(lst)+1$，那我们就什么也不用干了，直接将 $lst$ 设为 $q$ 并退出。因为这个等价类已经存在了，不需要新建等价类，只是将这个等价类的 $\text{endpos}$ 加一个位置即可。
```cpp
if(nxt(lst)[x]&&len(nxt(lst)[x])==len(lst)+1)
    {return lst=nxt(lst)[x],void();
```
否则 $len(q)\neq len(lst)+1$，说明要新开一个等价类，就和后缀自动机的思路一样新建 $new$ 节点，修改 $link$ 和转移，然后把 $lst$ 设为 $new$ 即可。

代码如下：
```cpp
#define mxm 2000010
#define nxt(x) sam[x].nxt
#define link(x) sam[x].link
#define len(x) sam[x].len
struct node{int nxt[27],link,len;};
int n,c,lst;node sam[mxm];
char s[mxm];
void insert(int x){
    if(nxt(lst)[x]&&len(nxt(lst)[x])==len(lst)+1)
        return lst=nxt(lst)[x],void();
    int p=lst,u=++c;len(u)=len(p)+1;
    while(p!=-1&&!nxt(p)[x])nxt(p)[x]=u,p=link(p);
    if(p==-1)return link(u)=0,lst=u,void();
    int q=nxt(p)[x];
    if(p!=lst&&len(q)==len(p)+1)return link(u)=q,lst=u,void();
    int cl;if(p==lst)cl=u;else cl=++c,link(u)=cl;
    sam[cl]=sam[q],len(cl)=len(p)+1,link(q)=cl,lst=u;
    while(p!=-1&&nxt(p)[x]==q)nxt(p)[x]=cl,p=link(p);
}
int main(){
    cin>>n,link(0)=-1;
    for(int i=1;i<=n;i++){
        cin>>s+1,lst=0;int l=strlen(s+1);
        for(int j=1;j<=l;j++)insert(s[j]-'a'+1);
    }
    return 0;
}
```
离线版本显然不如在线版本，但是也有一个地方必须要用，就是当题目给出一颗 trie 时，我们不能用在线的方式插入，因为字符串的总长度太大了，会超时。于是就有在两种方法：在 trie 上 dfs 或 bfs 插入字符。其中 dfs 方法时间复杂度有误，具体可以看[这篇文章](https://www.luogu.com.cn/article/pm10t1pc)的离线 dfs 部分，这里不再赘述。

bfs 方法的插入和普通后缀自动机的插入几乎一样，只不过插入一个字符时，$lst$ 为这个字符在 trie 上的父亲在后缀自动机里的位置。为什么不用像在线插入那样加特判呢？因为根据 bfs 和 trie 的特性，当前插入的字符前缀所在的等价类的 $len$ 就是最大的，且这些前缀互不相同，肯定是找不到转移的。

代码如下：
```cpp
#define mxm 2000010
#define nxt(x) sam[x].nxt
#define link(x) sam[x].link
#define len(x) sam[x].len
#define pii pair<int,int>
#define X first
#define Y second
struct node{int nxt[11],link,len;};
int n,c1,c2,c,trie[mxm][11];
node sam[mxm];
int ins1(int u,int x){
    if(!trie[u][x])trie[u][x]=++c1;
    return trie[u][x];
}
int ins2(int x,int lst){
    int u=++c2,p=lst;len(u)=len(p)+1;
    while(p!=-1&&!nxt(p)[x])nxt(p)[x]=u,p=link(p);
    if(p==-1){link(u)=0;return u;}
    int q=nxt(p)[x],cl;
    if(len(q)==len(p)+1){link(u)=q;return u;}
    cl=++c2,sam[cl]=sam[q],len(cl)=len(p)+1;
    link(u)=link(q)=cl;
    while(p!=-1&&nxt(p)[x]==q)nxt(p)[x]=cl,p=link(p);
    return u;
}
void bfs(){
    queue<pii> q;q.push({0,0});
    while(!q.empty()){
        pii f=q.front();q.pop();int u=f.X,lst=f.Y;
        for(int i=0;i<c;i++)if(trie[u][i])
            q.push({trie[u][i],ins2(i,lst)});
    }
}
```
# 参考文献

- [**OI-Wiki 上关于后缀自动机的介绍**](https://oi-wiki.org/string/sam/)
- [**如何证明 Suffix Automaton (后缀自动机) 的时空复杂度?**](https://www.zhihu.com/question/48598912/answer/231250988)
- [**【学习笔记】字符串—广义后缀自动机**](https://www.luogu.com.cn/article/pm10t1pc)
---

这篇文章就先到这里结束了。总而言之，字符串的世界还是很广阔的，等待着人们去~~被虐爆~~探索。

感谢你的阅读。都读到这里了，不妨~~点个赞~~休息一下吧。


![](https://cdn.luogu.com.cn/upload/image_hosting/kgrwoqr3.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/dzdpawko.png)
