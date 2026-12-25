Tags：Burnside 引理。

染色问题，考虑用置换的知识去解决。

这里默认不进行任何操作也算一种洗牌法。

注意到题目给出的重要信息：

> 任意多次洗牌都可用这 $m$ 种洗牌法中的一种代替，且对每种洗牌法，都存在一种洗牌法使得能回到原状态。

这表明输入给出的洗牌法本身就是一个置换群，无需考虑洗牌法的组合。

根据 Burnside 引理，答案等于所有洗牌法的不动点的平均数。

考虑对一个洗牌法统计不动点的个数，先将洗牌法分解为循环的乘积，显然每个循环内的牌的颜色必须相同，直接 dp 计算方案数即可。

```cpp
#include <bits/stdc++.h>
#define inl inline
#define RG register
#define R RG int
using namespace std;
constexpr int N=61;
int P;
int f[N][21][21][21],sz[N];
int dp(R n,R a,R b,R c){ // 统计方案数
    for(R i=1;i<=n;i++) for(R j=0;j<=a;j++)
        for(R k=0;k<=b;k++) for(R l=0;l<=c;l++)
            f[i][j][k][l]=0;
    f[0][0][0][0]=1;
    for(R i=1;i<=n;i++)for(R x=0;x<=a;x++)
        for(R y=0;y<=b;y++)for(R z=0;z<=c;z++){
            if(x+sz[i]<=a)(f[i][x+sz[i]][y][z]+=f[i-1][x][y][z])%=P;
            if(y+sz[i]<=b)(f[i][x][y+sz[i]][z]+=f[i-1][x][y][z])%=P;
            if(z+sz[i]<=c)(f[i][x][y][z+sz[i]]+=f[i-1][x][y][z])%=P;
        }
    return f[n][a][b][c];
}
bool ban[N];int a[N],n,A,B,C,m;
int sol(bool flag=0){
    if(flag){
        for(R i=1;i<=n;i++)
            sz[i]=1;
        return dp(n,A,B,C);
    }
    int t=0;
    for(R i=1;i<=n;i++)
        ban[i]=0,cin>>a[i];
    for(R i=1;i<=n;i++)if(!ban[i]){
        int c=0;
        do ++c,ban[i]=1,i=a[i]; while(!ban[i]);
        sz[++t]=c;
    }
    int tmp=dp(t,A,B,C);
    return tmp;
}
int main(){
    cin>>A>>B>>C>>m>>P;n=A+B+C;int ans=sol(1);
    for(R i=1;i<=m;i++)ans=(ans+sol())%P;
    for(R i=1;i<=P-2;i++)ans=ans*(m+1)%P;
    cout<<ans;
    return 0;
}
```
