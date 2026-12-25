这么古早的题还能交题解吗/yiw

---

首先如果 $G \nmid L$ 或 $X \nmid L$ 一定无解，否则令 $L,X,N$ 都除以 $G$，问题等价于：

> 在 $[1,N]$ 中选一些数，要求选 $X$，并且选择数的 $\gcd=1$ 且 $\operatorname{lcm}=L$。

将 $L$ 质因数分解：

$$L = \prod\limits_{i=1}^k p_i^{\alpha_i}$$

则我们选的数都是 $L$ 的因数，设因数集合为 $\mathbb F$。则有 $|\mathbb F| \le 768$（打表得到）。

考虑选的数集 $T \subseteq \mathbb F$。该集合满足：

+ $\forall i \in [1,k], \exists x \in T$ 满足 $p_i^{\alpha_i} \mid x$；
+ $\forall i \in [1,k], \exists x \in T$ 满足 $p_i \nmid x$。

由于 $\omega(10^8)=8$，那么考虑状压 dp，设 $f_{S_1+S_2}$ 表示 $S_1$ 状态的 $p_i$ 已经拿到了最高次幂，$S_2$ 状态的 $p_i$ 已经拿到了最低次幂（即零次幂）。这里两个二进制数**按位拼接**成 $S_1+S_2$。

用 $2\omega(L)$ 位二进制数 $a_x$ 表示第 $x$ 个数的贡献：

+ 前 $\omega(L)$ 位 $[p_i^{\alpha_i} \mid x]$；
+ 后 $\omega(L)$ 位 $[p_i \nmid x]$。

dp 转移也很显然，假设从前往后扫：

$$f_{S_1+S_2} \to f_{(S_1+S_2) \operatorname{or} a_x}$$

这里 $\operatorname{or}$ 是二进制**或**。

这道题有个 $x$ 必须选的限制，考虑如何处理。我们运用经典 trick，设前缀处理到第 $i$ 个数时 dp 值为 $f_{i,S_1+S_2}$，后缀处理到第 $i$ 个数时 dp 值为 $g_{i,S_1+S_2}$。

设 $a_x$ 是第 $i$ 个数，则我们可以直接套用 $f_{i-1}$ 和 $g_{i+1}$。分析操作可知，实际上是求解他们的 **or 卷积** $h = f_{i-1}*g_{i+1}$。

求出之后，对答案有贡献的 $h_{j}$ 满足 $j \operatorname{or} a_x$ 的结果为全集，暴力求即可。

---

笑点解析：我质因数代码写挂了调了 1d。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=805,M=9,K=1<<16,mod=1e9+7;
int n,tg,l,q,w,p[M],a[M],pw[N];
int tot,num[N],ret[N],f[N][K],g[N][K],h[K];
map<int,int>mp;

int qp(int a,int b){
    int ret=1;
    for(;b;b>>=1,(a*=a)%=mod)
        if(b&1)(ret*=a)%=mod;
    return ret;
}

int calc(int x){
    int s1=0,s2=0;
    for(int i=1;i<=w;i++){
        int cnt=0;
        while(x%p[i]==0){
            x/=p[i];
            cnt++;
        }
        if(cnt==0)s1|=(1<<(i-1));
        if(cnt==a[i])s2|=(1<<(i-1));
    }
    return s1|(s2<<w);
}

void dfs(int u,int prod){
    if(u==w+1){if(prod<=n)num[++tot]=prod;return;}
    for(int i=0;i<=a[u];i++){
        if(prod>n)return;
        dfs(u+1,prod);
        prod*=p[u];
    }
}

void FMT_or(int*a,int typ=1){
    for(int i=1;i<K;i<<=1)
    for(int j=0;j<K;j+=i<<1)
    for(int k=0;k<i;k++)
        (a[i+j+k]+=a[j+k]*typ+mod)%=mod;
}

void solve(){
    int x;cin>>x;
    if(x%tg){cout<<"0\n";return;}x/=tg;
    if(l%x||x>n){cout<<"0\n";return;}
    int ax=calc(x),pos=lower_bound(num+1,num+tot+1,ax)-num;
    cout<<ret[pos]<<'\n';
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n>>tg>>l>>q;
    if(l%tg){
        while(q--)cout<<"0\n";
        return 0;
    }
    l/=tg,n/=tg;int tmp=l;
    for(int i=2;i*i<=tmp;i++){
        if(tmp%i!=0)continue;p[++w]=i;
        while(tmp%i==0){a[w]++;tmp/=i;}
    }
    if(tmp>1){p[++w]=tmp;a[w]=1;}
    dfs(1,1);
    for(int i=1;i<=tot;i++){
        num[i]=calc(num[i]);
        mp[ num[i] ]++;
    }
    sort(num+1,num+tot+1);
    tot=unique(num+1,num+tot+1)-num-1;
    for(int i=1;i<=tot;i++)
        pw[i]=qp(2,mp[ num[i] ])-1;
    f[0][0]=g[tot+1][0]=1;
    for(int i=0;i<tot;i++)for(int j=0;j<K;j++){
        if(!f[i][j])continue;
        (f[i+1][j]+=f[i][j])%=mod;
        (f[i+1][ j|num[i+1] ]+=f[i][j]*pw[i+1]%mod)%=mod;
    }
    for(int i=tot+1;i>1;i--)for(int j=0;j<K;j++){
        if(!g[i][j])continue;
        (g[i-1][j]+=g[i][j])%=mod;
        (g[i-1][ j|num[i-1] ]+=g[i][j]*pw[i-1]%mod)%=mod;
    }
    for(int i=0;i<=tot;i++)FMT_or(f[i]),FMT_or(g[i+1]);
    int mx=(1<<(w<<1))-1;
    for(int i=1;i<=tot;i++){
        for(int j=0;j<K;j++)h[j]=f[i-1][j]*g[i+1][j]%mod;
        FMT_or(h,-1);
        for(int j=0;j<K;j++)
            if((j|num[i])==mx)
                ret[i]=(ret[i]+h[j])%mod;
        (ret[i]*=qp(2,mp[ num[i] ]-1))%=mod;
    }
    while(q--)solve();
}
```
