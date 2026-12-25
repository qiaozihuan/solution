结论题。手玩样例可以得出结论：对于任意一张图，存在一种方案使得每个点集内奇点个数为 $0$，写个异或高斯消元即可。

给出证明：

高斯消元的构造是：对于奇点，自己和所有邻域点系数为 $1$，右边为 $1$；对于偶点，所有邻域点系数为 $1$，右边为 $0$。

设高斯消元的矩阵为 $b$，如果存在一张图 $(V,E)$ 使得高斯消元无解，则需满足以下条件：

- $\exist S\subseteq V,\forall i\in V,\bigoplus\limits_{u\in S}b_{u,i}=0,\bigoplus\limits_{u\in S}b_{u,n+1}=1$

这个东西的一个必要条件是：存在点集 $S$，满足 $S$ 内有奇数个奇点，且仅保留存在这些点作为端点之一的边时，$S$ 外的点均为偶点。由于有奇数个奇点，向外连出的边数一定是奇数条，因此存在矛盾，原结论成立。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N=2e2+2;
int n,a[N][N],d[N];
bitset<N>b[N];
void solve(){
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>d[i];
        for(int j=1,x;j<=d[i];j++)cin>>x,b[i][x]=1;
        b[i][i]=b[i][n+1]=d[i]&1;
    }
    for(int i=1;i<=n;i++){
        for(int j=i;j<=n;j++)if(b[j][i]){swap(b[j],b[i]);break;}
        for(int j=i+1;j<=n;j++)if(b[j][i])b[j]^=b[i];
    }
    for(int i=n;i>=1;i--)for(int j=1;j<i;j++)if(b[j][i])b[j]^=b[i];
    vector<int>res;
    for(int i=1;i<=n;i++)if(b[i][n+1])res.push_back(i);
    cout<<res.size()<<'\n';
    for(int x:res)cout<<x<<' ';cout<<'\n';
}
signed main(){
    clock_t _st=clock();
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    int t=1;
    while(t--)solve();
    clock_t _ed=clock();
    cerr<<(_ed-_st)*1.0/CLOCKS_PER_SEC<<'\n';
    return 0;
}
```
