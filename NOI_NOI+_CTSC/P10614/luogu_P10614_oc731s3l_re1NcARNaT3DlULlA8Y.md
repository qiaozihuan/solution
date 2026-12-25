考虑 dp 套 dp。

所谓 dp 套 dp，即把原 dp 转化为一种自动机，然后使用 dp 解决自动机上的计数等问题。

现在我们开始搓题目中的“最长公共子序列自动机”。

考虑最长公共子序列原 dp 转移：

$$f_{i,j}=\max(f_{i,j-1},f_{i-1,j},f_{i-1,j-1}+[S_i=T_j])$$

于是我们转移需要记录的即为 $f_i$ 整个数组和 $S$ 以及 $T$ 的值，$S$ 的值我们已知，$T_i$ 的值为自动机的转移，$f_i$ 的值为自动机的节点。因为 $|S|$ 很小且 $f_{i,j}\le f_{i,j-1}\le f_{i,j}+1$，所以我们可以直接通过记录数组差分的 $01$ 串的方式来记录 $f_i$。

于是对于每个自动机节点，我们枚举转移即可建出自动机。

对于自动机上的 dp，我们设 $f_{i,j}$ 表示当前已经确定 $T$ 的前 $i$ 项，当前在节点 $j$ 的方案数。转移根据建出的自动机上的边可以容易得出。

示例代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
string s;
int n,m,ic[180],a[20],to[33000][4],tmp[20],res[20],g[33000],f[33000],ans[20];
const int mod=1e9+7;
void solve(){
    cin>>s>>m;
    ic['A']=0,ic['C']=1,
    ic['G']=2,ic['T']=3;
    n=s.size();s=' '+s;
    for(int i=1;i<=n;i++)a[i]=ic[s[i]];
    for(int i=0;i<(1<<n);i++){
        f[i]=(i==0);
        for(int j=1;j<=n;j++)
            tmp[j]=tmp[j-1]+((i>>(j-1))&1);
        for(int c=0;c<4;c++){
            int w=0;
            for(int j=1;j<=n;j++)
                res[j]=max(max(res[j-1],tmp[j]),tmp[j-1]+(a[j]==c));
            for(int j=1;j<=n;j++)
                w|=((res[j]-res[j-1])<<(j-1));
            to[i][c]=w;
        }
    }
    for(int i=1;i<=m;i++){
        for(int j=0;j<(1<<n);j++)
            g[j]=f[j],f[j]=0;
        for(int j=0;j<(1<<n);j++)
            for(int c=0;c<4;c++){
                f[to[j][c]]+=g[j];
                if(f[to[j][c]]>=mod)f[to[j][c]]-=mod;
            }
    }
    for(int i=0;i<=n;i++)ans[i]=0;
    for(int i=0;i<(1<<n);i++)
        (ans[__builtin_popcount(i)]+=f[i])%=mod;
    for(int i=0;i<=n;i++)
        cout<<ans[i]<<'\n';
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    int T;cin>>T;
    while(T--)solve();
    return 0;
}
```
