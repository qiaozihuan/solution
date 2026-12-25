## 题目

[P16454](https://www.luogu.com.cn/problem/P16454)

## 分析

题目的限制是第 $i$ 个人不能吃第 $p_i$ 种饼。这个限制比较奇怪：一共有 $n^2$ 张饼，而一个人可以吃其中的 $n^2-n$ 张饼。为了平衡每个人传递的信息量，不妨假设一个人只能吃一种饼。**新的限制是第 $i$ 个人只能吃第 $(p_i+1)\bmod n$ 种饼。**

现在要确定所有人的吃饼顺序。可以发现**一个人必须吃掉自己的第一个专属饼**。因为如果自己一个饼都不吃，那么和自己没来过没有任何区别。而想让别人尽快知道自己来过，吃掉第一个饼是最好的选择。不妨设第 $i$ 个人的第一个专属饼（下文简称“签到饼”）的位置是 $x_i$。

让所有人都得知自己的位置，并使用后续的饼直接传递是不太可能的。但是，第 $i$ 个人知道在自己吃签到饼时：

- **所有满足 $x_j<x_i$，且签到饼被吃掉的人**一定排在自己的前面；
- **所有满足 $x_j<x_i$，且签到饼没被吃掉的人**一定排在自己的后面。

那么，他就可以使用后续的 $n-1$ 张饼来表示其他 $n-1$ 个人里满足 $x_j<x_i$ 的人排在自己的前面还是后面。

可以发现每对人 $(i,j)$ 之间都刚好传递了一次这个信息：

- 当 $x_i<x_j$ 时，第 $j$ 个人可以传递这个信息；
- 当 $x_i>x_j$ 时，第 $i$ 个人可以传递这个信息。

因此观察者就可以通过上述信息来还原所有人的顺序了。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;

namespace 
{
    int n,p,id;
    vector<int>A;
    bool flag[110];
    bool vis[110];
    int pos=-1;

    int get_id(int p,int c)
    {
        if(c<=p)return c-1;
        return c;
    }
    int get_pos(int p,int c)
    {
        if(c<p)return c+1;
        return c;
    }
}

void init(int N,int K,int p,int r) 
{
    n=N; id=(p+1)%n;
    ::p=p;
    return;
}

int strategy(int b,int f,int s) 
{
    A.push_back(s);
    if(f==id)
    {
        pos++;
        if(pos==0)return s;
        if(vis[get_id(id,pos)])return s;
        return 0;
    }
    else 
    {
        if(!flag[f])vis[f]=(s==0);
        flag[f]=1;
    }
    return 0;
}

vector<int>guess(int N,int K,vector<int>F,vector<int>S) 
{
    n=N;
    vector<int>pos(n,-1);
    vector<int>ans(n,0);
    vector<int>cnt(n,0);

    for(int i=0;i<n*n;i++)if(pos[F[i]]<0)pos[F[i]]=i;

    for(int i=0;i<n;i++)
    {
        for(int j=0;j<n;j++)
        {
            if(pos[i]<pos[j])
            {
                vector<int>vec;
                for(int c=0;c<n*n;c++)
                {
                    if(F[c]==j)vec.push_back(S[c]);
                }
                if(vec[get_pos(j,i)]==0)cnt[j]++;
                else cnt[i]++;
            }
        }
    }
    for(int i=0;i<n;i++)ans[cnt[i]]=i;
    for(int i=0;i<n;i++)ans[i]=(ans[i]-1+n)%n;
    return ans;
}
```
