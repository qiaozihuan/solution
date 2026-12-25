## 题意

$n\times m$ 的矩阵，一次操作对目标位置及其四连通的位置取反，固定第一行的操作，让前 $n-1$ 行值均为 $1$，求最后一行的状态。

## 做法

记 $01$ 矩阵 $A$ 表示当前位置是否被操作，显然一个位置值为 $1$ 当且仅当 $A_{i,j} \oplus A_{i-1,j} \oplus A_{i,j-1} \oplus A_{i,j+1} \oplus A_{i+1,j}=1$，所以我们可以根据 $i-1$ 行和 $i$ 行的状态来求出 $i+1$ 行的状态。对每个询问单独求解，使用 bitset 优化可做到 $O(\frac{nmq}{w})$，但很可惜，过不了。

注意到较小的 $q\le100$，我们考虑离线所有询问，将所有询问同一列的放到一个 bitset 里面，然后直接按照上面的逻辑求解，理论时间复杂度仍然是 $O(\frac{nmq}{w})$，但是能过。

造成上述两种解法实际运行效率不同的主要因素是 bitset 的大小，后者的 bitset 大小较小使其能直接在寄存器中完成运算，而前者需要频繁进行内存操作，所以后者优于前者。

## 实现

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n,m,q;cin>>n>>m>>q;
    vector<bitset<128>>a(m+2),b(m+2),c(m+2);
    for(int i=0;i<q;i++)
    {
        string s;cin>>s;
        for(int j=0;j<m;j++)
            b[j+1][i]=s[j]-'0';
    }
    for(int i=1;i<n;i++,swap(a,b),swap(b,c))
        for(int j=1;j<=m;j++)
            c[j]=~(b[j-1]^b[j]^b[j+1]^a[j]);
    for(int i=0;i<q;i++)
    {
        string out(m,'0');
        for(int j=0;j<m;j++)
            if((b[j][i]^b[j+1][i]^b[j+2][i]^a[j+1][i])==1) out[j]='1';
        cout<<out<<"\n";
    }
    return 0;
}
```
:::
