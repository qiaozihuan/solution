# P11333 [NOISG 2020 Finals] Discharging 题解

## 一组的贡献

假设当前这一组从第 $l$ 个人开始，这一组中充电时间的最大值为 $M$。

这一组开始充电后，不只是组内的人要等，后面还没开始充电的人也要一起等待。

因此，第 $l$ 到第 $n$ 个人的等待时间都会增加 $M$，这一组对答案的贡献就是

$$
M\times (n-l+1)
$$

所以原问题可以改写为：

将整个序列划分成若干连续段，每一段的代价等于

$$
\text{这一段的最大值}\times\text{从段首到 }n\text{ 的人数}
$$

这个转化比较重要，后面的 DP 都是从这里来的。

## 最优方案中组的最大值递增

接着考虑相邻的两组，设它们的最大充电时间分别为 $x$ 和 $y$。

如果

$$
x\ge y
$$

那么这两组合并以后，新组的最大值还是 $x$。

假设第一组从位置 $l$ 开始，第二组从位置 $r$ 开始，那么原来的贡献为

$$
x\times (n-l+1)+y\times (n-r+1)
$$

合并后的贡献为

$$
x\times (n-l+1)
$$

可以看到，合并以后直接少掉了第二组的贡献，所以答案一定不会更差。

因此，如果某个方案中相邻两组的最大值不是严格递增的，就可以把它们合并。

也就是说，一定存在一种最优方案，使得每一组的最大值严格递增。

做到这里时，我一开始想的是直接在原数组上 DP，但这样很多位置其实没有必要作为分组结尾，因此还要继续缩小状态数量。

## 只保留前缀最大值变化的位置

因为各组最大值严格递增，所以每一组的最大值一定是某个新的前缀最大值。

把数组中严格变大的前缀最大值依次取出来，记为

$$
m_1<m_2<\cdots<m_t
$$

再令 $p_i$ 表示前缀最大值 $m_i$ 最后维持到的位置。

例如原序列为

```text
1 3 2 6 3
```

它的前缀最大值是

```text
1 3 3 6 6
```

所以可以压缩成

```text
m = 1 3 6
p = 1 3 5
```

这里的 $p_i$ 不是 $m_i$ 第一次出现的位置，而是它作为前缀最大值最后出现的位置。

如果某一组的最大值为 $m_i$，那么这一组可以直接向右延伸到 $p_i$。

原因是从当前组的起点到 $p_i$ 之间，所有数都不超过 $m_i$。把这些位置并入当前组，并不会改变这一组的最大值，却能让下一组开始得更晚，因此不会让答案变差。

而 $p_i+1$ 位置已经出现了比 $m_i$ 更大的前缀最大值，所以当前组也不能再继续向右延伸。

因此，最优方案中只需要考虑在

$$
p_1,p_2,\ldots,p_t
$$

这些位置结束一组。

## 36 分做法

先考虑最直接的 DP。

把原数组处理成前缀最大值：

$$
t_i=\max_{1\le j\le i}t_j
$$

设 $dp_i$ 表示处理完前 $i$ 个人的最小代价，初始状态为

$$
dp_0=0
$$

假设上一组在位置 $j$ 结束，那么当前组从 $j+1$ 开始，到位置 $i$ 结束。

由于 $t_i$ 已经是前 $i$ 个位置的前缀最大值，所以这一组的最大值为 $t_i$。

这一组会让第 $j+1$ 到第 $n$ 个人等待 $t_i$ 分钟，因此贡献为

$$
(n-j)\times t_i
$$

得到转移

$$
dp_i=\min_{0\le j<i}\{dp_j+(n-j)t_i\}
$$

直接枚举 $i,j$，时间复杂度为 $O(n^2)$

可以得到 $36$ 分。

```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,t[1001000],dp[1001000];
int main(){
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>t[i];
        dp[i]=LLONG_MAX;
        t[i]=max(t[i],t[i-1]);
    }
    for(long long i=1;i<=n;i++){
        for(long long j=0;j<i;j++){
            dp[i]=min(dp[i],dp[j]+(n-j)*t[i]);
        }
    }
    cout<<dp[n]<<"\n";
    return 0;
}
```

这个 DP 的式子其实已经很接近正解了，主要问题只是每次都要枚举前面的所有 $j$，时间复杂度很高。

## 正解 DP

压缩完前缀最大值以后，设 $f_i$ 表示处理完前 $p_i$ 个人的最小代价。

补上初始状态

$$
p_0=0,f_0=0
$$

假设上一组在 $p_j$ 结束，当前组在 $p_i$ 结束，那么当前组范围为

$$
[p_j+1,p_i]
$$

这一组的最大值为 $m_i$，起点为 $p_j+1$。

所以这一组会影响第 $p_j+1$ 到第 $n$ 个人，贡献为

$$
(n-p_j)\times m_i
$$

得到转移

$$
f_i=\min_{0\le j<i}\{f_j+(n-p_j)\times m_i\}
$$

如果直接枚举 $j$，复杂度仍然是 $O(n^2)$。

这里观察式子中，$i$ 只通过 $m_i$ 出现，而对于固定的 $j$，有

$$
f_j+(n-p_j)\times m_i
$$

把 $m_i$ 看成变量 $x$，就得到

$$
y=(n-p_j)\times x+f_j
$$

也就是说，每一个已经算出的状态 $j$，都可以看成一条直线：

- 斜率为 $n-p_j$；
- 截距为 $f_j$。

计算 $f_i$ 时，只需要在

$$
x=m_i
$$

的位置查询所有直线的最小值。

算出 $f_i$ 后，再插入新直线

$$
y=(n-p_i)\times x+f_i
$$

初始状态 $j=0$ 对应

$$
y=kx
$$

所以一开始先插入斜率为 $k$、截距为 $0$ 的直线。

## 为什么可以离散李超树

这道题实际查询的横坐标只有

$$
m_1,m_2,\ldots,m_t
$$

而且它们严格递增。

因此没有必要按照真实值域建立李超线段树，直接把李超树建在下标 $1\sim t$ 上即可。

在比较两条直线大小时，再代入真实横坐标 $m_x$。

这个地方实现时要注意，线段树中的位置 $x$ 表示的是 $m_x$，而不是横坐标本身。

最终时间复杂度为 $O(n\log n)$。

空间复杂度为 $O(n)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const long long INF=1e18,N=1e6+100;
long long n,a[N],m[N],p[N],f[N],t;
struct tree{
    long long k,b;
    tree(long long _k=0,long long _b=INF):k(_k),b(_b){}
    long long js(int x){
        return k*m[x]+b;
    }
}lctree[N<<2];
void add_tree(int p,int l,int r,tree node){
    int mid=(l+r)>>1;
    bool now_l=node.js(l)<lctree[p].js(l);
    bool now_mid=node.js(mid)<lctree[p].js(mid);
    if(now_mid)swap(node,lctree[p]);
    if(l==r)return;
    if(now_l!=now_mid)add_tree(p<<1,l,mid,node);
    else add_tree(p<<1|1,mid+1,r,node);
}
long long cx_tree(int p,int l,int r,int x){
    long long cnt=lctree[p].js(x);
    if(l==r)return cnt;
    int mid=(l+r)>>1;
    if(x<=mid)return min(cnt,cx_tree(p<<1,l,mid,x));
    else return min(cnt,cx_tree(p<<1|1,mid+1,r,x));
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        if(!t||a[i]>m[t])m[++t]=a[i];
        p[t]=i;
    }
    add_tree(1,1,t,tree(n,0));
    for(int i=1;i<=t;i++){
        f[i]=cx_tree(1,1,t,i);
        add_tree(1,1,t,tree(n-p[i],f[i]));
    }
    cout<<f[t]<<"\n";
    return 0;
}
```
完结撒花，求通过。
