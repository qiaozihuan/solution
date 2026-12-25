### 思路

首先发现 $k$ 比较大，所以硬维护 $k$ 次方不太有救，于是考虑求出所有 $w$。

考虑我们如果确定了 $S,T$，应该怎么算答案。不难发现，此时答案的下界是，把你选的这些行和列删掉，剩下那一部分的答案。这是因为剩下的那部分内的贡献你不可能改变，所以仍然存在。

那么下界是否能达到呢？其实是可以的，只需要把这些行和列全染成同一个颜色即可。此时如果你选了这一部分里的位置，那么必然选到同一行或同一列的两个相同数，也就是没有贡献。

于是只需统计所有情况下剩下的部分的答案。

考虑设 $f_{s,i,j}$ 表示删掉了 $s$ 集合内的行时，$i$ 列和 $j$ 列配对时的总贡献是多少，$g_t$ 表示删掉了 $s$ 集合内的行时，若删掉 $t$ 集合内的列的答案是多少。

于是可以先枚举 $s$，$O(nm^2)$ 算出单个 $f$，总共要算 $2^n$ 次。然后对 $g$ dp，每个 $g_T$ 从 $g_t$ 转移而来，其中 $t$ 是二进制下的 $T$ 去掉最后一个 $1$ 构成的数。假设去掉了第 $y$ 位，那么需要去掉 $f_{s,y,i}$，且 $i$ 不在 $T$ 中。

显然这个东西的复杂度是 $O(2^n2^mm)$，过不去。

在讲优化之前，我们考虑 $0\sim 2^n-1$ 的所有数的二进制下的 $1$ 的个数是多少。

可以列出式子，$1$ 的个数为 $\displaystyle\sum_{i=1}^{n}\dbinom{n}{i}\times i$

也就是 $n\times \displaystyle\sum_{i=1}^{n}\dbinom{n-1}{i-1}=n\times 2^{n-1}$

然后我们在 dp 时，先把所有的 $f_{s,y,i}$ 减掉，再把 $i$ 在 $T$ 中的 $f_{s,y,i}$ 加回来。前者可以预处理，后者暴力减就能过。

时间复杂度是 $O(T2^n2^{m-1}m)$，可以通过。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define ull unsigned int
#define N 12
#define M 100005
#define mod 998244353
#define pii pair<int,int>
#define x first
#define y second
using namespace std;
int Tc=1,n,m,k,a[N][N],f[1<<N][N][N],cnt[M],g[1<<N],lg[1<<N];
int h[1<<N][N],sum[N],cur[1<<N];
ull ksm(ull x,int y){
    ull res=1;
    while(y){
        if(y&1)res*=x;
        x*=x;
        y>>=1;
    }
    return res;
}
void solve(int cs){
    if(!cs)return;
    cin>>n>>m>>k;
    memset(cnt,0,sizeof cnt);
    lg[1]=0;
    for(int i=2;i<1<<N;i++){
        lg[i]=lg[i>>1]+1;
    }
    for(int i=0;i<n;i++){
        for(int j=0;j<m;j++){
            cin>>a[i][j];
        }
    }
    for(int i=0;i<1<<m;i++){
        cur[i]=0;
        for(int j=0;j<m;j++){
            if(i>>j&1){
                h[i][cur[i]++]=j;
            }
        }
    }
    for(int s=0;s<1<<n;s++){
        for(int i=0;i<m;i++){
            for(int j=0;j<m;j++){
                int c1=0,c2=0;
                for(int x=0;x<n;x++){
                    if(s>>x&1)continue;
                    if(a[x][i]==0&&a[x][j]==1)c1++;
                    if(a[x][i]==1&&a[x][j]==0)c2++;
                }
                f[s][i][j]=c1*c2;
            }
        }
        g[0]=0;
        for(int i=0;i<m;i++){
            for(int j=i+1;j<m;j++){
                g[0]+=f[s][i][j];
            }
        }
        for(int i=0;i<m;i++){
            sum[i]=0;
            for(int j=0;j<m;j++){
                sum[i]+=f[s][i][j];
            }
        }
        cnt[g[0]]++;
        for(int t=1;t<1<<m;t++){
            int y=lg[t&-t];
            int nt=(t^(1<<y));
            g[t]=g[nt]-sum[y];
            for(int i=0;i<cur[t];i++){
                g[t]+=f[s][h[t][i]][y];
            }
            cnt[g[t]]++;
        }
    }
    ull res=0;
    for(int i=0;i<M;i++){
        res+=ksm(cnt[i],k);
    }
    cout<<res<<'\n';
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // init();
    cin>>Tc;
    for(int cs=1;cs<=Tc;cs++){
        solve(cs);
    }
    // cerr<<clock()*1.0/CLOCKS_PER_SEC<<'\n';
    // cerr<<((&ed)-(&st))/1048576.0<<'\n';
    return 0;
}
```
