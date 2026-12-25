一万年以前的模拟赛题，今天终于调出来了。赛时大家还不约而同地把“$n$ 个矩形都覆盖住”看成了“被任意矩形覆盖”，比较幽默。
# 题目大意
给定 $X\times Y$ 的网格图，$n$ 个矩形的一组对顶点的坐标，假设网格图上下边界、左右边界各自相连，求可能的**被 $n$ 个矩形都覆盖**的最大面积。

# 解题思路
我们用一个矩形的四条边将网格图分为 $9$ 部分，那么这个矩形被画出来有以下四种情况：
```
 不跨边界     跨上下边界    跨左右边界    跨四个边界
   000           010           000           101
   010           000           101           000
   000           010           000           101
```
容易发现，行与列是独立的。选择中间一行的同时可以选中间一列，也可以选中间一列以外的列，不选中间一行也是一样。

那么问题转化为在行与列上分别选出**可能的被 $n$ 条线段都覆盖的最大长度**。

怎么统计这个可能的最大长度呢？先考虑暴力：统计每个位置对于 $n$ 个矩形来说是覆盖中间的情况还是覆盖两边的情况，在统计一下每种情况总共有多少个位置，选取位置数量最多的哪一种，这样是 $O(线段长度\times n)$ 的。

很显然会超时，考虑优化：

首先，$n$ 个矩形的这些顶点最多会把整个线段分为 $2n$ 段，远小于整个线段的长度。所以可以离散化一下，把相邻的覆盖情况相同的位置合并，这样变成了 $O(n^2)$。

然后可以发现，一个矩形覆盖中间的位置一定是连续一段，那么可以用差分 $O(1)$ 进行标记。矩形数量比较多，所以可以每个矩形选一个随机数作为标记。这样最终前缀和相同的位置就是同一种覆盖情况，时间复杂度是 $O(n)$。

本题有点卡时间，注意优化常数。

# AC Code
```cpp
#include <bits/stdc++.h>
#define int long long//注意最终答案可能超过 int 范围
#define For(i,x,y) for(int i=x;i<=y;i++)
using namespace std;
struct xxx{int l[500005],r[500005];}x,y;
int n,X,Y,a[1000005],f[1000005],Ans=1;
unordered_map<int,int> mp,m;
int Rand(){return (rand()<<16)+rand();}
int RAND(){return (Rand()<<32)+Rand();}//随机数的范围要大一点，不然很容易出错。
int solve(const xxx &x,int N)
{
    For(i,1,n){a[(i<<1)-1]=x.l[i];a[i<<1]=x.r[i];}
    memset(f,0,sizeof(f));m.clear();
    a[(n<<1)+1]=N;a[(n<<1)+2]=0;sort(a+1,a+(n<<1)+3);
    int s=unique(a+1,a+(n<<1)+3)-a-1,v,mx=0;
    mp.clear();For(i,1,s)mp[a[i]]=i;//离散化
    For(i,1,n){v=RAND();f[mp[x.l[i]]]^=v;f[mp[x.r[i]]]^=v;}
    For(i,1,s-1){f[i]^=f[i-1];m[f[i]]+=a[i+1]-a[i];mx=max(mx,m[f[i]]);}//差分前缀和
    return mx;
}
signed main()
{
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    cin>>n>>X>>Y;srand(time(0));
    For(i,1,n)cin>>x.l[i]>>y.l[i]>>x.r[i]>>y.r[i];
    For(i,1,n)if(x.l[i]>x.r[i])swap(x.l[i],x.r[i]);
    Ans*=solve(x,X);
    For(i,1,n)if(y.l[i]>y.r[i])swap(y.l[i],y.r[i]);
    Ans*=solve(y,Y);//行列独立
    cout<<Ans;
    return 0;
}
```
