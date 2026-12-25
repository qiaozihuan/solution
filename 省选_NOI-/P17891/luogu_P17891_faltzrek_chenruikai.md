## 解
根据需要求每一个根对应的结果，容易想到这里需要使用**换根 DP** 进行求解。根据种类数只有 6 个，可以想到使用**状态压缩**表示集合。

### 单个根的解法
首先考虑根不换的情况下如何解决。

我们的目标是使每一路主枝干所包含的种类的集合相同。

记 $nleaf_i$ 表示由第 $i$ 个点为叶子节点的主枝干的非叶子节点种类集合，$nleaf_{all}$ 表示所有非叶子节点形成的种类集合，$kind_i$ 表示节点 $i$ 的种类集合。

容易发现，$\forall s \supset nleaf_{all},\exist kind_i,nleaf_i \cup kind_i=s$。即，通过“施法”，主枝干的种类集合可以和任意一个包含了 $nleaf_{all}$ 的集合相同。证明比较简单，大概就是 $nleaf_i \subset nleaf_{all}$ 所以在叶子节点中缺什么补什么就行。

反过来，如果一个集合不包含 $nleaf_{all}$，那么它也一定不会是最终相等的集合。这是由于 $nleaf_{all}$ 是不变的。

由此，我们可以枚举每一个包含了 $nleaf_{all}$ 的集合，判断哪些有多少 $nleaf_i\cup kind_i$ 不等于当前枚举的集合，取最小，就是答案。

这里有一个小优化，就是累加可以变成总叶子节点数减去符合条件的数目。

现在解决，$nleaf_i\cup kind_i$ 按照种类统计数目的问题。记 $cnt_{i,kind}$ 为对于子树 $i$，种类集合为 $kind$ 的主干枝的数目。我们的目标就是要算出每一个 $cnt_{i,kind}$。

易得，
$$
cnt_{pos,kind}=\sum_{j\mid j\cup kind_{pos}=kind}\sum_{i \in son_{pos}}cnt_{i,j}
$$
这个比较容易理解，没有什么好说的。

根据这个公式递推就可以得到 $cnt_{i,j}$ 了。

现在我们根据前面的做法，就可以解决单个根的问题了。

### 换根
换根最难解决的就是将一个根维护我们的 $cnt_{i,j}$。

容易发现，当我们把一个根节点转移到它的子节点时，只需要把原根节点中的该儿子节点的贡献减去，就得到了新的根下子树的信息 $cnt_{i,j}$，而新的根只需要把这个儿子重新加进来就行了（不要像我一样把该节点全部的儿子都重新统计了一遍，会在第 14 个点 TLE）。

然后我们就解决了。

## CODE
`TranRoot` 表示将根转换的函数。`UpdatePos_Bef` 表示将一个儿子加入它的父节点。`leave_cnt` 是叶节点的数量。`unleave_res` 就是上文中的 $nleaf_{all}$。其他应该比较好理解。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define MAXN 200005
#define MAX_KIND 6
#define UNCLEAR -1
int qread()
{
    int res = 0;char ch = getchar();
    for(;ch < '0' || ch > '9';ch = getchar());
    for(;ch >= '0' && ch <= '9';ch = getchar())
        res = res * 10 + ch - '0';
    return res;
}
struct point_t
{
    vector <int> nextpos;
    int kind , res;
    int cnt[1 << MAX_KIND];
};
int pointnum , kindnum;
int inp[2];
point_t point[MAXN];
int unleave_res , leave_cnt;
void addedge(int pos1 , int pos2)
{
    point[pos1].nextpos.push_back(pos2);
    point[pos2].nextpos.push_back(pos1);
}
void UpdatePos_Bef(int pos , int befpos) // add befpos to pos
{
    if(point[pos].nextpos.size() == 1)
    {
        memset(point[pos].cnt , 0 , sizeof(point[pos].cnt));
    }
    for(int i = 0;i < (1 << MAX_KIND);i++)
    {
        point[pos].cnt[i | point[pos].kind] += 
            point[befpos].cnt[i];
    }
}
void Config(int pos , int fapos)
{
    if(point[pos].nextpos.size() != 1)
        unleave_res |= point[pos].kind;
    else leave_cnt++;
    if(point[pos].nextpos.size() == 1 && fapos != UNCLEAR)
    {
        memset(point[pos].cnt , 0 , sizeof(point[pos].cnt));
        point[pos].cnt[point[pos].kind] = 1;
        return;
    }
    memset(point[pos].cnt , 0 , sizeof(point[pos].cnt));
    for(int nextpos : point[pos].nextpos)
    {
        if(nextpos == fapos)continue;
        Config(nextpos , pos);
        UpdatePos_Bef(pos , nextpos);
    }
}
void ComputeRes(int pos)
{
    point[pos].res = leave_cnt;
    if(point[pos].nextpos.size() == 1)leave_cnt--;
    for(int i = 0;i < (1 << MAX_KIND);i++)
        point[pos].res = min(point[pos].res , leave_cnt - point[pos].cnt[i | unleave_res]);
    if(point[pos].nextpos.size() == 1)leave_cnt++;
}
void TranRoot(int frompos , int endpos)
{
    for(int i = 0;i < (1 << MAX_KIND);i++)
    {
        point[frompos].cnt[i | point[frompos].kind] -= 
            point[endpos].cnt[i];
    }
    if(point[frompos].nextpos.size() == 1)
    {
        point[frompos].cnt[point[frompos].kind] = 1;
    }
    UpdatePos_Bef(endpos , frompos);
}
void Solve(int pos , int befpos)
{
    ComputeRes(pos);
    for(int nextpos : point[pos].nextpos)
    {
        if(nextpos == befpos)continue;
        TranRoot(pos , nextpos);
        Solve(nextpos , pos);
        TranRoot(nextpos , pos);
    }
}
int main()
{
    pointnum = qread();kindnum = qread();
    for(int i = 0;i < pointnum - 1;i++)
    {
        inp[0] = qread() - 1;inp[1] = qread() - 1;
        addedge(inp[0] , inp[1]);
    }
    for(int i = 0;i < pointnum;i++)
    {
        inp[0] = qread();
        while(inp[0]--)
        {
            inp[1] = qread() - 1;
            point[i].kind |= (1 << inp[1]);
        }
    }
    Config(0 , UNCLEAR);
    Solve(0 , UNCLEAR);
    for(int i = 0;i < pointnum;i++)
        printf("%d " , point[i].res);
    puts("");
    return 0;
}
```
（这里失去了一句话）。
