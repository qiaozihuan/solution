**本文仅为其余题解的答案 $\le 2$ 证明部分的补充，随机化部分没有证明，如介意请观看其他题解。**

# 题目链接

[P11423 [清华集训 2024] 阿尔塔尔 2](https://www.luogu.com.cn/problem/P11423)

# 解题思路

首先有结论答案一定不超过 $2$，以下是证明：

## $ans=1$：

若存在一个出度为 $n - 1$ 的点，则此时答案为 $1$。

## $ans=2$：

否则设此时最大出度的点的编号为 $u$，则此时必定有集合 $S = \{x \ | \ (x,u) \}$ 和集合 $T = \{x \ | \ (v,x)\}$，其中 $(x,y)$ 表示图上存在一条从 $x$ 连向 $y$ 的边。

由于 $u$ 的出度不为 $n - 1$，因此 $S\neq \empty$，$T \neq \empty$。

下图是一个例子：

![](https://cdn.luogu.com.cn/upload/image_hosting/to3djp95.png)

此时 $u = 1$，$S = \{6,7,8\}$，$T=\{2,3,4,5\}$。

反证法。

我们考虑此时去构造答案 $> 2$ 的情况，此时显然 $T$ 中的所有节点都可以从 $u$ 开始一步走到，所以此时 $T$ 的节点连向 $S$ 都会使得 $S$ 中被连向的点无法满足要求，所以此时显然要满足 $S$ 中至少有一个节点 $w$ 连向 $T$ 中的所有节点，此时一定满足 $deg_w > deg_u$。

大概如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/bggmob3u.png)

因此假设不成立，该结论成立。

于是我们做完了这个题，剩下的直接随机化即可，次数大概在 $2n$ 次左右，且可以证明方差不大，因此可以通过此题。

# 参考代码

```cpp
int altar(int n)
{
    vector<ll>v,now;
    forl(i,1,n)
        v.pb(i);
    while(v.size()>1)
    {
        random_shuffle(v.begin(),v.end());
        now.clear();
        ll x=v.back();
        v.pop_back();
        for(auto j:v)
            if(!sense(x,j))
                now.pb(j);
        if(!now.size())
            return x;
        swap(v,now);
    }
    return v[0];
}
```
