std 的构造很巧妙啊，有类似的想法但没搞出来。于是可以从「**信息**」的角度直接考虑这类问题。

已知每只小白鼠的死或活，一瓶水的信息可以表示为喝了这瓶水的小白鼠的集合。假设没有变异小白鼠，只要任意两瓶水的信息不一样便可以找到毒水。$k$ 只小白鼠对应 $2^k$ 个集合，也就是可以区分 $2^k$ 瓶水。

但当存在一只变异小白鼠时，两瓶水的信息不相同已经不够区分了。假设某只小白鼠喝了 $a$ 没喝 $b$，该小白鼠的活或死分别指示了“$a$ 不是毒药”或“$b$ 不是毒药”。假设不相同的信息数量小于等于 2 时，即对于喝 $a$ 和喝 $b$ 的小白鼠集合 $A$ 和 $B$，$|A \oplus B|=|(A \setminus B)\cup(B \setminus A)| \leq 2$，无法区别这两只（或更少）不同小白鼠中有无变异。毒药如果就是这两瓶水之一，信息则不足以区分。所以对于任意两集合，不同信息数量要大于 2。因为只有一个信息是假的，所以选多数信息所指示的含义即可。

于是问题转换为：从 $\set{1,2,\dots ,k}$ 中能最多选多少个子集，使得对于任意两子集 $A$ 和 $B$，$|A \oplus B|>2$。发现 $k=15$ 的时候，把 $0,1,\dots ,2^k-1$ 代表的集合依次尝试加入判合法就可以加 2048 个；$k=14$ 时这样能加 1024 个；$k=7$ 能加16个。然后就做完了，复杂度是 $O(n2^{\min(k,14)})$。

代码

```cpp
#include<iostream>
#include<cstring>
#include<algorithm>
#include<vector>
#include<cassert>

using namespace std;

const int N=1010;

int n,m;
int st[N],tp;
vector<int> buc[16];
int r[16];

int main()
{
    ios::sync_with_stdio(false);
    cin>>n>>m;
    m=min(m,14);

    for(int i=0;i<(1<<m);i++)
    {
        if(tp>=n) break;
        bool ok=true;
        for(int j=1;j<=tp;j++)
        {
            if(__builtin_popcount(i^st[j])<=2)
            {
                ok=false;
                break;
            }
        }
        if(ok) st[++tp]=i;
    }
    for(int i=1;i<=n;i++)
        for(int j=0;j<m;j++)
            if(st[i]>>j&1)
                buc[j].push_back(i);
    for(int i=0;i<m;i++)
    {
        if(buc[i].size()==0) buc[i].push_back(1);
        cout<<1<<' '<<buc[i].size()<<' ';
        for(int t:buc[i]) cout<<t<<' ';
        cout<<endl;
    }
    cout<<2<<endl;
    for(int i=0;i<m;i++) cin>>r[i],r[i]^=1;
    int now=1;
    for(int i=2;i<=n;i++)
    {
        int x=st[now]^st[i];
        int cnt=0;
        for(int j=0;j<m;j++)
        {
            if(x>>j&1)
            {
                if((st[i]>>j&1)^r[j]) cnt++;
                else cnt--;
            }
        }
        if(cnt<0) now=i;
    }

    cout<<now<<endl;

    return 0;
}
```
