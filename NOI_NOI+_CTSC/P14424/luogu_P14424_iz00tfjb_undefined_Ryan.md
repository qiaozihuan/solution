很好的题。

发现忽略打卡点，行走路线是一条折线。对于折线拐点，这些点不需要单独打卡；对于其他点，需要加上 $U_i+V_i$ 或 $D_i+E_i$ 的贡献。如果设所有右拐点编号为 $p_i$，左拐点编号为 $q_i$，可以得到乘车的总距离为：

$$N+1+2\sum p_i-2\sum q_i$$

考虑将由下行到上行的拐点记作左括号，上行到下行的拐点记作右括号，则括号串必须是匹配的。

由此将括号串的“高度”（前缀左括号减右括号个数）作为第二维状态进行转移。当高度为正时，可以在 $i$ 处进行 $D_i+E_i$ 的转移；否则只能加 $U_i+V_i$。

注意一个点可以有多个括号，在括号处计算距离的贡献，然后这题就做完了。

:::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
int n,t,u,v,d,e;
long long f[3010][3010];
const long long lim=1e18;
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>t;
    for (int i=1;i<=n;++i) f[0][i]=lim;
    for (int i=1;i<=n;++i) {
        cin>>u>>v>>d>>e;
        f[i][0]=f[i-1][0]+u+v;
        for (int j=1;j<=n;++j) {
            f[i][j]=min(f[i-1][j]+min(u+v,d+e),f[i-1][j-1]+d+v-2ll*i*t);
            f[i][j-1]=min(f[i][j-1],f[i-1][j]+u+e+2ll*i*t);
        }
        for (int j=1;j<=n;++j) f[i][j]=min(f[i][j],f[i][j-1]+d+v-2ll*i*t);
        for (int j=n;j;--j) f[i][j-1]=min(f[i][j-1],f[i][j]+u+e+2ll*i*t);
    }
    cout<<f[n][0]+(n+1ll)*t<<endl;
}
