## P10690 Fotile 模拟赛 L 题解
本题解主要面向新手，是对 WilliamFranklin 题解的一点补充。
### 思路：
  注意到 $n$ 恒等于 $12000$，可以使用 $n^2$ 做法。要求的是一个区间中最大的连续异或和，由于异或有以下性质：$(a \operatorname{xor} b) \operatorname{xor} b = a$，所以我们想到处理出 $a_i$ 的前缀异或和 $pre_i$，那么 $l$ 到 $r$ 的连续异或和为 $pre_r \operatorname{xor} pre_{l-1}$。
  
  我们不难想到，用一个数组 $f_{i,j}$ 表示在 $x \in [j,i]$ 中最大的 $pre_i \operatorname{xor} pre_x$，即 $\oplus_{k=x}^i a_k$ 的最大值，那么每次在询问的 $[l,r]$ 中，取最大的 $f_{k,l-1}$ 即为答案。

  还有最后一个问题，如果开一个 $n^2$ 大小的数组显然会炸空间。然后我们注意到 $f_{i,j}$ 中 $j$ 是小于等于 $i$ 的，这意味着我们只需要开 $\frac{n^2}{2}$ 大小的数组就可以了。观察到这个数组第 $i$ 行有 $i$ 个数，每行有多少个数是一个等差数列，总体是一个三角形结构，我们可以用 $\frac{x \times (x-1)}{2}$ 表示所在第 $x$ 行，用 $y+1$ 表示所在第 $y$ 列，那么我们就完成了对于 $(x,y)$ 的映射。

### 注意：

本题要求强制在线，而且在解密过程中会超出 int 范围，需要强转为 long long。  

### 参考代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
const int N = 12005;
int f[N*N/2],a[N],pre[N];
int deal(int x,int y){
    if(x==y)return 0;
    return x*(x-1)/2+y+1;
}
int main(){
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        pre[i]=pre[i-1]^a[i];
    }
    for(int i=1;i<=n;i++){
        for(int j=i-1;j>=0;j--){
            f[deal(i,j)]=max(f[deal(i,j+1)],pre[i]^pre[j]);
        }
    }
    int ans=0;
    for(int i=1;i<=m;i++){
        int l,r;
        cin>>l>>r;
        l=(1ll*l+ans)%n+1;
        r=(1ll*r+ans)%n+1;
        if(l>r)swap(l,r);
        ans=0;
        for(int k=l;k<=r;k++){
            ans=max(ans,f[deal(k,l-1)]);
        }
        cout<<ans<<'\n';
    }
    return 0;
}
```
