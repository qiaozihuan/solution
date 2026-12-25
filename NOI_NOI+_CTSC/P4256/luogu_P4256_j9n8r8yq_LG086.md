查询区间 $\operatorname{lcm}$，查询区间 $\gcd$，查询区间所有数的公因数个数，还要支持区间修改。

每个数的值在 $[1,100]$ 之间。

---

区间 $\gcd$ 很好维护。  
区间赋值也很容易实现，是基础的线段树区间操作。  
区间所有数的公因数个数，取决于区间 $\gcd$ 的值。因为区间所有数的公因数个数就是该区间所有数的**最大公因数的因数个数**。

难点在于维护区间 $\operatorname{lcm}$。  

思考 $\operatorname{lcm}$ 是怎么计算的。  
我们都知道 $\operatorname{lcm}(a,b)=\dfrac{a\times b}{\gcd(a,b)}$。  
把 $a$ 和 $b$ 质因数分解出来，可以分别得到两个形如的 ${P}_1^{{k}_1}{P}_2^{{k}_2}\dots{P}_{m}^{{k}_{m}}$ 的式子。  
记 $P_a$ 和 $P_b$ 分别是由 $a$ 和 $b$ 的质因子构成的集合，而 $P_{\operatorname{lcm}}$ 是由 $\operatorname{lcm}(a,b)$ 的质因子构成的集合，那么一定有 $P_a\cup P_b = P_{\operatorname{lcm}}$。也就是说，最小公倍数的质因子集合就是 $a$ 和 $b$ 质因子集合的并集。并且，对于最小公倍数任意的一个质因子，它的幂次就是它在 $a$ 和 $b$ 质因子中出现的幂次的**最大值**。

不难发现本题的值域非常小，最大只有 $100$。在 $[1,100]$ 的范围内只有 $25$ 个质数。而 $2^7=128>100$，说明每个质数出现的最大幂次不超过 $6$，非常小。

这启发我们，可以维护一段区间内这 $25$ 个质数出现的**最大幂次**，通过这个可以计算出区间 $\operatorname{lcm}$。  
而且由于 $a_i\le 100$，我们可以预处理 $1$ 到 $100$ 之间每个数的**质因数分解的结果**以及每个数**正因数个数**，方便后续实现。

所以，我们可以用**线段树**，维护区间最大公因数，维护区间每个质数出现的最大幂次，还有带上一个区间赋值的懒标记。  
更新节点信息的时候，可以暴力枚举每个质数，直接更新。  

求最大公因数带一个 $\log V$，其中 $V\le 100$ 表示值域。$\pi(V)$ 表示不超过 $V$ 的质数数量，维护质因子的信息带一个 $\pi(V)$ 的常数。  
这样单次查询区间最小公倍数以及区间赋值是 $O(\pi(V) \log n)$ 的，而区间查询最大公因数以及区间公因数个数是 $O(\log n \log V)$ 的。

然后就做完了。

---

实现不难。

:::info[示例]

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 3e5 + 5;
static char ibuf[1<<22],*iS=ibuf,*iT=ibuf;
inline char gc(){if(iS==iT){iT=(iS=ibuf)+fread(ibuf,1,1<<22,stdin);if(iS==iT)return EOF;}return *iS++;};
inline ll rd(){ll f=1,x=0;char c=gc();while(!isdigit(c)){if(c=='-')f=-f;c=gc();}while(isdigit(c))x=x*10+c-48,c=gc();return x*f;};
inline void wt(ll x){if(x<0)putchar('-'),x=-x;if(x==0)putchar('0');static short s[20],t=0;while(x)s[++t]=x%10,x/=10;while(t)putchar(s[t--]+48);};
int n,q,a[N];
int id[105];
int pri[105][25];
int sz[105];
vector<int>prime;
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
int gcd[N<<2];
int chg[N<<2];
int cnt[N<<2][25];
inline void pushup(int k){
 gcd[k]=__gcd(gcd[ls],gcd[rs]);
 for(int i=0;i<25;i++)
  cnt[k][i]=max(cnt[ls][i],cnt[rs][i]);
}
inline void build(int k,int l,int r){
 if(l==r){
  gcd[k]=a[l];
  for(int i=0;i<25;i++)cnt[k][i]=pri[a[l]][i];
  return;
 }
 build(ls,l,mid);build(rs,mid+1,r);
 pushup(k);
}
inline void apply(int k,int v){
 gcd[k]=chg[k]=v;
 for(int i=0;i<25;i++)cnt[k][i]=pri[v][i];
}
inline void update(int k,int l,int r,int x,int y,int v){
 if(x<=l and r<=y){
  apply(k,v);return;
 }
 if(chg[k]){
  apply(ls,chg[k]);apply(rs,chg[k]);chg[k]=0;
 }
 if(x<=mid)update(ls,l,mid,x,y,v);
 if(y>=mid+1)update(rs,mid+1,r,x,y,v);
 pushup(k);
}
inline int query_gcd(int k,int l,int r,int x,int y){
 if(x<=l and r<=y)return gcd[k];
 if(chg[k]){
  apply(ls,chg[k]);apply(rs,chg[k]);chg[k]=0;
 }
 int re=0;
 if(x<=mid)re=query_gcd(ls,l,mid,x,y);
 if(y>=mid+1)re=__gcd(re,query_gcd(rs,mid+1,r,x,y));
 return re;
}
int re_pri[25];
inline void query_lcm(int k,int l,int r,int x,int y){
 if(x<=l and r<=y){
  for(int i=0;i<25;i++)
   re_pri[i]=max(re_pri[i],cnt[k][i]);
  return;
 }
 if(chg[k]){
  apply(ls,chg[k]);apply(rs,chg[k]);chg[k]=0;
 }
 if(x<=mid)query_lcm(ls,l,mid,x,y);
 if(y>=mid+1)query_lcm(rs,mid+1,r,x,y);
}
#undef ls
#undef rs
#undef mid
int main(){
 for(int x=2;x<=100;x++){
  bool flag=1;id[x]=-1;
  for(int i=2;flag and i*i<=x;i++)
   if(x%i==0)flag=0;
  if(flag)prime.push_back(x),id[x]=prime.size()-1;
 }
 for(int x=2;x<=100;x++){
  int y=x;
  for(int p:prime)if(p*p<=y){
   if(y%p==0){
    int cnt=0;
    while(y%p==0)y/=p,cnt++;
    pri[x][id[p]]=cnt;
   }
  }else break;
  if(y>1)pri[x][id[y]]=1;
 }
 for(int x=1;x<=100;x++)
  for(int i=1;i<=x/i;i++)
   if(x%i==0){
    sz[x]++;
    if(i*i!=x)sz[x]++;
   }
 n=rd(),q=rd();
 for(int i=1;i<=n;i++)
  a[i]=rd();
 build(1,1,n);
 while(q--){
  char op=gc();int x,y;ll p;
  while(op!='L' and op!='G' and op!='C' and op!='S')
   op=gc();
  x=rd(),y=rd(),p=rd();
  if(op=='L'){
   for(int i=0;i<25;i++)re_pri[i]=0;
   query_lcm(1,1,n,x,y);
   ll ans=1%p;
   for(int i=0;i<25;i++){
    for(int _=0;_<re_pri[i];_++)
     ans=ans*1ll*prime[i]%p;
   }
   wt(ans);puts("");
  }
  if(op=='G'){
   wt(query_gcd(1,1,n,x,y)%p);puts("");
  }
  if(op=='C'){
   update(1,1,n,x,y,p);
  }
  if(op=='S'){
   wt(sz[query_gcd(1,1,n,x,y)]%p);puts("");
  }
 }
 return 0;
}
```

:::
