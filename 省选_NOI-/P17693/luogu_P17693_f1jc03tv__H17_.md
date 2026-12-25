## 题目分析

感觉是简单题啊。

考虑判定，对于固定的 $a$，填入的最优顺序就是按顺序填入。显然 $x$ 和这个顺序无关，$y$ 如果不按顺序填都满足，按顺序的话限制只会更松。因此条件就是 $x_{a_i}\le i$ 或者 $y_{a_i}\le\max\limits_{j=1}^{i-1}a_j$。

这个考虑 $f_{i,j}$ 表示前 $i$ 个数最大值是 $j$ 即可。转移可以分填入的数是不是 $j$。如果是 $j$，讨论 $x_j$ 和 $i$ 的大小关系，看是 $[1,j-1],[y_j,j-1]$ 的哪一个，前缀和优化即可。不然的话你只关心能填什么数，反正都是从 $f_{i-1,j}$ 转移。你发现这个数是 $v\le j$ 且（$x_v\le i$ 或 $y_v\le j$）。同时这个数不在前面出现过，由于填在前面的数都满足这个条件，直接对满足条件的个数减去 $i-1$ 即可。

令符合条件的数的数量为 $k$。这个维护你就每次对 $j$ 看如果 $x_j\le i$ 就直接 $k\gets k+1$。否则你看 $y_j\le j$ 那也可以 $k\gets k+1$，否则你让辅助数组 $cnt_{y_j}\gets cnt_{y_j}+1$。同时你在枚举 $j$ 的开始处理这个 $cnt_j$。

时间复杂度 $O(n^2)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=5001,p=998244353;
int T,n,cnt[N],f[N][N];
array<int,2>lim[N];
void clear(){
    for(int i=0;i<=n;i++)
        for(int j=0;j<=n;j++)
            f[i][j]=0;
    return;
}
void task(){
    clear();
    cin>>n;
    for(int i=1;i<=n;i++)
        cin>>lim[i][0];
    for(int i=1;i<=n;i++)
        cin>>lim[i][1];
    fill(f[0],f[0]+n+1,1);
    for(int i=1;i<=n;i++){
        for(int j=1,k=0;j<=n;j++){
            k+=cnt[j],cnt[j]=0;
            if(lim[j][0]<=i)
                k++;
            else if(lim[j][1]<=j)
                k++;
            else
                cnt[lim[j][1]]++;
            (f[i][j]+=(f[i-1][j]-f[i-1][j-1])*(k-i+1))%=p;
            if(lim[j][0]<=i)
                (f[i][j]+=f[i-1][j-1])%=p;
            else
                (f[i][j]+=f[i-1][j-1]-f[i-1][min(j,lim[j][1])-1])%=p;
        }
        for(int j=1;j<=n;j++)
            (f[i][j]+=f[i][j-1])%=p;
    }
    println("{}",(f[n][n]+p)%p);
    return;
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    for(cin>>T;T;T--)
        task();
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
