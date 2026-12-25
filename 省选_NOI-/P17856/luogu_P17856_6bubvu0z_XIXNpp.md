题目链接：[[LBA-OI R6 D] 奶龙游戏](https://www.luogu.com.cn/problem/P17856)

读懂题面后发现：对于一种固定的划分，Alice 能赢的轮数会落在一个连续区间内。设她最少能赢 $MinWin$ 场，最多能赢 $MaxWin$ 场。只要 $k$ 落在这个区间内，Alice 就能通过合适的策略恰好赢 $k$ 场，这种划分也就能为当前 $k$ 的答案产生一次贡献。

直接枚举显然不可行。正难则反，对于每个 $k$，先统计有多少种划分不合法，再用总划分数量减去它。最后除以总划分数量（乘逆元），就得到了 Alice 的胜率，不难想到总方案数为 $\binom{2n}{n}$

接下来思考如何快速统计不合法的划分数量。

### 一、把分配方案转化为格路

从 $1$ 到 $2n$ 依次考虑每个数的归属：

- 如果分给 Alice，就向上走一步；
- 如果分给 Bob，就向下走一步。

设一条路径的最低高度为 $mn$，最高高度为 $mx$。由游戏过程的转化可知，Alice 的最少获胜场数等于 $-mn$，而 $n$ 减去她的最多获胜场数等于 $mx$，即
$$MinWin=-mn,n-MaxWin=mx.$$
要求 $MinWin\le k\le MaxWin$，就相当于要求路径不能低于 $-k$，也不能高于 $n-k$。设 $P$ 为一条分配路径，$h_i(P)$ 表示路径 $P$ 走了 $i$ 步后的高度，则合法路径组成的集合为
$$\left\{P\ \middle|\ -k\le h_i(P)\le n-k,\quad \forall\,i\in\{0,1,\ldots,2n\}\right\}.$$
于是不合法路径自然分成两类：
1. 路径曾经到达 $-(k+1)$，说明 Alice 被迫赢的次数超过了 $k$；
2. 路径曾经到达 $n-k+1$，说明 Alice 即使尽量多赢，也无法达到 $k$ 场。
下面分别计算这两类路径的数量。
### 二、路径曾经到达 $-(k+1)$
令 $a=k+1$。我们考虑所有至少到达过一次 $-a$ 的路径。
找到路径第一次到达 $-a$ 的位置，把这部分路径关于直线 $y=-a$ 翻转，后面的路径保持不变。翻转后，起点会从高度 $0$ 变到高度 $-2a$，终点则仍然在高度 $0$。
这个操作是可逆的：对于翻转后的路径，再次找到它第一次到达 $-a$ 的位置并进行同样的翻转，就能恢复原路径。因此，原来的不合法路径与翻转后的路径一一对应。
新路径一共有 $2n$ 步，并且上步数量比下步数量多 $2a$。由此可得，下步数量为
$$n-a=n-k-1.$$
只要确定这些下步出现的位置，整条路径就确定了，所以方案数为
$$\binom{2n}{n+k+1}=\binom{2n}{n-k-1}.$$
也就是说，Alice 最少获胜场数大于 $k$ 的划分方案数共有
$$\binom{2n}{n-k-1}$$

### 三、路径曾经到达 $n-k+1$

这一类情况可以使用完全相同的反射方法。

令 $b=n-k+1$。找到路径第一次到达 $b$ 的位置，将之前的路径关于直线 $y=b$ 翻转。此时，起点会从高度 $0$ 变到高度 $2b$，终点仍保持在高度 $0$。

翻转后的路径仍然与原路径一一对应。新路径中，下步数量比上步数量多 $2b$，而总步数为 $2n$，因此上步数量为
$$n-b=k-1.$$
所以，这类不合法路径共有
$$\binom{2n}{k-1}$$
也就是说，Alice 最多获胜场数小于 $k$ 的划分也有这么多种。

两条临界高度之间相差为 $$(n−k+1)−(−(k+1))=n+2$$，因此不可能有重复计数。

综上，对于每个 $k$，合法划分的数量为

$$
\binom{2n}{n}
-\binom{2n}{n-k-1}
-\binom{2n}{k-1}
$$

代码很简单，时间复杂度 $O(n)$（我习惯 ```std::```，如果影响观感请见谅 qwq）

```cpp
#include<iostream>
#define int long long
const int N=4000010,mod=998244353;
int fac[N],inv[N];
int qpow(int a,int b){
    int res=1;
    while(b){
        if(b&1)res=res*a%mod;
        a=a*a%mod;
        b>>=1;
    }
    return res;
}
void init(){
    fac[0]=1;
    for(int i=1;i<N;i++)fac[i]=fac[i-1]*i%mod;
    inv[N-1]=qpow(fac[N-1],mod-2);
    for(int i=N-2;i>=0;i--)inv[i]=inv[i+1]*(i+1)%mod;
}
int C(int n,int m){
    if(n<m||n<0||m<0)return 0;
    return inv[n-m]*inv[m]%mod*fac[n]%mod;
}
signed main(){
    init();
    int n;
    std::cin>>n;
    int nn=(n<<1);
    int all=C(nn,n);
    int INV=qpow(all,mod-2);
    for(int k=0;k<=n;k++){
        int ans=all-C(nn,n-k-1)-C(nn,k-1);
        ans=(ans%mod+mod)%mod;
        std::cout<<ans*INV%mod<<"\n";
    }
    return 0;
}
```
