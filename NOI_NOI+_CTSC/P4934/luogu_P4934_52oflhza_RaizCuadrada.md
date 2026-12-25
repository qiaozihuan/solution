挺好的题。

## 思路

首先将满足 $a_i \text{ bitand }a_j\ge\min(a_i,a_j)$ 的所有 $a_i$ 和 $a_j$ 连单向边，之后求出最长链的长度，则就是第一问的答案。

但此算法的复杂度为 $\Theta(n^2)$ 无法通过，考虑优化建边。

如果出现以下的边，则一定可以省掉 $0$ 和 $3$ 这条边。

![](https://cdn.luogu.com.cn/upload/image_hosting/0ew6g63x.webp)

因此，我们只需要建与 $a_i$ 的二进制表示少一个 $1$ 的数的边即可。

其实这样不需要显式建图，设 $dp_i$ 表示到 $i$ 这个数的最大链长，直接这么跑 $dp$ 就行了。

假设 $1$ 不在输入中，我们仍需要他，不然还是 $n^2$ 条边，所以我们枚举 $0$ 到 $2^k-1$ 中的所有数，如果 $i$ 在输入中，则 $dp_i=dp_j+1$ 且将 $i$ 放入答案集合；反之 $dp_i=dp_j$，不放入集合。

时间复杂度 $\Theta(k2^k+n)$。

## 代码

```cpp
#include <bits/stdc++.h>
#define low(x) (x&-x)
using namespace std;
int n,k,a[1000005],vis[1048580],f[1048580];
vector<int>ans[1000005];
int main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>k;
    for(int i=1;i<=n;i++)cin>>a[i],vis[a[i]]=1;
    f[0]=vis[0];
    for(int i=0;i<(1<<k);i++){
        int pos=i;
        while(pos){
            f[i]=max(f[i],f[i-low(pos)]+vis[i]);
            pos-=low(pos);
        }
        if(vis[i])ans[f[i]].push_back(i);
    }
    cout<<"1\n"<<f[(1<<k)-1]<<"\n";
    for(int i=1;i<=f[(1<<k)-1];i++){
        cout<<ans[i].size()<<" ";
        for(int u:ans[i])cout<<u<<" ";
        cout<<"\n";
    }
    return 0;
}
```
