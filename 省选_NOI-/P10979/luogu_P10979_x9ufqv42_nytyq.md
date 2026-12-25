## 算法

DP，斜率优化。

## 思路

这里列状态转移方程的时候有一个特点，叫做费用提前计算。为了清晰辨明，$c_i$ 为未经前缀和优化的数组，$t_i$ 同理，反之，$C_i$ 为经前缀和优化的数组，$T_i$ 同理。

如果以 $j(0 \le  j \le i)$ 作为这个批次的左端点，则 $i$ 一定是这个批次的右端点。因为此序列需要启动时间 $s$，容易考虑到 $s$ 对后面的所有时间都有影响。但是此时式子会连续区间求和，则有 $C_i=\sum_{i=1}^n c_i$，$T_i=\sum_{i=1}^{n} t_i$，则启动的代价为 $s\times(C_n-C_j)$，此序列考虑贡献为 $(C_i-C_j)\times T_i$。

则可以列出转移方程：

$$
\displaystyle f_i=\min_{0 \le j < i} \left\{f_j+(C_i-C_j)T_i+s(C_n-C_j)\right\}
$$

显然转移的时间复杂度为 $O(n^2)$。

考虑优化。

则~~化简~~式子为:

$$
\displaystyle 
f_i=\min_{0 \le j < i} \left\{f_j+C_iT_i-C_jT_i+s(C_n-C_j)\right\}
$$ 

设 $j$ 如果是当前的最优转移点，进一步移项化简为:

$$
f_j=(T_i+s)C_j+(f_i-C_iT_i+sC_n)
$$

这个式子有点像 $y=kx+b$，则 $f_j$ 对应的是 $y$，$C_j$ 对应的是 $x$，考虑到建立一个直角坐标系看可不可以进一步优化：

则坐标系的 $x$ 为 $C_j$，$y$ 为 $f_j$。（这里不理解没关系，我刚开始也不理解，后来总结出一个规律，如上，一定正确。）

那么可以建立出这样一个直角坐标系：

![123](https://cdn.luogu.com.cn/upload/image_hosting/cdhf6h7w.png)

则我们会有一些点分散在其中：

![123](https://cdn.luogu.com.cn/upload/image_hosting/y2whwazo.png)

因为我们的 $f_i$ 要求的最小值，这 $y=kx+b$ 中的 $b$ 要取最小值，因为 $b=f_i-C_iT_i+sC_n$，其中 $C_iT_i+sC_n$ 为常数，若 $b$ 越小，则 $f_i$ 一定越小。

容易发现对于不同的斜率 $k$，其取得 $b$ 最小的点一定是这些比较靠下的点，如下图：

![123](https://cdn.luogu.com.cn/upload/image_hosting/lsao511n.png)

这个东西和[凸壳](https://baike.baidu.com/item/%E5%87%B8%E5%A3%B3/6761501)很像，我们的转移点一定是在这个凸壳上面取。

比如说有一个直线 $y=k_1x+b_1$，其与凸壳相切为这个样子：

![123](https://cdn.luogu.com.cn/upload/image_hosting/vyqe360e.png)

则一定可以判定 $\text{hh}$ 不是转移点的不等式为：

$$
k_1 \ge \text{slope}(hh,hh+1)
$$

其中 $\text{slope}(j,i)$ ，其中 $j < i$，为如下式子计算（其实就是计算斜率）：

$$
\text{slope}(i,j)=\frac{f_i-f_j}{C_i-C_j}
$$

为什么可以这样算斜率呢？

因为根据斜率公式 $\Delta k=\displaystyle \frac{\Delta y}{\Delta x}$，而在这个直角坐标系中，$x$ 为 $C_j$，$y$ 为 $f_i$。

但是可以发现一个问题，对于两个数 $i$ 和 $j$，有 $i>j$，则一定有 $k_i>k_j$，其中 $k_q$ 为 $q$ 点的对应直线的斜率。

那么我们得到一个结论：斜率一定单调递增。

根据结论，证明使用**斜率筛掉一些点对后面的转移没有影响**这样的做法是对的：

当我们的 $j$ 已经把一些点都筛掉了，则 $i>j$，有 $k_i>k_j$，那么都会被 $k_j$ 筛掉，到 $k_i$ 一定也会被筛掉。

证毕。

那我们再来考虑插入节点 $i$ 至凸壳。

![123](https://cdn.luogu.com.cn/upload/image_hosting/59i08nxt.png)

我们很容易发现：

$$
\text{slope}(\text{tt},\text{tt}+1) \ge \text{slope}(\text{tt},i)
$$

则根据这个式子，可以筛掉 $\text{tt}$ 保持凸壳的性质——“整体外凸”。

但要注意精度问题，所以将求斜率的式子改为乘积式即可。

## Code

```
#include <iostream>
#include <cstring>
#include <algorithm>
using namespace std;
const int N=3e5+10;
#define int long long int
int c[N],t[N],n,s;
int q[N];
int f[N];
signed main()
{
    ios::sync_with_stdio(0);
    cin>>n>>s;
    for(int i=1;i<=n;i++){
        cin>>t[i]>>c[i];
        t[i]+=t[i-1];
        c[i]+=c[i-1];
    }
    int hh=0,tt=0;
    q[0]=0;
    for(int i=1;i<=n;i++){
        while(hh<tt && f[q[hh+1]]-f[q[hh]]<=(t[i]+s)*(c[q[hh+1]]-c[q[hh]])) hh++;
        int j=q[hh];
        f[i]=f[j]-(t[i]+s)*c[j]+t[i]*c[i]+s*c[n];
        while(hh<tt && (f[q[tt]]-f[q[tt-1]]) * (c[i]-c[q[tt-1]]) >= (c[q[tt]]-c[q[tt-1]]) * (f[i]-f[q[tt-1]]) ) tt--;
        q[++tt]=i;
    }
    cout<<f[n];
    return 0;
}
```
