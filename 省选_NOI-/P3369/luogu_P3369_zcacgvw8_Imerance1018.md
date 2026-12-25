## Solution

使用 trie 来实现平衡树。

我们发现，通过在一个数的前面加前导 $0$ 将其补成 $8$ 位，就可以将数字的比较大小转换成字符串按字典序比较大小。

所以就等价于维护一个大小为 $10$ 的字符集，支持插入，删除，给值查排名和给排名查值。（求前驱和后继可以使用操作 $3$ 和操作 $4$ 嵌套得到）

我们需要在 trie 的每个子节点上维护 $sz$ 表示以此节点为根的子树权值和。

插入和删除是 trie 的基本操作，在这里不多讲。


对于给值 $x$ 查排名，到第几层就加上连边小于 $x$ 第几位的节点的 $sz$ 和,再走到连边等于 $x$ 第几位的节点，一直到底，最后输出时把答案加 $1$ 即可。

反之，给排名 $x$ 查值，到第几层就累加 $sz$ 和直到和大于 $x$ 为止，然后选定此节点到下一层。

最后要注意：由于可能有负数，所以输入时要把维护的值加上 $10^7$，输出时再减回去。

### Tips

trie 的优点在于思路清晰，好写好调，常数小。

时间复杂度 $O(n\log{n})$，但常数小，跑得很快。

使用普通 trie 空间复杂度较大，为 $O(n\log{W})$，$W$ 为值域，在此题可以通过，但是加强版不行。（当然你可以用压缩 trie 去写来把空间降到 $O(n)$，但是就不如 treap 等平衡树好写了）

## Code
```cpp
//比平衡树简单多了
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+10;
int q,rt,tot,K=100000000;
struct Trie
{
    int val[N][10],sz[N];
    void insert(int x)
    {
        int now=0,tmp=K;
        for(int i=8;i>=0;i--)
        {
            if(!val[now][x/tmp])val[now][x/tmp]=++tot,sz[tot]=0;
            sz[now]++;
            now=val[now][x/tmp];
            x%=tmp;
            tmp/=10;
        }
        sz[now]++;
    }
    void delett(int x)
    {
        int now=0,tmp=K;
        for(int i=8;i>=0;i--)
        {
            sz[now]--;
            now=val[now][x/tmp];
            x%=tmp;
            tmp/=10;
        }
        sz[now]--;
    }
    int query1(int x)
    {
        int now=0,res=0,tmp=K;
        for(int i=8;i>=0;i--)
        {
            for(int j=0;j<x/tmp;j++)if(val[now][j]!=0)res+=sz[val[now][j]];
            if(val[now][x/tmp]==0)break; 
            now=val[now][x/tmp];
            x%=tmp;
            tmp/=10;
        }
        return res+1;
    }
    int query2(int x)
    {
        int now=0,res=0,tmp=K;
        for(int i=8;i>=0;i--)
        {
            int sum=0,pos=0;
            for(int j=0;j<10;j++)
            {
                if(sz[val[now][j]]==0||val[now][j]==0)continue;
                sum+=sz[val[now][j]];
                if(sum>=x)
                {
                    x-=(sum-sz[val[now][j]]);
                    pos=j;
                    break;
                }
            }
            now=val[now][pos];
            res+=pos*tmp;
            tmp/=10;
        }
        return res;
    }
}tree;
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>q;
    while(q--)
    {
        int opt,x;
        cin>>opt>>x;
        if(opt==1)tree.insert(x+K);
        else if(opt==2)tree.delett(x+K);
        else if(opt==3)cout<<tree.query1(x+K)<<"\n";
        else if(opt==4)cout<<tree.query2(x)-K<<"\n"; 
        else if(opt==5)cout<<tree.query2(tree.query1(x+K)-1)-K<<"\n"; 
        else if(opt==6)cout<<tree.query2(tree.query1(x+1+K))-K<<"\n";
    }
    return 0;
}

``````
