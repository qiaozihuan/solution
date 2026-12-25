部分分的 $k \le 2$ 以及抽象的 $\in [10^5,10^6]$ 确实可以说明一些性质。

首先值域是 $\log$ 级别的，而每个数的个数又很多，所以不难想到有很多方案的和其实是一样的。

打个爆搜验证一下发现确实是这样的，且大量的 $k$ 与 $k=1$ 时的答案相等。

---

- $n \le 28$

由于优美度之和相同的方案很多，且 $n>28$ 时前 $10^{18}$ 小的方案均与 $k=1$ 时的答案相同，所以考虑对 $n \le 28$ 的情况跑 DP。

这个时候的和比较小，打个表发现最大的优美度之和似乎是 $9056$，可用的数 $\in [1,5]$。

那么就可以设 $f_{i,j,l,r,p,q}$ 表示选了 $i$ 个 $1$，$j$ 个 $2$，$l$ 个 $3$，$r$ 个 $4$，$p$ 个 $5$，优美度之和为 $q$ 的方案数。

那么转移就很简单了，枚举已有的 $1,2,3,4,5$ 的个数和当前优美度之和即可。

---

- $n > 28$

$k=1$ 时可以进行贪心：把所有数从小到大排序，从中间开始向两边排开。

因为值相同的数的个数很好算，所以只要 $\mathcal{O}(\log n)$ 地模拟这个过程即可。

即维护 $l,r$ 表示当前要从左边的 $l$ 和右边的 $r$ 开始放数，设当前左端和右端均要移动 $w$ 位，则产生 $2i\sum\limits_{j=l-w+1}^l j(n-j+1)$ 的贡献，特殊处理只移动左 / 右一端的情况。

---

代码中 `qsum(l,r)` 表示 $\sum\limits_{i=l+1}^r i$，`qsqr(l,r)` 表示 $\sum\limits_{i=l+1}^r i^2$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int P=998244353,lim=9056;
const int inv2=499122177,inv6=166374059;
void md(int &x,int y) { ((x+=y)>=P)&&(x-=P); }

int T,n,k,cnt[6],fac[16],tot[29];
int f[17][9][5][3][2][9100];
int sum(int x) { return (x%P)*((x+1)%P)%P*inv2%P; }
int qsum(int l,int r) { return (sum(r)+P-sum(l))%P; }
int sqr(int x) { return (x%P)*((x+1)%P)%P*((2*x+1)%P)%P*inv6%P; }
int qsqr(int l,int r) { return (sqr(r)+P-sqr(l))%P; }

void odd() {
    int limit=__lg(n)+1;
    vector<int>num(limit+1);
    for(int i=1;i<=limit;++i) num[i]=(n>>i)+(n>>(i-1)&1)-(i==1);
    int l=n>>1,r=l+2,res=((l+1)%P)*((l+1)%P)%P; bool typ=false;
    for(int i=1;i<=limit;++i) {
        if(typ) md(res,(r%P)*((n-r+1)%P)%P*i%P),++r,--num[i],typ=false;
        if(!num[i]) continue; int now=num[i]>>1;
        md(res,2*((n+1)%P*qsum(l-now,l)%P+P-qsqr(l-now,l))%P*i%P),l-=now,r+=now;
        if(num[i]&1) md(res,(l%P)*((n-l+1)%P)%P*i%P),--l,typ=true;
    }
    cout<<res<<"\n";
}

void even() {
    int limit=__lg(n)+1;
    vector<int>num(limit+1);
    for(int i=1;i<=limit;++i) num[i]=(n>>i)+(n>>(i-1)&1);
    int l=n>>1,r=l+1,res=0; bool typ=false;
    for(int i=1;i<=limit;++i) {
        if(typ) md(res,(r%P)*((n-r+1)%P)%P*i%P),++r,--num[i],typ=false;
        int now=num[i]>>1;
        if(now) md(res,2*((n+1)%P*qsum(l-now,l)%P+P-qsqr(l-now,l))%P*i%P),l-=now,r+=now,num[i]&=1;
        if(num[i]) md(res,(l%P)*((n-l+1)%P)%P*i%P),--l,typ=true;
    }
    cout<<res<<"\n";
}

void solve() {
    cin>>n>>k;
    if(n>28) return (n&1)?odd():even();
    int limit=__lg(n)+1,bas=1;
    memset(cnt,0,sizeof(int)*6);
    for(int i=1;i<=n;++i) ++cnt[__lg(i&(-i))+1],tot[i]=i*(n-i+1);
    sort(tot+1,tot+1+n);
    for(int i=1;i<=limit;++i) bas*=fac[cnt[i]];
    f[0][0][0][0][0][0]=1;
    for(int i=0;i<=cnt[1];++i)
        for(int j=0;j<=cnt[2];++j)
            for(int l=0;l<=cnt[3];++l)
                for(int r=0;r<=cnt[4];++r)
                    for(int p=0;p<=cnt[5];++p) {
                        int all=i+j+l+r+p;
                        if(!all) continue;
                        for(int q=0;q<=lim;++q) {
                            int &now=f[i][j][l][r][p][q]; now=0;
                            if(i&&q>=tot[all]) now+=f[i-1][j][l][r][p][q-tot[all]];
                            if(j&&q>=2*tot[all]) now+=f[i][j-1][l][r][p][q-2*tot[all]];
                            if(l&&q>=3*tot[all]) now+=f[i][j][l-1][r][p][q-3*tot[all]];
                            if(r&&q>=4*tot[all]) now+=f[i][j][l][r-1][p][q-4*tot[all]];
                            if(p&&q>=5*tot[all]) now+=f[i][j][l][r][p-1][q-5*tot[all]];
                        }
                    }
    for(int i=0;i<=lim;++i)
        if((k-=bas*f[cnt[1]][cnt[2]][cnt[3]][cnt[4]][cnt[5]][i])<=0)
            return cout<<i<<"\n",void();
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>T,fac[0]=1;
    for(int i=1;i<16;++i) fac[i]=fac[i-1]*i;
    while(T--) solve();
    return 0;
}
```
