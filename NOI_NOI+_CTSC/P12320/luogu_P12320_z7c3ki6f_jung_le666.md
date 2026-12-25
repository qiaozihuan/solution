# 题意

给定一个序列，若干位置未知，求有几种序列满足这是一个树的合法按照 $dfn$ 来排序的 $dep$ 序列。  
$n\le 10^6$。

# 做法

首先发现原题意与以下题意充要：

>给定一个序列，若干未知位置，要求 $a_1=0$，且 $1\le a_i\le a_{i-1}+1(i\ge 2)$。问有几个合法序列。

:::info[显然的，没有必要的]
充分性：  
>如果满足这个条件，那么我们一定可以还原回一棵树。  
我们采用归纳法，证明每个点都可以在树上还原出一条从根到该点的路径。
>
>第一个数显然的。
>
>之后如果 $i=k$ 时合法，由于 $i$ 的链上 $dep$ 连续，覆盖了 $0\sim a_i$ 的所有 $dep$，而 $0\le a_{i+1}-1\le a_i$，所以我们总能找到一个在 $i$ 的链上且 $dep=a_{i+1}-1$ 的点，然后以此为 $i$ 的父亲搞出一条新链。  
>所以，每个点都可以这样构造出一个链，换言之，确定 $fa$，从而造出一棵合法树。

必要性：  

>1. 显然根节点的 $dep=0$，所以 $a_1=0$。
>2. 显然非根节点的 $dep\neq 0$，所以 $a_i>0(i>1)$。
>3. 每个节点最多比上个节点的 $dep$ 多一，故 $a_i\le a_{i-1}+1(i>1)$

所以充要了。
:::

$a_1$ 可以直接改，然后发现已填的位置把序列切成了几块。已填部分的合法性是简单易判的，所以我们只考虑每个极长 $-1$ 段；且每个点的约束只与前一个数相关，所以我们只要考虑每个段的**第一个数之前和最后一个数之后的那个已填数**是多少即可。

换言之，解决如下问题：  
有 $N$ 个 $-1$ 组成一个极长段，上下一个元素分别为 $A,B$。求方案数。

我们可以画个图。大概长这样：  
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/9vvi0pnv.webp)

每一个点可以往左，表示减一；可以往右上，表示 $a_i+1$ 的上界。最后每一行的最左边走到的节点，也就是右上走的点，表示这个位置取的值。最左边一列为 $1$。  
这个图很熟啊，这不就是[隔壁骗我呢](https://www.luogu.com.cn/problem/P3266)吗。于是我们也一样给他斜过来。

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/3jp3me31.webp)

好，于是这个就变成反射容斥啦。  
不妨令红点坐标是 $(0,B)$，绿点指向的点坐标是 $(N,N+A+1)$，左下有一个 $y=x$ 的界限，红点反射过来是 $(B,0)$。
于是很快就可以得到答案是

$$
\binom{2N+A-B+1}{N}-\binom{2N-B+A+1}{N-B}
$$

段和段之间是独立的，把所有段的答案乘起来就结束了！

注意，最后一段如果接到末尾，那么令 $B=1$。

# 实现

```cpp
#include <bits/stdc++.h>
#define ll long long
#define db long double
#define mod 1000000007
#define pii pair<ll,ll>
#define vec vector<ll>
using namespace std;

ll max(ll a,ll b){return (a<b?b:a);}
ll min(ll a,ll b){return (a>b?b:a);}

ll ksm(ll a,ll d){
    ll ans=1;
    for(;d;d>>=1){
       if(d&1)ans=ans*a%mod;
       a=a*a%mod;
    }
    return ans;
}

ll n,a[1000005],jc[2000005],ny[2000005],ans,t1,t2,t3;

ll zhs(ll a,ll b){
    if(a-b<0 || a<0 || b<0)return 0;
    return jc[a]*ny[b]%mod*ny[a-b]%mod;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    jc[0]=1;for(int i=1;i<=2000000;i++)jc[i]=jc[i-1]*i%mod;
    ny[2000000]=ksm(jc[2000000],mod-2);for(int i=2000000;i>=1;i--)ny[i-1]=ny[i]*i%mod;
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
    }
    a[n+1]=1;
    if(a[1]==-1)a[1]=0;
    ans=(a[1]==0?1:0);
    for(int i=2;i<=n;i++){
        if(a[i]==0)ans=0;
        if(a[i]!=-1 && a[i-1]!=-1 && a[i]>a[i-1]+1)ans=0;
    }
    for(int i=1;i<=n;i++){
        if(a[i]!=-1){
            t1=a[i];
        }else{
            t2=t3=0;
            while(a[i]==-1){
                t2++;i++;
            }
            t3=a[i];
            //(0,1),(1,2)
            ans=ans*(zhs(2*t2+t1-t3+1,t2)-zhs(2*t2+t1-t3+1,t2-t3)+mod)%mod;
            t1=t3;
        }
    }
    cout<<ans<<'\n';
    return 0;
}
```

# 如果你不会反射容斥

![](https://cdn.luogu.com.cn/upload/image_hosting/15wlqu3r.webp)

这里只是概述一下，详细的请自行学习。

首先从一个点到达另一个点是简单的，就是总步数里面挑出来几个变成横的，其他是竖的，方案数是 $\binom{|x_A-x_B|+|y_A-y_B|}{|x_A-x_B|}$。

然后？我们如果碰到了那条线，那么就把第一次碰到处沿线**翻折**一下。于是，不合法的就是从原起点到**沿线翻折后的终点**的方案数！  
翻折的这一下就是反射容斥名字的由来。

然后就好了，总方案数减去不合法方案数即可。
