题目中最后乘的东西就是 $\binom{2n}{m}$，所以直接求出所有方案的总伤害即可。

首先观察如何操作是最优的，容易发现我们一定会尽量用强化牌，因为每次强化至少会乘二，所以用一张强化和一张攻击一定比用两张攻击更优。

所以直接枚举抽到 $t$ 张强化和 $m-t$ 张攻击，根据我们需要尽量选更多强化，可知此时一定会用的强化牌张数为 $x=\min(t,k-1)$，攻击牌张数为 $y=k-x$。现在的伤害是 $t$ 张强化中 $x$ 张 $w$ 最大的乘积，乘上 $m-t$ 张攻击中 $y$ 张 $w$ 最大的和。

考虑怎么算所有方案的伤害之和，可以把强化和攻击的统计分开。算出 $c1$ 表示所有抽 $t$ 张强化的方案，$x$ 张 $w$ 最大的牌的乘积之和，$c2$ 同理表示抽攻击，对于当前的 $t$，答案加上 $c1\times c2$。如何算 $c1$？我们把强化牌的 $w$ 从大到小排序，$x$ 张最大的一定是一个后缀。枚举这 $x$ 张最大的中最前面的在位置 $i$，那么 $i$ 前面可以任选，方案数 $\binom{i-1}{t-x}$。重点是计算 $i$ 后面的伤害和。

设 $f_{i,j}$ 为最后 $i$ 张强化牌，选了 $j$ 张，每种情况伤害之和。转移考虑第 $i$ 张选不选，若不选就是 $f_{i+1,j}$；若要选就是 $f_{i+1,j-1}\times w_i$，因为对于每种从前 $i+1$ 个里面选 $j-1$ 个的方案，后面都会拼上一个 $i$，直接乘即可。那么计算 $c1$，答案就是 $\sum\limits_{k=1}^n\binom{k-1}{t-x}f_{k,x}$？这样有问题，我们需要钦定 $k$ 必须被选，所以最后是：

$$c1=\sum\limits_{k=1}^n w_k\times f_{k+1,j-1}\times\binom{k-1}{t-x}$$

对于 $c2$ 的计算类似，但是要注意要选 $i$ 时，转移是 $g_{i+1,j-1}+w_i\times\binom{n-i}{j-1}$，因为 $c2$ 是加而不是乘。

最后注意特判 $y=0$ 时不合法，$x=0$ 时 $c1=\binom{n}{t}$。

**AC code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1505,mo=998244353;
int T,n,m,k,w1[N],w2[N],f[N][N],g[N][N],C[N][N],an;
signed main(){
    ios::sync_with_stdio(0);
    cin>>T,C[0][0]=1;
    for(int i=1;i<N;i++){
        C[i][0]=1;
        for(int j=1;j<=i;j++)
            C[i][j]=(C[i-1][j-1]+C[i-1][j])%mo;
    }
    while(T--){
        cin>>n>>m>>k,an=0;
        for(int i=1;i<=n;i++)cin>>w1[i];
        for(int i=1;i<=n;i++)cin>>w2[i];
        sort(w1+1,w1+n+1),sort(w2+1,w2+n+1);
        for(int i=1;i<=n+1;i++)
			for(int j=0;j<=n+1;j++)f[i][j]=g[i][j]=0;
        f[n+1][0]=1,g[n+1][0]=0;
        for(int i=n;i>=1;i--){
        	f[i][0]=1;
            for(int j=1;j<=n-i+1;j++)
				f[i][j]=(f[i+1][j]+f[i+1][j-1]*w1[i]%mo)%mo;
        }
        for(int i=n;i>=1;i--){
            for(int j=0;j<=n-i+1;j++){
                g[i][j]=g[i+1][j];
                if(j)g[i][j]=(g[i][j]+g[i+1][j-1]+C[n-i][j-1]*w2[i]%mo)%mo;
            }
        }
        for(int i=0;i<=m;i++){
            if(i>n||m-i>n)continue;
            int x=min(i,k-1),y=k-x,c1=0,c2=0;
            if(!y||y>m-i)continue;
            for(int j=1;j<=n;j++){
                if(x)c1=(c1+w1[j]*f[j+1][x-1]%mo*C[j-1][i-x]%mo)%mo;
                c2=(c2+(w2[j]*C[n-j][y-1]%mo+g[j+1][y-1])%mo*C[j-1][m-i-y]%mo)%mo;
            }
            if(!x)c1=C[n][i];
            an=(an+c1*c2%mo)%mo;
        }
        cout<<an<<'\n';
    }
    return 0;
}
```
