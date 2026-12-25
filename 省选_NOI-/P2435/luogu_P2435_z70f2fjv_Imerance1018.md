$k=2$ 时显然答案不超过 $1$，判断是否合法即可。

对 $k \ge 3$ 的情况考虑用两个二进制位记录每列的颜色，显然有朴素的状压 DP。定义 $f_{i,S}$ 表示第 $i$ 行颜色集合为 $S$ 的方案数，枚举上一行颜色转移即可。复杂度为 $O(nk^{2m})$，肯定跑不过去。

考虑轮廓线 DP，令 $f_{i,j,S}$ 表示填到 $(i,j)$，当前轮廓线的颜色状态是 $S$ 的方案数，转移时只需考虑上方和左方的颜色。复杂度 $O(nm2^m)$。需要滚动数组优化。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=10,mod=376544743;
void add(int &x,int y){x+=y;if(x>=mod)x-=mod;}
int n,m,C;
int st,ed;
int f[2][1<<16];
int col(int S,int i){return (S>>(i*2))&3;}
int get(int S,int i,int v){return (S&(~(3<<(i*2))))|(v<<(i*2));}
int main()
{
    cin>>n>>m>>C;
    vector<int>a1(m,0),a2(m,0);
    for(int i=0;i<m;i++)cin>>a1[i];
    for(int i=0;i<m;i++)cin>>a2[i];
    for(int i=1;i<m;i++)
        if(a1[i]==a1[i-1]||a2[i]==a2[i-1])return cout<<0<<"\n",0;
    if(n==1)return cout<<(a1==a2)<<"\n",0;
    if(C<=2)
    {
        if(C==1)return cout<<((n==1)&&(m==1))<<"\n",0;
        if((n&1)^1)for(int i=0;i<m;i++)a1[i]^=1;
        if(a1==a2)cout<<1<<"\n";
        else cout<<0<<"\n";
        return 0;
    }
    for(int i=m-1;i>=0;i--)st=st<<2|a1[i],ed=ed<<2|a2[i];
    f[m&1][st]=1;
    for(int i=1;i<n;i++)
    {
        for(int k=0;k<(1<<(m*2));k++)
            f[0][k]=f[m&1][k];
        for(int j=0;j<m;j++)
        {
            int u=j&1;
            memset(f[u^1],0,sizeof(f[u^1]));
            for(int k=0;k<(1<<(m*2));k++)
            {
                int lst=(j==0)?-1:col(k,j-1),tp=col(k,j);
                for(int c=0;c<C;c++)
                    if(c!=lst&&c!=tp)
                        add(f[u^1][get(k,j,c)],f[u][k]);
            }
        }
    }
    cout<<f[m&1][ed]<<"\n";
    return 0;
}
```````
