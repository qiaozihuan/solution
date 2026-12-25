[题目传送门](https://www.luogu.com.cn/problem/P17248)

## 思路：

好像是最近做到的没有那么困难的 DS 题。

首先显然的有 $x \oplus y \le 2 \times \max(x,y)$，那么对于任何一个大于 $2$ 的数，直接拿出来乘进贡献里一定不劣于拿去异或。

对于等于 $0$ 的数也是好做的，只要整个查询到区间不是全为 $0$，就可以视作不存在。

那么只用考虑 $1$ 的数了，显然我们可以把 $1$ 异或到一个偶数上面使其加一来增大答案，进一步地，把 $1$ 异或到小的偶数上一定更优于异或到一个大偶数上，这也是容易看出来的。

所以我们只需要写一个数据结构，维护：

1. 区间奇数之积 $S_1$，区间偶数之积 $S_2$。
2. 区间任意前 $k$ 小的偶数之积 $V_{k,1}$。
3. 区间 $+1$ 后任意前 $k$ 小的奇数之积 $V_{k,2}$。

答案就是 $\frac{S_1S_2V_{k,2}}{V_{k,1}}$，全部可以主席树维护，具体维护的方式也可以看看代码，于是这题就做完了。

注意特判序列中有偶数 $998244352$ 且它是前 $k$ 小的偶数时，需要输出 $0$，因为显然不能计算 $998244353$ 在 $\bmod 998244353$ 意义下的逆元。

复杂度算上逆元是两只 $\log$。

::::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int mod=998244353;
const int N=500005;
const int M=10000005;
int cnt;
int rt[N],lc[M],rc[M],sum[M],z0[M],z1[M];
int p0[M],p1[M];
int a[N],b[N],nz[N],one[N],zz[N],pre[N];
int n,m,tot;
inline int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-')f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=x*10+ch-48;
        ch=getchar();
    }
    return x*f;
}
void write(int x){
    if(x<0)putchar('-'),x=-x;
    if(x<10)putchar(x+'0');
    else write(x/10),putchar(x%10+'0');
}
ll ksm(ll a,ll b){
    ll ans=1;
    while(b){
        if(b&1)ans=ans*a%mod;
        a=a*a%mod;
        b>>=1;
    }
    return ans;
}
inline int g0(int x){
    return x?p0[x]:1;
}
inline int g1(int x){
    return x?p1[x]:1;
}
void pushup(int x){
    sum[x]=sum[lc[x]]+sum[rc[x]];
    z0[x]=z0[lc[x]]+z0[rc[x]];
    z1[x]=z1[lc[x]]+z1[rc[x]];
    p0[x]=(ll)g0(lc[x])*g0(rc[x])%mod;
    p1[x]=(ll)g1(lc[x])*g1(rc[x])%mod;
}
int modify(int q,int l,int r,int x){
    int t=++cnt;
    lc[t]=lc[q];
    rc[t]=rc[q];
    sum[t]=sum[q]+1;
    z0[t]=z0[q];
    z1[t]=z1[q];
    p0[t]=g0(q);
    p1[t]=g1(q);
    if(l==r){
        int v=b[l]%mod;
        int w=(v+1)%mod;
        if(!v)z0[t]++;
        else p0[t]=(ll)p0[t]*v%mod;
        if(!w)z1[t]++;
        else p1[t]=(ll)p1[t]*w%mod;
        return t;
    }
    int mid=l+r>>1;
    if(x<=mid)lc[t]=modify(lc[q],l,mid,x);
    else rc[t]=modify(rc[q],mid+1,r,x);
    pushup(t);
    return t;
}
struct node{
    int c,x,y;
    ll a,b,d,e;
};
void add(node &s,int q,int v){
    s.c+=sum[v]-sum[q];
    s.x+=z0[v]-z0[q];
    s.y+=z1[v]-z1[q];
    s.a=s.a*g0(v)%mod;
    s.b=s.b*g0(q)%mod;
    s.d=s.d*g1(v)%mod;
    s.e=s.e*g1(q)%mod;
}
void query(int q,int v,int l,int r,int k,node &s){
    if(!k)return;
    if(l==r){
        int x=b[l]%mod;
        int y=(x+1)%mod;
        s.c+=k;
        if(!x)s.x+=k;
        else s.a=s.a*ksm(x,k)%mod;
        if(!y)s.y+=k;
        else s.d=s.d*ksm(y,k)%mod;
        return;
    }
    int mid=l+r>>1;
    int x=sum[lc[v]]-sum[lc[q]];
    if(k<=x)query(lc[q],lc[v],l,mid,k,s);
    else{
        add(s,lc[q],lc[v]);
        query(rc[q],rc[v],mid+1,r,k-x,s);
    }
}
signed main(){
    n=read();
    m=read();
    for(int i=1;i<=n;i++){
        a[i]=read();
        if(a[i]&&!(a[i]&1))b[++tot]=a[i];
    }
    sort(b+1,b+tot+1);
    tot=unique(b+1,b+tot+1)-b-1;
    pre[0]=1;
    for(int i=1;i<=n;i++){
        nz[i]=nz[i-1]+(a[i]!=0);
        one[i]=one[i-1]+(a[i]==1);
        zz[i]=zz[i-1];
        pre[i]=pre[i-1];
        if(a[i]&&a[i]!=1){
            int x=a[i]%mod;
            if(!x)zz[i]++;
            else pre[i]=(ll)pre[i]*x%mod;
        }
        rt[i]=rt[i-1];
        if(a[i]&&!(a[i]&1)){
            int x=lower_bound(b+1,b+tot+1,a[i])-b;
            rt[i]=modify(rt[i],1,tot,x);
        }
    }
    while(m--){
        int l=read();
        int r=read();
        if(nz[r]==nz[l-1]){
            puts("0");
            continue;
        }
        int k=one[r]-one[l-1];
        int c=sum[rt[r]]-sum[rt[l-1]];
        if(k>c)k=c;
        node s={0,0,0,1,1,1,1};
        if(k)query(rt[l-1],rt[r],1,tot,k,s);
        int z=zz[r]-zz[l-1]-s.x+s.y;
        if(z){
            puts("0");
            continue;
        }
        ll up=(ll)pre[r]*s.d%mod*s.b%mod;
        ll dn=(ll)pre[l-1]*s.e%mod*s.a%mod;
        write(up*ksm(dn,mod-2)%mod);
        putchar('\n');
    }
    return 0;
}
```


::::
