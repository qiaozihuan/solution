首先将答案转化为点 $u$ 是轻边的期望乘上 $siz_u$。

设 $f_{u,x}$ 表示节点 $u$ 的子树，包含 $u$ 重链长度为 $i$ 的概率。

假设我们已经求出了 $u$ 所有儿子的 $f$ 值，考虑直接求出 $v$ 作为重儿子的期望。观察发现其只和 $l_v$ 和 $\sum\limits_{i \in son_u} l_i$ 有关，因此可以设计如下 dp。

设 $g_{i,x,0/1}$ 表示考虑前 $i$ 个儿子，$\sum l$ 为 $x$，是否指定重儿子的概率。

$$g_{i,x+y,0} \leftarrow g_{i-1,x,0} \times f_{v_i,y}$$

$$g_{i,x+y,1} \leftarrow g_{i-1,x,1} \times f_{v_i,y} + g_{i-1,x,0} \times k(siz_u - siz_{v_i} -1)$$

$$ans \leftarrow \frac{g_{siz_u,x,1}}{x}$$

然后就做完了吗？

我们发现根本不会快速处理 $f$ 的转移，先尝试写出 $O(n^3)$ dp，设 $h_{i,x,k}$ 表示考虑前 $i$ 个儿子，$\sum l$ 为 $x$，且指定了选择的重链长度为 $k$ ($h_{i,x,0}$ 表示未指定) 。

$$h_{i,x+y,k} \leftarrow h_{i-1,x,k} \times f_{v_i,y}$$

$$h_{i,x+y,k} \leftarrow h_{i-1,x,0} \times f_{v_i,y} \times k$$

$$f_{u,k} \leftarrow \frac{h_{siz_u,x,k}}{x}$$

观察上述式子，可以发现不同的 $x$ 之间，最后对答案的影响只有除去的 $x$，因此可以使用反推贡献系数的 trick，反推当前状态在后续转移能产生的贡献，在指定重链长度时直接对 $f$ 贡献。

具体的，设 $s_{i,x}$ 表示考虑前 $i$ 个儿子，$\sum l$ 为 $x$，在后续转移中产生的贡献和，转移就是 $h$ 倒着转移，初始 $s_{n,x} = \frac{1}{x}$。

$$f_{u,k} \leftarrow h_{i,x} \times f_{v_i,y} \times k \times s_{i,x+y}$$

贡献答案和 $f$ 的转移都是树上背包的形式，时间复杂度 $O(n^2)$。

### 代码

```
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=5005,mo=998244353;
int test,T,n,inv[N],siz[N],dep[N],f[N][N],g[N][2],gl[N][2],h[N][N],dp[N][N],tmp[N][N],ans;
vector<int>e[N];
int read(){
    int k=0;
    char ch=getchar();
    while(ch<'0'||ch>'9')
        ch=getchar();
    while(ch>='0'&&ch<='9')
        k=k*10+ch-'0',ch=getchar();
    return k;
}
int qpow(int x,int y){
    int res=1;
    while(y){
        if(y&1)
            res=res*x%mo;
        x=x*x%mo;
        y=y>>1;
    }
    return res;
}
void add(int &x,int y){
    x=(x+y)%mo;
}
void init(int x,int y){
    siz[x]=1,dep[x]=1;
    for(int p=0;p<e[x].size();p++){
        int i=e[x][p];
        if(i==y)
            continue;
        init(i,x);
        siz[x]+=siz[i],dep[x]=max(dep[x],dep[i]+1);
    }
}
void dfs(int x,int y){
    if(e[x].size()==1&&y!=0){
        f[x][1]=1;
        return;
    }
    int de=0;
    for(int p=0;p<e[x].size();p++){
        int i=e[x][p];
        if(i==y)
            continue;
        dfs(i,x);
    }
    g[0][0]=1;
    for(int p=0;p<e[x].size();p++){
        int i=e[x][p];
        if(i==y)
            continue;
        for(int j=0;j<=de;j++)
            gl[j][0]=g[j][0],g[j][0]=0,gl[j][1]=g[j][1],g[j][1]=0;
        for(int k=0;k<=dep[i];k++)
            if(f[i][k]){
                for(int j=0;j<=de;j++){
                    add(g[j+k][0],gl[j][0]*f[i][k]);
                    add(g[j+k][1],gl[j][1]*f[i][k]%mo+gl[j][0]*f[i][k]%mo*k%mo*(siz[x]-siz[i]-1)%mo);
                }
            }
        de+=dep[i];
    }
    for(int i=1;i<=de;i++){
        add(ans,g[i][1]*inv[i]);
        g[i][0]=0,g[i][1]=0;
    }
    for(int i=0;i<=de;i++)
        tmp[i][0]=0,tmp[i][1]=0;
    for(int j=1;j<=de;j++)
        h[e[x].size()][j]=inv[j];
    for(int p=e[x].size()-1;p>=0;p--){
        int i=e[x][p];
        if(i==y){
            for(int j=0;j<=de;j++)
                h[p][j]=h[p+1][j];
            continue;
        }
        de-=dep[i];
        for(int k=0;k<=dep[i];k++)
            if(f[i][k]){
                for(int j=0;j<=de;j++)
                    add(h[p][j],h[p+1][j+k]*f[i][k]);
            }
    }
    tmp[0][0]=1;
    for(int p=0;p<e[x].size();p++){
        int i=e[x][p];
        if(i==y){
            for(int j=0;j<=de;j++)
                tmp[p+1][j]=tmp[p][j];
            continue;
        }
        for(int k=0;k<=dep[i];k++)
            if(f[i][k]){
                for(int j=0;j<=de;j++)
                    add(tmp[p+1][j+k],tmp[p][j]*f[i][k]);
            }
        for(int k=0;k<=dep[i];k++)
            if(f[i][k]){
                for(int j=0;j<=de;j++)
                    add(f[x][k+1],tmp[p][j]*f[i][k]%mo*k%mo*h[p+1][j+k]);
            }
        de+=dep[i];
    }
    for(int p=e[x].size()-1;p>=0;p--){
        int i=e[x][p];
        if(i==y){
            for(int j=0;j<=de;j++)
                h[p][j]=0;
            continue;
        }
        de-=dep[i];
        for(int j=0;j<=de;j++)
            h[p][j]=0;
    }
    for(int p=0;p<e[x].size();p++){
        int i=e[x][p];
        if(i==y){
            for(int j=0;j<=de;j++)
                tmp[p+1][j]=0;
            continue;
        }
        de+=dep[i];
        for(int j=0;j<=de;j++)
            tmp[p+1][j]=0;
    }
    tmp[0][0]=0;
    for(int i=0;i<=de;i++)
        h[e[x].size()][i]=0;
}
signed main(){
    int u,v;
    test=read(),T=read();
    for(int i=0;i<=5000;i++)
        inv[i]=qpow(i,mo-2);
    while(T--){
        n=read();
        for(int i=1;i<n;i++){
            u=read(),v=read();
            e[u].push_back(v);
            e[v].push_back(u);
        }
        ans=0;
        init(1,0);
        dfs(1,0);
        printf("%lld\n",ans);
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++)
                f[i][j]=0;
            e[i].clear();
        }
    }
    return 0;
}
```
