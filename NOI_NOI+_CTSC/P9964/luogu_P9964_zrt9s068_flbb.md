# P9964 题解

## 题目描述

给一个长度为 $n$ 的 01 串，每次可以选择一个位置 $i$ 当作中心将串对折（要求对于 $1\le i-k<i+k\le n$ 的所有 $k$，满足 $s_{i-k}\neq s_{i+k}$），对折后将留下 $1\sim i-1$ 和 $i+1\sim n$ 中长度较长的一段，并产生两段长度之差即 $|n-2i+1|$ 的代价。求最少多少次对折能将整个 01 串对折空，以及对折次数最少的情况下代价的最小值。

## 题目分析

很容易想到 $O(n^3)$ 的区间 dp。记 $a_{i,j},b_{i,j}$ 分别表示区间 $[i,j]$ 的最小次数和相应的最小代价，转移只需枚举对折点。判断对折点是否满足条件可以暴力 $O(n^2)$ 预处理出以每个点为中心的“最长对折长度”，即对于 $1\le i\le n$ 求出最大的 $k\le\min(i-1,n-i)$ 满足 $\forall 1\le j\le k,s_{i-j}\neq s_{i+j}$。

容易发现对于一个区间 $[l,r]$，若存在两个对折点 $l\le j<i\le\frac{l+r}{2}$（即两个都在左半部分的对折点），折 $i$ 产生的子区间 $[i+1,r]$ 是折 $j$ 产生的子区间 $[j+1,r]$ 的后缀，此时可以发现折 $i$ 一定必折 $j$ 更优。具体证明考虑折空 $[i+1,r]$ 可以复制折空 $[j+1,r]$ 的操作，显然次数前者一定小于等于后者，而在折 $[l,r]$ 时前者比后者的代价少 $2(i-j)$，画画图容易得到前者在之后的代价最多比后者多 $i-j$，所以前者产生的代价也一定小于等于后者。如果存在两个都在右半部分的对折点也相同。

此时我们转移只需要枚举左半部分和右半部分最靠近中心的对折点。如果能快速找到这两个点就可以做到 $O(n^2)$。考虑记 $f_{l,r},g_{l,r}$ 表示区间 $[l,r]$ 左半部分和右半部分的最优对折点。首先可以和上面的暴力一样的找到以每个点 $i$ 为中心的“最长对折长度”$k$，初始化 $\forall 0\le j\le k,f_{i-j,i+j}=g_{i-j,i+j}=i$，之后递推 $f_{l,r}=\max(f_{l,r},f_{l,r-1}),g_{l,r}=\min(g_{l,r},g_{l+1,r})$ 即可。总复杂度 $O(n^2)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int MAXN=5010;
int n;
char s[MAXN];
int f[MAXN][MAXN],g[MAXN][MAXN],a[MAXN][MAXN],b[MAXN][MAXN];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>s+1;
    for(int i=1;i<=n;i++)
        for(int j=i;j<=n;j++)
            f[i][j]=i,g[i][j]=j;
    for(int k=1;k<=n;k++){
        for(int i=1;k-i>=1&&k+i<=n;i++){
            int l=k-i,r=k+i;
            if(s[l]==s[r])break;
            f[l][r]=max(f[l][r],k);
            g[l][r]=min(g[l][r],k);
        }
    }
    for(int i=1;i<=n;i++)
        for(int j=i+1;j<=n;j++)
            f[i][j]=max(f[i][j],f[i][j-1]);
    for(int j=1;j<=n;j++)
        for(int i=j-1;i>=1;i--)
            g[i][j]=min(g[i][j],g[i+1][j]);
    for(int i=1;i<=n;i++)a[i][i]=1;
    for(int h=1;h<n;h++){
        for(int i=1;i+h<=n;i++){
            int j=i+h;
            a[i][j]=a[f[i][j]+1][j]+1;
            b[i][j]=b[f[i][j]+1][j]+(j-f[i][j])-(f[i][j]-i);
            int A=a[i][g[i][j]-1]+1;
            ll B=b[i][g[i][j]-1]+(g[i][j]-i)-(j-g[i][j]);
            if(a[i][j]>A||(a[i][j]==A&&b[i][j]>B))a[i][j]=A,b[i][j]=B;
        }
    }
    cout<<a[1][n]<<' '<<b[1][n];
    return 0;
}
```

谢谢观看！
