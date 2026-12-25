## 做法

显然可以构造一个矩阵 $M$，$M_{i,j}$ 表示进行一次循环过后新的序列 $b_i=\prod_{j}a_j^{M_{i,j}}$，这个东西显然可以倍增维护，预处理一下。需要注意需要辨别取模后值为 $0$ 的元素是本身为 $0$ 还是非 $0$ 但是取模过后为 $0$。

考虑如何处理询问，我们可以根据预处理的矩阵实时更新序列 $a$，询问时间复杂度是 $O(qn^2\log{k}\log{mod})$。快速幂的时间复杂度太差了，预处理一下幂表，可以视作把 $\log{mod}$ 去掉。然后就可以过了。

时间复杂度 $O(nm+n^3\log{k}+qn^2\log{k}+Kqn\log{k})$，其中最后一项是预处理幂表，我的代码实现按照每八位二进制位分，$K=4\times2^8=1024$。跑的比较慢，最慢点 5s。当然可以学习其他题解把预处理和询问的时间复杂度平衡一下。

## 实现

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int mod=998244353;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n,m,q;cin>>n>>m>>q;
    array<vector<vector<int>>,20>mat;
    array<vector<vector<char>>,20>vis;
    mat.fill(vector<vector<int>>(n,vector<int>(n,0)));
    vis.fill(vector<vector<char>>(n,vector<char>(n,0)));
    for(int i=0;i<n;i++)
        mat[0][i][i]=vis[0][i][i]=1;
    for(int i=0;i<m;i++)
    {
        int x,u,v;cin>>x>>u>>v;x--,u--,v--;
        for(int j=0;j<n;j++)
            mat[0][x][j]=(mat[0][u][j]+mat[0][v][j])%(mod-1),
            vis[0][x][j]=vis[0][u][j]|vis[0][v][j];
    }
    for(int i=1;i<=19;i++)
    {
        for(int j=0;j<n;j++)
            for(int k=0;k<n;k++)
                for(int p=0;p<n;p++)
                    (mat[i][j][p]+=(ll)mat[i-1][k][p]*mat[i-1][j][k]%(mod-1))%=mod-1,
                    vis[i][j][p]|=vis[i-1][j][k]&vis[i-1][k][p];
    }
    while(q--)
    {
        int K;cin>>K;
        vector<int>a(n);
        for(auto &i:a) cin>>i;
        vector<vector<vector<int>>>pw(n,vector<vector<int>>(4,vector<int>(256)));
        auto build=[&]()
        {
            for(int i=0;i<n;i++)
                for(int j=0;j<4;j++)
                {
                    pw[i][j][0]=1;
                    if(j)
                    {
                        pw[i][j][1]=pw[i][j-1][1];
                        for(int c=0;c<8;c++)
                            pw[i][j][1]=(ll)pw[i][j][1]*pw[i][j][1]%mod;
                    }
                    else pw[i][j][1]=a[i];
                    for(int k=2;k<256;k++)
                        pw[i][j][k]=(ll)pw[i][j][k-1]*pw[i][j][1]%mod;
                }   
        };
        auto getpow=[&](int i,int b)->int
        {
            int p1=b&255,p2=(b>>8)&255,p3=(b>>16)&255,p4=(b>>24)&255;
            return (ll)pw[i][0][p1]*pw[i][1][p2]%mod*pw[i][2][p3]%mod*pw[i][3][p4]%mod;
        };
        for(int i=0;i<20;i++)
            if(K>>i&1)
            {
                build();
                vector<int>tmp(n);
                for(int j=0;j<n;j++)
                {
                    ll r=1;
                    for(int k=0;k<n;k++)
                    {
                        if(a[k]==0)
                        {
                            if(vis[i][j][k]) {r=0;break;}
                        }
                        else r=r*getpow(k,mat[i][j][k])%mod;
                    }
                    tmp[j]=r;
                }
                a=move(tmp);
            }
        for(int i=0;i<n;i++)
            cout<<a[i]<<" \n"[i==n-1];
    }
}
```
:::
