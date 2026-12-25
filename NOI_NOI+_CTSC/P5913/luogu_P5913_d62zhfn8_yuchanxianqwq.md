## 问候

失礼了，没有问候。

## 析

### 思路概要

有显而然之的思路。

::::success[可能并不是这样显然]

大小为 1 的集合是合法的。

从全局往下，维护数次充分的分治。

如果我们废过，就立马停止这次递归。

一次充分的分治是指对当前集合进行一个划分，使得各个子集都可以通过操作一合并起来，而且各个子集都不能分为两个合法子集。而后对当前集合进行一个划分，使得各个子集都可以通过操作二合并起来，而且各个子集都不能分为两个合法子集。若第一遍和第二遍**均只**划分成了一个子集，就说明我们废了。

如果我们没有废，然后对每一个子集递归处理。

我们一直没有废，全局就一定是合法的。

::::

### 证明思路

先说答案的正确性。即充分的分治唯一。

::::success[为啥子我不明白]

以操作一为例。反证。例如有三个不交集合 $A$，$B$，$C$，满足 $AB$ 与 $C$ 为充分的分治，$CB$ 与 $A$ 亦为充分的分治。

即 $AB$ 与 $C$ 无边，$CB$ 与 $A$ 亦无边。也就是说三个集合两两无边。真正充分的分治是 $A$ 与 $B$ 与 $C$。与题设不符。

其余的充分的分治不唯一的情况也是大同小异，只不过是链式的，同样的证伪方法。

::::

### 时间复杂度分析

再说时间的正确性。

::::success[敲黑板（画星星）]

:::info[析 1]
第一种操作的分治是说，对于原图的连通块，我们会把它们一个一个地划出来。显然是 $O (curn + curm)$ 的。
:::
:::info[析 2]
第二种操作的分治是说，对于补图的连通块，我们会把它们一个一个地划出来。考虑那些新增一个点后在原图中连边不满的连通块，肯定和这个点合并。

我们不停地新增点。用一条原图中新增点与固有块连接的任意一条边来支付这一代价：新增点与该固有块在原图中连边恰满。

我们用并查集至多 $n - 1$ 次合并中的一次来支付这一代价：新增点与该固有块在原图中连边不满。
:::

然后是 $O (curn + curm)$ 的。

但是分治次数炸炸炸，总时间也炸炸炸。

考虑使用中庸平衡的思路。

注意到 $curn \ge \sqrt {m}$。不然你这图好稠密。不用重边我画不出来。

如果只用操作二分成了一条链亦减少了 $curn - 1$ 条边（以后分治不必再考虑），其余的减少的边只可能愈益多了呀！

分治次数 $O (\sqrt {m})$。
::::

## 码

::::info[Code.]

```cpp
#include<bits/stdc++.h>
#define int long long
#define y1 qht_yjx
#define hash ZhaoAk
#define maxn 10005
#define endl "\n"
#define nullptr 0
#define I ios::sync_with_stdio (nullptr);
#define AK cin.tie (nullptr);
#define CSP cout.tie (nullptr);


using namespace std;


int n ,m ,flag ,cnt[maxn];


struct BCJ
{
    int fa[maxn] ,siz[maxn];

    void init (vector <int> vec)
    {
        for (int x : vec)
            fa[x] = x ,siz[x] = 1 ,cnt[x] = 0;
        return ;
    }

    int find (int x)
    {
        return (fa[x] == x) ? x : (fa[x] = find (fa[x]));
    }

    void merge (int x ,int y)
    {
        int fx = find (x) ,fy = find (y);
        if (fx == fy)
            return ;
        if (siz[fx] < siz[fy])
            swap (fx ,fy);
        siz[fx] += siz[fy];
        fa[fy] = fx;
        // cnt[fx] += cnt[fy];
        return ;
    }

} s;


bool bel[maxn];


vector <int> vec[maxn];


void adde (int u ,int v)
{
    if (u < v)
        swap (u ,v);
    vec[u].push_back (v);
    return ;
}


void brkdwn (vector <int> v)
{
    if (flag == 1)
        return ;
    if (v.size () <= 1)
        return ;
    
    s.init (v);
    for (int x : v)
        bel[x] = 1;
    for (int x : v)
        for (int y : vec[x])
            if (bel[y])
                s.merge (x ,y);
    for (int x : v)
        bel[x] = 0;
    
    int block_num = 0;
    for (int x : v)
        block_num += (int) (s.fa[x] == x);
    if (block_num > 1)
    {
        unordered_map <int ,vector <int> > mp;
        for (int x : v)
            mp[s.find (x)].push_back (x);
        for (int x : v)
        {
            if (s.find (x) == x)
                brkdwn (mp[x]);
        }
        return ;
    }
    
    s.init (v);
    for (int i = 1 ;i <= n ;i ++)
        bel[i] = 0;
    for (int x : v)
        bel[x] = 1;
    for (int x : v)
        cnt[x] = 0;
    vector <int> tar;
    for (int x : v)
    {
        vector <int> cur;
        for (int y : tar)
            cnt[y] = 0;
        for (int y : vec[x])
            if (bel[y])
                cnt[s.find (y)] ++;
        for (int y : tar)
        {
            if (cnt[y] != s.siz[y])
                s.merge (x ,y);
            else
                cur.push_back (y);
        }
        cur.push_back (s.find (x));
        tar = cur;
    }
    for (int x : v)
        bel[x] = 0;
    
    block_num = 0;
    for (int x : v)
        block_num += (int) (s.fa[x] == x);
    if (block_num > 1)
    {
        unordered_map <int ,vector <int> > mp;
        for (int x : v)
            mp[s.find (x)].push_back (x);
        for (int x : v)
        {
            if (x == s.find (x))
                brkdwn (mp[x]);
        }
        return ;
    }
    
    flag = 1;
    
    return ;
}


void Gogogo ()
{
    cin >> n >> m;
    for (int i = 1 ;i <= n ;i ++)
        vec[i].clear () ,bel[i] = 1;
    for (int i = 1 ;i <= m ;i ++)
    {
        int u ,v;
        cin >> u >> v;
        adde (u ,v);
    }
    
    vector <int> vec;
    for (int i = 1 ;i <= n ;i ++)
        vec.push_back (i);
    
    flag = 0;
    brkdwn (vec);
    
    if (flag == 0)
        cout << "TAK" << endl;
    else
        cout << "NIE" << endl;

    return ;
}


signed main()
{
	I AK CSP

    int T;
    cin >> T;

    while (T --)
        Gogogo ();
        
	return !!!!! ("ShZhao" && "SHzhao");
}
//Code by Lyyq.
//wage.

```


::::
