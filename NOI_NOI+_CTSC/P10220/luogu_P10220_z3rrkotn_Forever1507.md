久违的写一篇题解纪念送走我今年省选的题目。

字典序类问题存在按位贪心的常规思路，这里我们考虑动态规划，设 $f_{i,j}$ 表示在以 $i$ 为根节点的子树中，Alice 要使得 Bob 走到的第一个叶子的符文不小于 $j$ 的最小花费。

状态数明显是 $4^n$ 的，但是我们先不急，考虑这个 $75$ 的暴力。

下文中的 $ls,rs$ 指 $u$ 的左右儿子。

考虑转移方程 $f_{u,i}=f_{ls,i}+\min(w_{cur},f_{rs,i})$，容易发现要求左边也为 $i$ 是显然易见的，毕竟你无法限制 Bob 先往右边走，然后对于右边的子树就是锁掉左边和强制右边也至少为 $i$ 取较小值了。

考虑在拥有 $f$ 数组的情况下如何输出方案。我们模拟 Bob 在树上移动的过程，用函数 `print(u,k)` 表示 Bob 位于 $u$，Alice 还剩 k 的能量时的情况。同时将函数返回值设计为在当前子树中花掉的代价。

具体来说，我们可以先二分找到最大的数 $i$ 使得 $f_{u,i}\le k$，那么 Bob 在当前状态下走到的第一个叶子就钦定为必然是 $i$ 了，然后分类：
1. 如果 $i$ 在 $u$ 的右子树中，那么就肯定不能锁左边，直接走就行了。
2. 如果在左边，先求出往左走的答案 `print(ls,k-min(w[cur],f[rs][i]))`，这个是无论如何操作都无法规避掉的代价。

对于在左边的情况继续细分。考虑到当前如果锁掉对答案又没有影响白白浪费魔力肯定亏炸，那么就是说如果不锁掉会让左子树答案变化才会锁。

更直白一点，如果我直接分别往左右走魔力不够，也就是 `print(ls,k-min(w[cur],f[rs][i]))+f[rs][i]>k` 的情况下，我才会锁掉左边，这样右边在当前这一位上不存在限制，状态也就合法了。由于你前面二分过了也就不用但是放不放都不合法的情况。

判断好锁不锁之后直接走就可以了，代码不难写，但是作为 $75$ 的部分分性价比不低。

考虑优化。注意到一棵子树并不存在所有的叶子节点，那么只要把自己子树内的叶子考虑到就可以了，这个总状态是 $2^nn$ 的，如果优化掉转移就能够通过了。

我们以 `vector` 的形式记录 $f$ 和子树内的叶子节点，后者暴力合并正确性显然，前者也只是分别考虑左右子树的叶节点，在另一颗子树中 `lower_bound` 一下即可。（详细解释一下就是钦定一个位置作为最小值然后二分出对面子树的合法位置），然后动态规划的部分就解决了。

输出的部分其实也是一样的，把原来直接表示后缀的 $f$ 改成二分一下就可以了。时间复杂度两只 $\log$，可以通过。

注意一下 `lower_bound` 的时候 **一定要判对面的整棵子树都小于待查找的值的情况**，不然挺容易挂的。

虽然分析很复杂，但是代码出乎意料的好写：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int T,n,k,m;
const int N=2e5+5;
int w[N],q[N<<1];
vector<int>f[N],id[N];
int pos[N];
#define ls (cur<<1)
#define rs (cur<<1|1)
void dfs(int cur){
    if(cur>=m){
        f[cur].push_back(0);
        id[cur].push_back(q[cur]);
        return;
    }
    dfs(ls);dfs(rs);
    id[cur]=id[rs];
    for(int i=0;i<id[ls].size();++i)id[cur].push_back(id[ls][i]);
    sort(id[cur].begin(),id[cur].end());
    for(int i=0;i<id[cur].size();++i)pos[id[cur][i]]=i;
    f[cur].resize(id[cur].size());
    for(auto &i:f[cur])i=1e18;
    for(int i=0;i<f[ls].size();++i){
        if(id[rs].back()>=id[ls][i])
        f[cur][pos[id[ls][i]]]=f[ls][i]+min(w[cur],f[rs][lower_bound(id[rs].begin(),id[rs].end(),id[ls][i])-id[rs].begin()]);
        else
        f[cur][pos[id[ls][i]]]=f[ls][i]+w[cur];
    }
    for(int i=0;i<f[rs].size();++i){
        if(id[ls].back()>=id[rs][i])
        f[cur][pos[id[rs][i]]]=min(w[cur],f[rs][i])+f[ls][lower_bound(id[ls].begin(),id[ls].end(),id[rs][i])-id[ls].begin()];
    }
}
int print(int cur,int K){
    if(cur>=m){
        cout<<q[cur]<<' ';
        return 0;
    }
    int lt=-1,rt=id[cur].size();
    while(lt+1<rt){
        int mid=lt+rt>>1;
        if(f[cur][mid]<=K)lt=mid;
        else rt=mid;
    }
    int tmp=0;
    auto pos=lower_bound(id[rs].begin(),id[rs].end(),id[cur][lt]);
    if(pos!=id[rs].end()&&id[rs][pos-id[rs].begin()]==id[cur][lt]){
        tmp=print(rs,K-f[ls][lower_bound(id[ls].begin(),id[ls].end(),id[cur][lt])-id[ls].begin()]);
        tmp+=print(ls,K-tmp);
    }
    else{
        if(pos==id[rs].end())tmp=print(ls,K-w[cur]);
        else tmp=print(ls,K-min(w[cur],f[rs][lower_bound(id[rs].begin(),id[rs].end(),id[cur][lt])-id[rs].begin()]));
        if(pos==id[rs].end()||tmp>K-f[rs][pos-id[rs].begin()])tmp+=w[cur];
        tmp+=print(rs,K-tmp);
    }
    return tmp;
}
void work(){
    cin>>n>>k;
    m=(1<<n);
    for(int i=1;i<=m*2;++i)f[i].clear(),id[i].clear(),pos[i]=0;
    for(int i=1;i<m;++i)cin>>w[i];
    for(int i=m;i<2*m;++i)cin>>q[i];
    dfs(1);
    print(1,k);
    cout<<'\n';
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>T;
    while(T--)work();
    return 0;
}
```
虽然好像有归并排序的清新做法，但是我对这种相对抽象的东西脑子一直转不过弯，就用这种相对暴力很多的东西了（？
