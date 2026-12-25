## 前言
[题目传送门](https://www.luogu.com.cn/problem/P6346)，[个人博客](https://www.luogu.com.cn/blog/Hok/solution-p6346)内食用应该不会更佳。

目前的题解大部分都是使用贪心做的，但是大部分题解都未证明贪心的正确性，所以本篇题解补了一份证明。
## 题意分析
首先看题发现 $1\le n\le2\times10^5$，基本已经可以确定要使用线性做法。

再来细看题目，注意到**已经直接认识了社区中的 $a_i$ 个人后，第 $i$ 个人就愿意与 Kevin 交朋友了**，这句话说明了我们可以以 $a_i$ 从小到大排序，如果认识的人数已经能满足 $a_i$，那就肯定能满足任意的 $a_j(j\le i)$。这正满足了使用贪心的基本要求：**无后效性**。

接着很快就可以得出贪心的思路了，对于每一个 $i$，尝试白嫖他，如果剩下的人数已经小于 $a_i$ 了。那就从之前所有人中找出一个最小的花钱与他交朋友。

依照这种方法处理，我们就能知道最多能省多少钱了，用总钱数减去最多能省的钱即为最少钱数。
## 证明
设当前正在考虑 $a_i=x$，$a_i=x$ 的人数为 $tot1$，$a_i<x$ 的人数为 $tot2$，已经买了的人为 $cnt$。

第一个 $a_i>x$，记 $y=a_i$，必然有 $tot1+tot2+cnt\ge y$。

考虑需求量的人：
$$need=x-tot2-cnt$$
$$tot1-need=tot1-x+tot2+cnt=y-x>0$$
所以 $tot1>need$。

所以不用考虑买全部 $a_i=x$，也就是可以白嫖一部分的人。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define ec 50*114514
using namespace std;
int t,n,tot,js;
pair<int,int> a[ec];
priority_queue<int,vector<int>,greater<int> > q;
int read()
{
    char c=getchar();int x=0,f=1;
    while(!isdigit(c)){if(c=='-') f=-1;c=getchar();}
    while(isdigit(c)) x=(x<<1)+(x<<3)+(c^48),c=getchar();
    return x*f;
}
signed main()
{
    t=1;
    while(t--)
    {
        n=read();tot=0;
        for(int i=1;i<=n;i++)
        {
            a[i].first=read(),a[i].second=read();
            tot+=a[i].second;
        }
        sort(a+1,a+n+1);
        int mx=0;
        for(int i=n;i>=1;i--)
        {
            js+=a[i].second;
            q.push(a[i].second);
            if(q.size()>n-a[i].first) js-=q.top(),q.pop();
            mx=max(mx,js);
        }
        printf("%lld\n",tot-mx);
    }
    return 0;
}
```
完结撒花！
