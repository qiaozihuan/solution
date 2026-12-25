李超线段树优化 DP。

## 题意

给定一个长度为 $n$ 的序列 $a$，划分成若干个段，每个段的代价是其段中 $\max$ 乘上段左区间到最右边的距离，求总代价的 $\min$。

## 思路

### $O(n^2)$ 

有一个很朴素的 DP。设 $f_i$ 为 $i$ 为当前段末尾时 $[1,i]$ 的最小总代价，则有状态转移方程

$$
f_i=\min_{j=0}^{i-1}[f_j+(i-j)\times \max_{k=j+1}^ia_k]
$$

### $O(n\log n)$

划分完之后其实就是数轴上有若干个连续的矩形，每个矩形的代价就是其高乘上左边界到 $n$ 的距离。容易发现，如果划分的矩形的高不满足是严格单调递增的，那么高偏小的那个矩形代价就算多了，可以修改成和前面那个矩形一样的高消去代价，所以划分段的 $\max$ 是严格单调递增的。

只有前缀严格最大值才能成为分界点，设 $f_i$ 为处理完前 $i$ 个前缀最大值的最少代价，$m_i$ 为第 $i$ 个前缀最大值的数值，$p_i$ 为第 $i$ 个前缀最大值可以覆盖到的最右端的位置，则动态转移方程可以优化为 

$$
f_i=\min_{j=0}^{i-1}[f_j+(n-p_j)\times m_i]
$$

可以看到对于固定的 $i$ 来说，$m_i$ 是定值，取最小的 $f_j+(n-p_j)\times m_i$ 来转移，这相当于 $\begin{cases}k=n-p_j,\\b=f_j,\end{cases}$ 并以 $x=m_i$ 为自变量的一次函数，也就是在若干条直线上选最低点来转移，写一个李超线段树转移。时间复杂度为 $O(n\log n)$。

::::success[代码]

```cpp line-numbers
#include<iostream>
#define int long long
using namespace std;
const int N=1e6+10,INF=4e18;
int n,t,a[N],m[N],p[N],f[N];
struct Line
{
  int k,b;
  Line(int _k=0,int _b=INF):k(_k),b(_b) {}
  int y(int x)const
  {
    return k*x+b;
  }
};
struct LiChao_segment
{
  Line line[N*4];
  int ls(int u)
  {
    return u*2;
  }
  int rs(int u)
  {
    return u*2+1;
  }
  void insert(int u,int l,int r,Line x)
  {
    int mid=l+(r-l)/2;
    if(line[u].y(m[mid])>x.y(m[mid]))swap(line[u],x);
    if(l==r)return;
    if(line[u].y(m[l])>x.y(m[l]))insert(ls(u),l,mid,x);
    else if(line[u].y(m[r])>x.y(m[r]))insert(rs(u),mid+1,r,x);
    return;
  }
  int query(int u,int l,int r,int x)
  {
    int mid=l+(r-l)/2,ans=line[u].y(m[x]);
    if(l==r)return line[u].y(m[x]);
    if(x<=mid)ans=min(ans,query(ls(u),l,mid,x));
    else ans=min(ans,query(rs(u),mid+1,r,x));
    return ans;
  }
} tr;
signed main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin>>n;
  for(int i=1; i<=n; ++i)
  {
    cin>>a[i];
    if(!t||m[t]<a[i])m[++t]=a[i];
    p[t]=i;
  }
  tr.insert(1,1,t,Line(n,0));
  for(int i=1,k,b; i<=t; ++i)
  {
    f[i]=tr.query(1,1,t,i);
    k=n-p[i];
    b=f[i];
    tr.insert(1,1,t,Line(k,b));
  }
  cout<<f[t]<<'\n';
  return 0;
}
```

::::

### $O(n)$

通过用单调队列来斜率优化可以做到 $O(n)$ 的复杂度，其他题解有介绍。~~（其实是我不会）~~

但是这个数据量 $O(n\log n)$ 可以过，还是老老实实写李超线段树吧。
