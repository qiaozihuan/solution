## P11646 题解
非常好的一个题，分步来理解这道题，首先因为连通块大小大于等于 $$2$$，我们考虑，度数为一节点一定得被划分进他的唯一连边对应点的连通块，我们不妨把这些连接了度数为一的点视作关键点，那么现在这个图里面存在什么存在了一些度数为一的点，一些关键点，一些非关键点。

接下来我们证明这件事情，如果这个图存在非关键点，那么合法划分一定不止一个，怎么理解，如果连续非关键点个数不止一个，肯定有不止一种划分，否则如果这个非关键点旁边延伸可以找到关键点，那么可以归给两侧的任意一个，如果找不到关键点，唯一合法的是三元环，特判掉即可。

现在形态被化简成了度数唯一的点和关键点，对于关键点集合而言，此时需要分类，如果要求是一棵树的话，关键点集合的连边也一定得是一棵树，否则可以是一个图，这个我们分别叫做 $$T(n),G(n)$$，开始计算答案，首先枚举度数为一的点，并将其挂在其余点上，这个问题可以被理解成，把 $$n$$ 个区分小球，放进 $$m$$ 个区分盒子的方案数，这个是第二类斯特林数,此处记作 $$F(n,m)$$，此处直接递推完成就可以了，然后对于剩下点的 $$T(n)$$ 其实就是有标号无根树计数，公式是 $$n^{n-2}$$，详细证明参考 prufer 序列，如果是有标号连通图计数的话，考虑直接计数并不好完成，正难则反，先记录总方案数，减去不连通的方案，这边为了避免算重，就枚举 $$1$$ 号点的连通块大小。

$$
g_n=2^{\binom{n}{2}} - \sum_{i=1}^{n-1} g_i \times \binom{n-1}{i-1} \times 2^{n-k}{2} 
$$

即对于 $$1$$ 号点来说，有 $$g_i$$ 种连同方式，并且剩下的点随意连接，接下来就是进行计数，答案可以构成以下形式。

$$
ans_i = \sum_{i=1}^i F(n-i,i) \times \binom{n}{i} \times T(i)
$$
$$
ans_i = \sum_{i=1}^i F(n-i,i) \times \binom{n}{i} \times G(i)
$$

注意因为没有保证质数模数，需要杨辉三角预处理组合数，在有标号连通图预处理时，把二的幂次提前预处理，但需注意空间。

上述提到的组合数学可以参考这篇文章 https://www.luogu.com.cn/article/fscqsr2y

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e3+5;
int f[N][N],fac[N],c[N][N],g[N],t[N];
int pw[N*N/2];
int T,mod,id;
int qpow(int a,int b){
    int res=1;
    while(b){
        if(b&1) res=1ll*res*a%mod;
        a=1ll*a*a%mod;
        b>>=1;
    }
    return res;
}
int main(){
    cin>>T>>mod>>id;
    fac[0]=1;
    f[0][0]=1;
    for(int i=1;i<=N-5;i++) fac[i]=1ll*fac[i-1]*i%mod;
    for(int i=1;i<=N-5;i++){
        for(int j=1;j<=N-5;j++){
            f[i][j]=(1ll*f[i-1][j-1]+1ll*j*f[i-1][j]%mod)%mod;
        }
    }
    c[0][0]=1;
    for(int i=1;i<=N-5;i++){
        c[i][0]=1;
        for(int j=1;j<=i;j++) c[i][j]=(c[i-1][j]+c[i-1][j-1])%mod;
    }
    pw[0]=1;
    for(int i=1;i<=(N-5)*(N-5)/2;i++) pw[i]=1ll*pw[i-1]*2%mod;
    for(int i=1;i<=N-5;i++){
        g[i]=pw[(i-1)*i/2];
        for(int j=1;j<i;j++){
            g[i]=(g[i]-1ll*g[j]*c[i-1][j-1]%mod*pw[(i-j)*(i-j-1)/2]%mod+mod)%mod;
        }
    }
    t[1]=1;
    for(int i=2;i<=N-5;i++) t[i]=qpow(i,i-2);
    while(T--){
        int n;
        cin>>n;
        if(id==0){
            int ans=0;
            if(n==1) ans=0;
            else if(n==2) ans=1;
            else if(n==3) ans=3;
            else{
                for(int i=1;i<=n;i++){
                    ans=(ans+1ll*f[n-i][i]*c[n][i]%mod*fac[i]%mod*t[i]%mod)%mod;
                }
            }
            cout<<ans%mod<<endl;
        }
        else{
            int ans=0;
            if(n==1) ans=0;
            else if(n==2) ans=1;
            else if(n==3) ans=4;
            else{
                for(int i=1;i<=n;i++){
                    ans=(ans+1ll*f[n-i][i]*c[n][i]%mod*fac[i]%mod*g[i]%mod)%mod;
                }
            }
            cout<<ans%mod<<endl;
        }
    }
    return 0;
}
```
