# 矩阵快速幂优化 DP

看到题目第一眼先考虑状压 DP，$f_{i,0/1/2/3}$ 表示第 $i$ 列从上到下将两个格子覆盖 / 不覆盖的状态数（覆盖则对应位为 $1$）。

首先考虑没有已经被覆盖的格子的情况。

那么

$$
\begin{cases}
 f_{i,0}=f_{i-1,3} \\
 f_{i,1}=f_{i-1,0}+f_{i-1,3} \\
 f_{i,2}=f_{i-1,0}+f_{i-1,3}\\
 f_{i,3}=2 \times f_{i-1,0}+f_{i-1,1}+f_{i-1,2}+f_{i-1,3}
\end{cases}
$$

显然可以使用矩阵优化：

设矩阵 $M=
\begin{pmatrix}
 0&1&1&2\\
 0&0&0&1\\
 0&0&0&1\\
 1&1&1&1\\
\end{pmatrix}$, 向量 $f_0=\begin{pmatrix}
 1&1&1&1\\
\end{pmatrix}$。

则第 $i$ 列的状态表示为向量后就是 $f_0 \times M^{i-1}$。

然后你会发现已覆盖的点其实很好处理，只需要将点按照列为第一关键字、行为第二关键紫排序，然后把所有点全部扫一遍，处理出所有有已覆盖的点的行已经被覆盖的情况 $state$。然后对于所有 $j \in [0,3]$ 如果 $j \land state \ne 0$，则 $f_{i,j}=0$（不能重复覆盖），否则先让 $f_{i,j+state}=f_{i,j}$ 再让 $f_{i,j}=0$ 即可，具体细节可以参考代码。

代码：

```cpp
#include <bits/stdc++.h>

#define int long long

using namespace std;

const int N=2e4+10,mod=1e9+7;
int n,m;
pair<int,int> p[N];

struct matrix
{
    int m[4][4],h,w;
    matrix()
    {
        memset(m,0,sizeof m);
    }
};

matrix _1,mp[80];

bool cmp(pair<int,int> a,pair<int,int> b)
{
    return ((a.second==b.second)?a.first<b.first:a.second<b.second);
}

matrix operator *(matrix a,matrix b)
{
    matrix res;
    for(int i=0;i<4;i++)
        for(int j=0;j<4;j++)
            for(int k=0;k<4;k++)
                res.m[i][j]=(res.m[i][j]+(a.m[i][k]*b.m[k][j])%mod)%mod;
    return res;
}

matrix fpow(int b)
{
    matrix res=_1;
    for(int i=0;i<=60;i++)
        if((b>>i)&1)
            res=res*mp[i];
    return res;
}
signed main()
{
    _1.m[0][0]=_1.m[1][1]=_1.m[2][2]=_1.m[3][3]=1;
    cin>>n>>m;
    for(int i=1;i<=m;i++) cin>>p[i].first>>p[i].second;
    sort(p+1,p+1+m,cmp);
    matrix f;
    f.m[0][0]=1;
    f.m[0][1]=1;
    f.m[0][2]=1;
    f.m[0][3]=1;
    matrix mat;
    mat.m[0][1]=mat.m[0][2]=1;
    mat.m[0][3]=2;
    mat.m[1][3]=1;
    mat.m[2][3]=1;mat.m[3][3]=1;
    mat.m[3][0]=1;
    mat.m[3][1]=1;mat.m[3][2]=1;
    mp[0]=mat;
    for(int i=1;i<=61;i++) mp[i]=mp[i-1]*mp[i-1];
    int last=1,ls=0;
    for(int i=1;i<=m;i++)
    {
        int j=i;
        while((p[j+1].second==p[i].second)&&j<m) j++;
        if(p[i].second!=last) f=f*fpow(p[i].second-last);
        int state=1<<(p[i].first-1);
        if(j!=i) state|=(1<<(p[j].first-1));
        if(state)
        {
            matrix ne;
            for(int i=0;i<4;i++)
            {
                if(i&state) continue;
                ne.m[0][i|state]=f.m[0][i];
            }
            f=ne;
        }
        last=p[i].second;
        ls=state;
        i=j;
    }
    f=f*fpow(n-last);
    cout<<f.m[0][3];
}
```
