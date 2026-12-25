### 思路

1. 在最终的升序排列中，原数组中相邻且相等的元素完全没有必要被剪开，我们可以直接将原数组中相邻的相同元素压缩合并成一个。压缩后，我们得到一个新数组 `b`，其长度为 `nn`。如果一刀都不剪，我们需要剪的次数是 `nn - 1`。
2. 考虑保留连边。
每保留一对原本在 `b` 中相邻，且在排序后依然相邻的元素（我们称之为“有效连边”），我们就可以少剪一刀。

3. **注意**，
由于一个数值可能在 `b` 中出现多次，如果保留了进入某个数值的连边（即 `b[i-1] -> b[i]`），又保留了离开该数值的连边（即 `b[i] -> b[i+1]`），在最终排序中，它们会强行把其他相同数值的块排斥在外。
因此，**如果某数值在 `b` 中出现次数超过 1 次，那么“进入”该位置和“离开”该位置的连边不能同时被选中**。

### 状态定义

利用链式前向星 `hd` 和 `nxt`，将属于第 `k` 种大小跨越的有效连边下标组织起来。

* `dp[i]`：表示强制保留原数组第 `i` 个位置的有效连边时，前 `i` 个位置最多能保留的连边总数。
* `mx[k]`：表示处理完前 `k` 个大小排名级别的转移后，最多能够保留的有效连边数。

### 转移方程

设当前处理的是从排名第 $k$ 转移到排名第 $k+1$ 的集合。对于集合中的下标 $i$，其前置状态可以来源于：

1. 放弃第 $k-1$ 层的任何连边，直接继承基础状态：$mx_{k-2}$。
2. 继承第 $k-1$ 层中的最优解 $dp_j$。
* 如果 $j = i - 1$ 且排名第 $k$ 的数值在数组中出现了不止 $1$ 次，则发生冲突，此时只能退而求其次选用第 $k-1$ 层中**次优**的 $dp$ 值。
* 否则，直接选用第 $k-1$ 层中**最优**的 $dp$ 值。

我们可以用两个变量分别维护上一层的最大值与次大值，从而实现 $O(n)$ 的转移。

---

### CODE

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1000005;
int n;
int a[N],b[N];
int u[N],c[N];
int dp[N],mx[N],hd[N],nxt[N];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n;
    for (int i=1;i<=n;i++){
        cin>>a[i];
    }
    // 压缩相邻相同元素
    int nn=0;
    b[++nn]=a[1];
    for(int i=2;i<=n;i++){
        if(a[i]!=b[nn]){
            b[++nn]=a[i];
        }
    }
    // 去重排序后的唯一值集合
    for (int i=1;i<=nn;i++){
        u[i]=b[i];
    }
    sort(u+1,u+nn+1);
    int m=unique(u+1,u+nn+1)-u-1;
    // 每种值在压缩数组中的出现次数
    for(int i=1;i<=nn;i++){
        int k=lower_bound(u+1,u+m+1,b[i])-u;
        c[k]++;
    }
    for(int i=nn-1;i>=1;i--){
        int k=lower_bound(u+1,u+m+1,b[i])-u;
        if(k<m&&b[i+1]==u[k+1]){
            nxt[i]=hd[k];
            hd[k]=i;
        }
    }
    // 最多能保留的相邻连边数
    for(int k=1;k<m;k++){
        int v1=-1,i1=-1;// 最优解与对应下标
        int v2=-1,i2=-1;// 次优解与对应下标
        if(k>1){
            for(int j=hd[k-1];j;j=nxt[j]){
                if(dp[j]>v1){
                    v2=v1;
                    i2=i1;
                    v1=dp[j];
                    i1=j;
                }else if(dp[j]>v2){
                    v2=dp[j];
                    i2=j;
                }
            }
        }
        for(int i=hd[k];i;i=nxt[i]){
            int cur=0;
            if (k>=2)cur=mx[k-2];
            if (i1!=-1){
                if(i1==i-1&&c[k]>1){
                    if (v2!=-1&&v2>cur){
                        cur=v2;
                    }
                }else{
                    if (v1>cur){
                        cur=v1;
                    }
                }
            }
            dp[i]=cur+1;
        }
        mx[k]=mx[k-1];
        for(int i=hd[k];i;i=nxt[i]){
            if(dp[i]>mx[k]){
                mx[k]=dp[i];
            }
        }
    }
    int ans=nn-1;
    if(m>1){
        ans-=mx[m-1];
    }
    cout<<ans;
    return 0;
}

```
