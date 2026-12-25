以下认为 $n,m,V$ 同阶。

---

将 $h_i$ 质因数分解，则现在对于每个质数 $p$，要求
$$
\sum_i\sum_j\min(c_i,c_j)
$$
其中 $c_i$ 表示 $h_i$ 中 $p$ 作为质因子出现次数。

先考虑对于一个  $p$ 如何快速解决。

观察到 $c_i$ 只有 $\log n$，因此设 $s_{i,j}$ 表示前 $i$ 个数有多少个 $c_i\ge j$，则原式变为
$$
\sum_i\sum_j\sum_k[c_i\ge k][c_j\ge k]\\
=\sum_k\sum_i[c_i\ge k]\sum_j[c_j\ge k]\\
=\sum_kf(s_{r,k}-s_{l-1,k})
$$
其中 $f(i)=\frac{i(i-1)}{2}$，即从 $i$ 个数中无序选出两个不同的数。

观察到一个数最多只有一个质因子 $>\sqrt n$，因此对于 $\le\sqrt n$ 的 $p$ 如上处理。然后，令 $x_i$ 表示 $h_i$ 中 $>\sqrt n$ 的那个质因子（没有则为 $1$），则需要求出
$$
\prod_pp^{f(cnt_p)}
$$
其中 $cnt_p$ 为 $p$ 在 $l$ 到 $r$ 中出现次数。$cnt$ 显然是可以用莫队维护的，每加入一个数就把答案乘上 $x_i^{cnt_{x_i}}$ **再更新** $cnt_{x_i}$，删去则更新 $cnt_{x_i}$ **再乘上** $x_i^{cnt_{x_i}}$ 的逆元。这一部分可以用光速幂做到单次 $O(1)$。

时间复杂度分析：光速幂预处理 $O(\frac{n\sqrt n}{\ln n})$，$\le \sqrt n$ 的部分 $O(\frac{n\sqrt n\log n}{\ln\sqrt n})=O(n\sqrt n)$，莫队部分 $O(n\sqrt n)$，总时间复杂度 $O(n\sqrt n)$。

空间复杂度主要是光速幂的 $O(\frac{n\sqrt n}{\ln n})$，剩下的忽略。
:::success[code]
代码实现不是很精细，$c$ 数组实际上可以边遍历 $p$ 边处理，把这部分的空间复杂度优化到 $O(n)$。
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1e5+5,mod=998244353,B=320,LG=20,PB=100,P=1e4;
int qpow(int a,int b){int s=1;for(;b;a=1ll*a*a%mod,b>>=1)if(b&1)s=1ll*s*a%mod;return s;}
struct Node{
    int a[B],b[B],ia[B],ib[B];
    void init(int p){
        int base;
        a[0]=1,base=p;
        for(int i=1;i<B;i++) a[i]=1ll*a[i-1]*base%mod;
        b[0]=1,base=1ll*a[B-1]*p%mod;
        for(int i=1;i<B;i++) b[i]=1ll*b[i-1]*base%mod;
        ia[0]=1,base=qpow(a[1],mod-2);
        for(int i=1;i<B;i++) ia[i]=1ll*ia[i-1]*base%mod;
        ib[0]=1,base=qpow(b[1],mod-2);
        for(int i=1;i<B;i++) ib[i]=1ll*ib[i-1]*base%mod;
    }
    int pow(int x){return 1ll*a[x%B]*b[x/B]%mod;}
    int inv(int x){return 1ll*ia[x%B]*ib[x/B]%mod;}
}pw[P];
int n,m,c[N][PB],x[N],ans[N],id[N],l[N],r[N],s[N][LG];
bool f[N];
int dec(int x,int a[]){
    for(int i=2;i<B;i++){
        if(f[i]) continue ;
        while(x%i==0) a[id[i]]++,x/=i;
    }
    return id[x];
}
void init(){
    int cnt=1;
    id[1]=1;
    for(int i=2;i<N;i++)
        if(!f[i]){
            id[i]=++cnt;
            if(i<B) for(int j=i*i;j<N;j+=i) f[j]=1; 
        }
    for(int i=1;i<N;i++) if(id[i]) pw[id[i]].init(i);
}
namespace Solve1{
    int bl[N],s=1,L=1,R,cnt[P];
    void init(){for(int i=1;i<N;i++) bl[i]=i/B;}
    struct ques{int l,r,id;}q[N];
    bool cmp(ques a,ques b){return bl[a.l]!=bl[b.l]?bl[a.l]<bl[b.l]:bl[a.l]&1?a.r<b.r:a.r>b.r;}
    void add(int x){s=1ll*s*pw[x].pow(cnt[x]++)%mod;}
    void del(int x){s=1ll*s*pw[x].inv(--cnt[x])%mod;}
    void main(){
        init();
        for(int i=1;i<=m;i++) q[i]=ques{l[i],r[i],i};
        sort(q+1,q+m+1,cmp);
        for(int i=1;i<=m;i++){
            while(L>q[i].l) add(x[--L]);
            while(R<q[i].r) add(x[++R]);
            while(L<q[i].l) del(x[L++]);
            while(R>q[i].r) del(x[R--]);
            ans[q[i].id]=1ll*ans[q[i].id]*s%mod;
        }
    }
}
signed main(){
    // freopen("3.in","r",stdin);
    // freopen("3.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    init();
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        int h;
        cin>>h;
        x[i]=dec(h,c[i]);
    }
    for(int i=1;i<=m;i++) cin>>l[i]>>r[i],ans[i]=1;
    for(int v=2;v<B;v++){
        if(f[v]) continue ;
        int V=0;
        for(int i=1;i<=n;i++) V=max(V,c[i][id[v]]);
        for(int j=1;j<=V;j++)
            for(int i=1;i<=n;i++)
                s[i][j]=s[i-1][j]+(c[i][id[v]]>=j);
        for(int i=1;i<=m;i++){
            int res=0;
            for(int j=1;j<=V;j++){
                int cnt=s[r[i]][j]-s[l[i]-1][j];
                res=(res+1ll*cnt*(cnt-1)/2)%(mod-1);
            } 
            ans[i]=1ll*ans[i]*qpow(v,res)%mod;
        }
    }
    Solve1::main();
    for(int i=1;i<=m;i++) cout<<ans[i]<<'\n';
    return 0;
}/*
*/
```
:::
