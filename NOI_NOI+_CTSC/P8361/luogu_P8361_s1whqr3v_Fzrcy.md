首先如果我们知道 $B$ 进制下 $n$ 有解，我们可以在进位处插入 $B-1$，得到 $n+1$ 的解，所以我们只需求出 $B$ 进制下最短的答案即可。

通过打表，我们可以发现 $B$ 进制下合法的 $n$ 满足 $n\le 9$，且 $n=9$ 的情况只有三个，于是我们考虑暴力枚举长度 $n$，然后枚举排列 $p$，使得 $2\times (a_{n}a_{n-1}\dots,a_1)_B=(a_{p_{n}}a_{p_{n-1}}\dots,a_{p_{1}})_B$，再枚举进位集合 $S$，设 $c_i$ 表示第 $i$ 位会产生进位。

对于排列 $p$ 的一个环 $\{q_1,q_2\dots q_m\}$，满足 $2a_{q_i}+c_{q_i-1}-Bc_{q_i}=a_{q_{i+1}}$。于是我们可以求出 $a_{i}$ 的具体的值或判断无解，最后判断 $a_i\in[0,B)$ 即可。由于 $B$ 不同的询问不多（$\sum B\le2\times 10^5$），所以代码的速度并不算太慢（也可能是数据水）。

```cpp
// qwq
#include <bits/stdc++.h>
using namespace std;
constexpr int N=2e5+9;
vector<int>part1[N],part2[N];
int ans[N];
void sol(int B){
    static int vis[30],p[30],w[30],pw2[30],b[30],a[30];
    for(int n=2;;++n){
        for(int i=1;i<=n;i++)p[i]=i;
        while(next_permutation(p+1,p+n+1)){
            for(int S=2;S<(1<<n);S+=2){
                for(int i=1;i<=n;i++)w[i]=-1,vis[i]=0;
                for(int i=1,m=0;i<=n;i++)if(!vis[i]){
                    m=0;for(int j=i;!vis[j];j=p[j])a[++m]=j,vis[j]=1;
                    pw2[1]=1,b[1]=0;
                    for(int j=2;j<=m;j++){
                        pw2[j]=pw2[j-1]*2;
                        b[j]=b[j-1]*2+((S>>a[j-1]-1)&1)-((S>>a[j-1])&1)*B;
                    }
                    pw2[1]=pw2[m]*2-1;
                    b[1]=b[m]*2+((S>>(a[m]-1))&1)-((S>>a[m])&1)*B;
                    if(b[1]%pw2[1])continue; // 不存在整数解。
                    w[a[1]]=-b[1]/pw2[1];
                    for(int j=2;j<=m;j++)
                        w[a[j]]=pw2[j]*w[a[1]]+b[j];
                }
                bool fl=1;
                for(int i=1;i<=n;i++)fl&=(w[i]>=0&&w[i]<B);
                if(fl){
                    for(int i=1;i<=n;i++)if(S>>i&1){
                        ans[B]=n;
                        for(int j=n;j>i;j--)part1[B].push_back(w[j]);
                        for(int j=i;j>0;j--)part2[B].push_back(w[j]);
                        return;
                    }
                }
            }
        }
    }
}
int main(){
    memset(ans,-1,sizeof ans);
    int T;cin>>T;
    while(T--){
        int B,n;
        cin>>n>>B;
        if(ans[B]==-1)sol(B);
        //cout<<ans[B]<<'\n';
        if(ans[B]>n){
            puts("-1");
            continue;
        }
        for(auto i:part1[B])cout<<i<<' ';
        for(int i=1;i<=n-ans[B];i++)cout<<B-1<<' ';
        for(auto i:part2[B])cout<<i<<' ';
        puts("");
    }
    return 0;
}
```
