不交路径带符号计数的代表。

交点个数的奇偶性并不好做。先看看相邻两层交点的性质。

对于路径 $P,Q$，在第 $j$ 层与第 $j+1$ 层有交点当且仅当 $(P_j-Q_j)(P_{j+1}-Q_{j+1})<0$。其等价于 $P_j,Q_j$ 与 $P_{j+1},Q_{j+1}$ 的大小关系不同。交点数量即为按第 $j$ 层顺序看第 $j+1$ 层的逆序对数量。

当然，我们只关心交点数量的奇偶性。设路径按起点排序为顺序，在第 $j$ 层的节点序列为 $A_j$，第 $j+1$ 层的节点序列为 $A_{j+1}$。

根据逆序对的性质：逆序对大小等于相邻交换匹配的最小次数。考虑弱化一下限制，没有达到最小的性质对于结果而言只是多进行了几次交换。而要回到 $A_{j+1}$ 的状态必然在最小交换基础上进行向逆交换。这是不影响逆序对的奇偶性的。

所以可以得到，逆序对大小的奇偶性等于相邻交换次数的奇偶性。设 $t(x)$ 表示变量 $x$ 的奇偶性，其中奇数对应 $-1$，偶数对应 $1$；$\operatorname{inv}(A)$ 表示 $A$ 序列的逆序对数量。$\operatorname{inv}(A \to B)$ 表示 $A$ 序列基础上 $B$ 序列的逆序对数量；$C_j$ 表示第 $j$ 层与第 $j+1$ 层的交点数量。我们可以根据逆序对的交换构造一组 $A \to B$ 的方案。有：

$$
t(\operatorname{inv}(A_j \to A_{j+1}))=t(C_j)=t(A_j)\cdot t(A_{j+1})
$$

$$
t\left(\sum_{i=1}^k C_i\right)=\prod_{i=1}^k t(C_i)=\prod_{i=1}^k t(A_i)\cdot t(A_{i+1})=t(A_1)\cdot t(A_k)=t(A_k).
$$

由此可见，我们只需要关心起点序列匹配终点序列形成的排列的逆序对数奇偶性。这恰好契合 LGV 引理：

$$
|M|=\sum_{s_i:A_i\to B_i}(-1)^{t(\operatorname{inv}(s))}\prod_{i=1}^n w(s_i).
$$

综上所述，我们构造矩阵 $M$，其中 $M_{i,j}$ 记录第一层的 $i$ 到第 $k$ 层的 $j$ 的方案数。求矩阵 $M$ 的行列式即可。

参考代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int K=103,N=2e4+7,M=998244353;
int t,k,n[K],x[K],m[K],u,v;
vector<int> g[N];
int mat[K][K],cnt[N];
int mod(int x){
    return x<0?x+M:x>=M?x-M:x;
}
int qpow(int a,int b){
    long long res=1,d=a;
    for(;b;b>>=1){
        if(b&1)res=res*d%M;
        d=d*d%M;
    }
    return res;
}
void dp(int s){
    for(int i=1;i<=x[k];i++)cnt[i]=0;
    cnt[s]=1;
    for(int i=1;i<k;i++){
        for(int j=1;j<=n[i];j++){
            int id=x[i-1]+j;
            for(int y:g[id])cnt[y]=mod(cnt[y]+cnt[id]);
        }
    }
    for(int i=1;i<=n[k];i++)mat[s][i]=cnt[x[k-1]+i];
}
int det(int m){
    int res=1;
    for(int i=1;i<=m;i++){
        if(!mat[i][i]){
            int p=0;
            for(int j=i+1;j<=m;j++){
                if(mat[j][i]){
                    p=j;
                    break;
                }
            }
            if(!p)return 0;
            swap(mat[p],mat[i]);
            res=mod(-res);
        }
        for(int j=i+1;j<=m;j++){
            int r=1ll*mat[j][i]*qpow(mat[i][i],M-2)%M;
            for(int k=i;k<=m;k++)mat[j][k]=mod(mat[j][k]-1ll*mat[i][k]*r%M);
        }
    }
    for(int i=1;i<=m;i++)res=1ll*res*mat[i][i]%M;
    return res;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>t;
    while(t--){
        cin>>k;
        for(int i=1;i<=k;i++)cin>>n[i],x[i]=x[i-1]+n[i];
        for(int i=1;i<k;i++)cin>>m[i];
        for(int i=1;i<=x[k];i++)g[i].clear();
        for(int i=1;i<k;i++){
            while(m[i]--){
                cin>>u>>v;
                u+=x[i-1],v+=x[i];
                g[u].push_back(v),g[v].push_back(u);
            }
        }
        for(int i=1;i<=n[1];i++){
            for(int j=1;j<=n[k];j++)mat[i][j]=0;
        }
        for(int i=1;i<=n[1];i++)dp(i);
        cout<<det(n[1])<<"\n";
    }
    return 0;
}
```
