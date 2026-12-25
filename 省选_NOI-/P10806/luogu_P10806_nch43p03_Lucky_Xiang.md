## 题目

[P10806](https://www.luogu.com.cn/problem/P10806)

## 分析

首先第一步肯定是二分。题意转化为了判断洒水范围 $K$ 能不能覆盖所有的花。

然后可以从左到右依次考虑每一个洒水器。在考虑第 $i$ 个洒水器时，需要**依次完成**以下目标：

1. 目标一：覆盖处于 $s_i$ 及其左侧的所有花。 
2. 目标二：对于 $s_i$ 右侧的部分，需要尽可能长地向右覆盖。

注意这两个目标都是在**只使用**前 $i$ 个洒水器的前提下完成的。

接着需要讨论一下洒水器 $i$ 朝哪个方向。假设在只使用前 $i-1$ 个洒水器的情况下，已经达到了最优结果。这时最左侧未被覆盖的花处于位置 $f_j$。

1. 情况一：如果 $f_j<s_i-K$，则一定无解。前 $i-1$ 个洒水器已经尽可能向右覆盖了，但是依然无法覆盖 $f_j$。而洒水器 $i$ 无法向左覆盖 $f_j$，说明 $s_i$ 及右侧的所有洒水器也都无法覆盖 $f_j$。
2. 情况二：如果 $s_i-K\le f_j<s_i$，则洒水器 $i$ **必须向左覆盖**。因为前 $i-1$ 个洒水器已经尽可能向右覆盖了，如果洒水器 $i$ 向右覆盖，则 $f_j$ 无法被覆盖。

    注意这里只考虑第 $1\sim i$ 个洒水器，所以不需要考虑第 $i+1\sim n$ 个洒水器向左覆盖，导致第 $i$ 个洒水器向右覆盖的情况。
3. 情况三：如果 $f_j\ge s_i$，则洒水器 $i$ 一定向右覆盖。因为它向左无法新覆盖任何花。

但是这样并没有做完。在第二种情况下，目标二还可以达到更优解。

容易发现如果洒水器 $u$ 属于情况二，则它一定新覆盖了一些花。不妨设新覆盖的花中**最左侧**的花在位置 $\text{pre}_u$。（注意只有**朝向左侧**的洒水器才有 $\text{pre}_u$）

对于属于情况二的洒水器 $i$，如果能找到一个洒水器 $u$，使得 $\text{pre}_u\ge s_i-K$，则洒水器 $u$ 一定可以被转向到右侧，来覆盖右侧更远的范围。可以发现 $u$ 只有可能是 $i-1$：

1. 如果洒水器 $i-1$ 是情况三，则它向左转向只会导致右侧范围减小。而洒水器 $1\sim i-2$ 即使转向到右侧，也无法比洒水器 $i-1$ 在右侧的范围更大。
2. 如果洒水器 $i-1$ 是情况二，则只将它向右转向一定最优。因为 $\text{pre}_u$ 是单调增大的，洒水器 $i-1$ 最容易达成 $\text{pre}_u\ge s_i-K$ 的条件；并且洒水器 $i-1$ 比前面其他洒水器向右覆盖的范围更大。

不需要担心洒水器 $1\sim i-1$ 的最优解是将洒水器 $i-2$ 向右转向的情况。因为 $\text{pre}_{i-1}\ge s_i-K$，只需要将洒水器 $i$ 向左覆盖，洒水器 $i-1$ 向右覆盖，再拼接洒水器 $1\sim i-2$ 的最优解，即可得到洒水器 $1\sim i$ 的最优解。

求出最优解对应的方案是简单的。按照上面一段的思路进行动态维护，或者在最后从右往左倒序还原都可以。总时间复杂度 $O(n\log V)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mn=100010;
const int inf=1e9;
int n,m;
int s[mn],f[mn];
int ans[mn],ans0[mn];
int pre[mn];
bool check(int K)
{
    int j=1;
    for(int i=1;i<=n;i++)
    {
        pre[i]=inf;
        ans[i]=ans0[i]=-1;
    }

    for(int i=1;i<=n;i++)
    {
        if(j>m)return 1;
        if(f[j]<s[i]-K)return 0;

        if(f[j]<s[i])
        {
            ans[i]=ans0[i]=-1;
            pre[i]=f[j];
            while(j<=m && f[j]<=s[i])j++;

            if(ans[i-1]==-1 && pre[i-1]>=s[i]-K)
            {
                ans[i-1]=1; ans[i-2]=ans0[i-2];
                while(j<=m && f[j]<=s[i-1]+K)j++;
            }
        }
        else
        {
            ans[i]=ans0[i]=1;
            while(j<=m && f[j]<=s[i]+K)j++;
        }
    }
    return j>m;
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++)cin>>s[i];
    for(int i=1;i<=m;i++)cin>>f[i];

    if(!check(inf))
    {
        cout<<"-1"<<endl;
        return 0;
    }

    int L=0,R=inf,K=inf;
    while(L<=R)
    {
        int mid=(L+R)/2;
        if(check(mid))
        {
            K=mid;
            R=mid-1;
        }
        else L=mid+1;
    }
    check(K);
    cout<<K<<endl;
    for(int i=1;i<=n;i++)cout<<((ans[i]<0)?'L':'R');
    cout<<endl;
    return 0;
}
```
