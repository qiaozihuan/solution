一个很自然的做法，操作次数是可以分析的，并且分析方法非常套路。

### Part 1：寻找特殊情况

考虑树是一条链，很容易想到增量构造。假设已经求出 $1\sim x-1$ 的相对顺序为 $p_{1\sim x-1}$，我们怎么插入 $x$。

那么先询问 $(p_1,x,p_{x-1})$，如果得到的不为 $x$，说明 $x$ 成为了新的链首/链尾，根据返回的结果选择首/尾插入就好。

否则，说明 $x$ 在 $(p_1,p_{x-1})$ 这条链上，我们二分找到 $x$ 应该插入的位置就好。

这样的复杂度是 $O(n\log_2n)$，感觉上不太可能更优了，所以我们猜测 $20n$ 的限制其实也是 $O(n\log n)$ 级别。

### Part 2：拓展到正解

我们现在会做链的情况了，怎么把链拓展到树？最简单的想法就是直接树链剖分！

仍然是增量构造，但是现在是维护虚树了，我们假设已经得到 $1\sim x-1$ 的虚树，考虑如何插入 $x$。

先预处理出每个点所在重链末尾 $leaf_i$，假设已知 $x$ 在 $rt$ 子树内了，我们怎么去知道 $x$ 应该插到什么位置。

首先如果 $rt$ 已经是叶子了，那么显然 $rt$ 就是 $x$ 的父亲。

否则，类比重链剖分的想法，我们按照子树从大到小的顺序依次询问每一个 $rt$ 儿子 $y$ 的重链末尾，也就是询问 $(rt,leaf_y,x)$，不妨设答案为 $k$，那么以下几种情况：

1. $k$ 是 $rt$

    说明 $x$ 根本就不在 $y$ 子树内，直接下一个。如果已经没有下一个儿子了，说明 $rt$ 就是 $x$ 的父亲，过程结束。

2. $k$ 是 $x$ 自己

    说明 $x$ 应该插在 $(rt,y)$ 中间，直接插进去就好。

3. $k$ 之前不在虚树上

    说明 $k$ 是 $(rt,leaf_y)$ 链上一点，并且 $k$ 是 $x$ 的父亲，用链的方法找到 $k$ 应该插入的位置，再把 $x$ 的父亲设为 $k$。

4. $k$ 之前在虚树上

    我们就知道了 $x$ 在 $k$ 的子树内，再在这个子树内询问就好。注意到我们其实还排除了 $x$ 在 $(k,leaf_y)$ 这条链上，递归成将 $x$ 插到 $k$ 子树的时候不询问 $leaf_y$，做一次常数优化。

每次插入之后 $O(n)$ 重新求重链末尾，时间复杂度是 $O(n^2)$ 的。

再分析一下询问次数，如果一个点是主动插进去的，由于 $deg\le 18$，一个点的交互次数可以视作 $16\times \log_{17} x$。

$16$ 是因为不需要询问父亲和其中一个儿子，最多询问 $16$ 个儿子。而 $\log_{17} x$ 是因为最坏情况下子树大小变为原来的 $1\over 17$，所以至多递归这么多次。

而一个点如果是被动插进去的，那么其代价仅仅是一次二分，所以交互次数是 $\log_2 n$ 的。

分析一下理论上界次数是 123088，但是注意到我们可以随机一个顺序插入，很难卡到最坏情况，事实上这么写已经可以在 37000 次左右通过了。

而进一步的，我们仍然可以加入一个优化，注意到判断 $x$ 在 $rt$ 哪个子树中时，我们没有必要一个一个儿子的询问，而是可以一次性找到两个儿子 $p,q$，然后询问 $(leaf_p,leaf_q,x)$，这样最坏交互次数就应该是 $8$ 次了。

### Part 3：代码

::::info[代码]

```cpp
void Solve(int N);

int Query(int u, int v, int w);
void Bridge(int u, int v);
#include<bits/stdc++.h>
using namespace std;
const int N=2010;
vector<int> a[N];
int n;
int p[N];
mt19937 rd(115464514);
int siz[N],leaf[N];
void dfs(int x)
{
    siz[x]=1;
    for(int to:a[x]) dfs(to),siz[x]+=siz[to];
    sort(a[x].begin(),a[x].end(),[&](int x,int y){return siz[x]>siz[y];});
    if(a[x].empty()) leaf[x]=x;
    else leaf[x]=leaf[a[x][0]];
}
bool book[N];
int fa[N];
int qry(int x,int y,int z){return Query(x-1,y-1,z-1)+1;}
void insert(vector<int> vt,int k)
{
    // cerr<<"insert "<<k-1<<'\n';
    // for(int i:vt) cerr<<i-1<<' ';
    // cerr<<'\n';
    if(vt.size()==2) 
    {
        int x=vt[0],y=vt[1];
        a[x].erase(find(a[x].begin(),a[x].end(),y));
        a[x].push_back(k);
        a[k].push_back(y);
        fa[k]=x,fa[y]=k;
        return ;
    }
    int mid=vt.size()>>1;
    if(qry(vt[0],vt[mid],k)==k) vt.erase(vt.begin()+mid+1,vt.end());
    else vt.erase(vt.begin(),vt.begin()+mid);
    insert(vt,k);
}
void Solve(int N) 
{
    n=N;
    for(int i=2;i<=n;i++) p[i]=i;
    shuffle(p+2,p+n+1,rd);
    for(int i=2;i<=n;i++)
    {   
        dfs(1);int x=p[i];
        if(book[x]) continue;
        int rt=1,ban=0;
        while(a[rt].size())
        {   
            int nxt,k;
            for(int i:a[rt])
            {
                if(leaf[i]==ban) continue;
                k=qry(rt,leaf[i],x),nxt=i;
                if(k!=rt) break;
            }
            if(k==rt) break;
            //否则x在(rt,leaf[nxt])路径上，并且是k的儿子
            if(!book[k]) //k在(rt,leaf[nxt])路径上，并且没有出现过
            {
                vector<int> path;
                for(int y=leaf[nxt];y!=fa[rt];y=fa[y]) path.push_back(y);
                reverse(path.begin(),path.end());
                insert(path,k),rt=k,book[k]=1;
                break;
            }
            rt=k,ban=leaf[nxt];
        }
        if(rt!=x) a[rt].push_back(x),fa[x]=rt;
        book[x]=1;
    }
    for(int i=2;i<=n;i++) 
    {
        int x=fa[i]-1,y=i-1;
        if(x>y) swap(x,y);
        Bridge(x,y);
    }
}
```
