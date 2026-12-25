## 前言

https://www.luogu.com.cn/problem/P12639

https://www.luogu.com.cn/problem/P4099

上面两个题是这个题的强化版，具体地 $n\le 3000$，树是任意的。

本题解讲述的做法可以通过上面两个强化版，代码是这个题自己的代码。

## 题目分析

我不太清楚容不容易发现：这个题一个子树内的排序之后我们只关心根节点 $u$ 的位置，因为符号都是相对 $u$ 来说的，我们完全不关心其他信息。

因此我们设 $f_{u,i}$ 表示 $u$ 为根的子树内根排在 $i$ 的方案数。

其实这个题做完了。考虑转移的时候合并子树 $v$，我们约定 $i$ 是新的根排名，$j$ 是原来根的排名，$k$ 是 $v$ 的排名（代码中字母和这里约定的略有不同）。有式子 $f_{u,i}=\sum\limits_{j=1}\sum\limits_{k}f_{u,j}f_{v,k}\binom{i-1}{j-1}\binom{S_u+S_v-i}{S_u-j}$。这里 $S_u$ 只包含已经合并的部分，这两个系数的意义分别是在 $u$ 前面插入 $i-j$ 个 $v$ 子树内的数，以及 $u$ 后面类似的插入。至于大小关系的限制，这个可以转化成 $k$ 的范围的限制。

暴力做时间复杂度 $O(n^4)$，恰好可以过这个题。由于你发现组合数其实和 $k$ 无关，可以对 $f$ 做前缀和优化，这样时间复杂度是 $O(n^3)$。考虑这个复杂度其实和树形背包完全一致，因为你枚举的 $i,j$ 相当于 $j$ 是 $S_u$ 的，$i$ 其实是 $j$ 加上一个 $O(S_v)$ 的数搞出来的，所以需要的枚举量就是 $S_u\times S_v$，根据树形背包这个东西是 $O(n^2)$ 的，加强版可以通过。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=101,p=1e9+7;
int T,n,fac[N],invfac[N],siz[N],f[N][N],tmp[N],sum[N][N];
string s;
vector<array<int,2> >e[N];
int qpow(int a,int b){
    int ret=1;
    a%=p;
    while(b){
        if(b&1)
            (ret*=a)%=p;
        (a*=a)%=p,b>>=1;
    }
    return ret;
}
int inv(int x){
    return qpow(x,p-2);
}
void init(){
    fac[0]=1;
    for(int i=1;i<N;i++)
        (fac[i]=fac[i-1]*i)%=p;
    invfac[N-1]=inv(fac[N-1]);
    for(int i=N-2;i>=0;i--)
        (invfac[i]=invfac[i+1]*(i+1))%=p;
    return;
}
int Choose(int a,int b){
    return fac[a]*(invfac[a-b]*invfac[b]%p)%p;
}
int dfs_info(int u){
    siz[u]=1;
    for(auto[v,w]:e[u])
        siz[u]+=dfs_info(v);
    return siz[u];
}
void dp(int u){
    f[u][1]=1;
    for(auto[v,w]:e[u])
        dp(v);
    for(int cursiz=1;auto[v,w]:e[u]){
        for(int i=1;i<=cursiz;i++)
            tmp[i]=f[u][i],f[u][i]=0;
        for(int i=1;i<=cursiz;i++)
            for(int j=0,fv;j<=siz[v];j++){
                if(w>0)
                    fv=(sum[v][siz[v]]-sum[v][j])%p;
                else
                    fv=sum[v][j];
                (f[u][i+j]+=(tmp[i]*fv%p)*(Choose(i+j-1,i-1)*Choose(cursiz+siz[v]-i-j,cursiz-i)%p))%=p;
            }
        cursiz+=siz[v];
    }
    for(int i=1;i<=siz[u];i++)
        (sum[u][i]=sum[u][i-1]+f[u][i])%=p;
    return;
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    init();
    cin>>n>>s;
    for(int i=2;i<=n;i++)
        e[i/2].push_back({i,s[i-2]=='<'?1:-1});
    dfs_info(1),dp(1);
    println("{}",(sum[1][n]%p+p)%p);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
