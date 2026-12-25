## 题目分析

首先容易发现选取最优的 $b$ 之后权值变成大的那一半数减去小的那一半数。

其实一种想法就是找最大的那一些数和最小的那一些数凑一凑，但是不好的地方是受到了每个颜色恰好 $k$ 个的限制，这个不太容易调整。

$k=1$ 的时候比较有启发性，你发现每个数要么取最大的（做加的贡献），要么取最小的（做减的贡献）。所以你把所有数的最大的都拎出来，在看看哪些数换成最小的最优秀即可。

这给了我们一个启发：我们优先保证每个颜色选 $k$ 个的限制，然后再调整的尽量优秀。

因此类似地，我们让每个颜色选取最大的 $k$ 个数（我们认为这些全部是加的贡献）。我们需要选取 $\frac{nk}{2}$ 个数改成同样颜色最小的数（贡献也改成减去）。这个其实就是第一次把第 $k$ 大换成第 $1$ 小，第二次是第 $k-1$ 大换成第 $2$ 小，依此类推。于是用一个堆多路归并取前 $\frac{nk}{2}$ 个即可。

接下来是构造轮次，首先我们需要知道一个性质：在上面这种最优的构造中，所有做减贡献的数的绝对值一定比做加贡献的数小。因此我们不需要考虑大小关系，只需要凑够每一轮恰好 $\frac{n}{2}$ 个做加贡献的数和同样多的减贡献的数。你考虑按照颜色来构造，每次把所有轮次按加减的多少排序，然后优先给减多的放做加贡献的数。显然由于总的加贡献的数和做减贡献的数一样多，所以这么摊开一定也可以保证每一轮的一样多。

时间复杂度 $O(nm+nk(\log n+\log k))$，几部分分别是：初始化答案数组、多路归并、构造答案排序的时间。

## 代码 

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
using namespace std;
extern"C" void allocate_tickets(vector<vector<signed> >s);
extern"C" int find_maximum(signed k,vector<vector<signed> >x){
    int n=x.size(),m=x[0].size(),val=0;
    vector<int>positive(n,k),cnt(k,0),rounds(k);
    __gnu_pbds::priority_queue<array<int,2> >q;
    vector<__gnu_pbds::priority_queue<array<int,2> >::point_iterator>p(n);
    vector<vector<signed> >ans(n,vector<signed>(m,-1));
    for(int i=0;i<n;i++){
        for(int j=1;j<=k;j++)
            val+=x[i][m-j];
        p[i]=q.push({-x[i][k-positive[i]]-x[i][m-positive[i]],i});
    }
    for(int tmp=n*k/2;tmp;tmp--){
        auto[contri,id]=q.top();
        val+=contri;
        if(!(--positive[id]))
            q.pop();
        else
            q.modify(p[id],{-x[id][k-positive[id]]-x[id][m-positive[id]],id});
    }
    for(int i=0;i<k;i++)
        rounds[i]=i;
    for(int i=0;i<n;i++){
        sort(rounds.begin(),rounds.end(),[&](int x,int y)->bool{
            return cnt[x]<cnt[y];
        });
        int curid=0;
        for(int j=1,rid;j<=positive[i];j++){
            rid=rounds[curid++];
            ans[i][m-j]=rid,cnt[rid]++;
        }
        for(int j=0,rid;j<k-positive[i];j++){
            rid=rounds[curid++];
            ans[i][j]=rid,cnt[rid]--;
        }
    }
    allocate_tickets(ans);
    return val;
}
```
