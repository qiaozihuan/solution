## [[P7435] 简单的排列计数](https://www.luogu.com.cn/problem/P7435)

考虑从小到大依次将每个数插入序列，那么显然每次插入 $i$ 都可以增加 $j$ 个逆序对和 $i^j$ 的权值 $(j \in [0,i))$。那么就能直接 $\text{dp}$ 了。

考虑优化，发现每次插入 $i$ 就相当于乘上了 $\frac {1-(ix)^i}{1-ix}$。那么最后的答案就是

$$\prod\limits_{i=1}^n \frac {1-(ix)^i}{1-ix}$$
$$=\prod\limits_{i=1}^n \frac {\exp(\ln(1-(ix)^i))}{\exp(\ln(1-ix))}$$
$$=exp(\sum\limits_{i=1}^n \ln(1-(ix)^i)-\ln(1-ix))$$
$$=\exp(\sum\limits_{i=1}^n \int \frac {-i^{i+1}x^{i-1}}{1-(ix)^i}dx-\int \frac {-i}{1-ix}dx)$$
$$=\exp(\int (\sum\limits_{i=1}^n \sum\limits_{j \ge 0} -i^{i+1} x^{i-1} (ix)^{ij} - \sum\limits_{i=1}^n \sum\limits_{j \ge 0} - i(ix)^j)dx)$$
$$=\exp(\sum\limits_{i=1}^n \sum\limits_{j \ge 1} - \frac{i^{ij} x^{ij}}j + \sum\limits_{i=1}^n \sum\limits_{j \ge 1} \frac {i^j x^j}j)$$

对于前面的和式，只需要暴力算就行了，~~~~复杂度为调和级数 $O(n \log n)$。

对于后面的和式，发现

$$\sum\limits_{i=0}^n \sum\limits_{j \ge 0} \frac {(ix)^j}{j!}$$
$$\sum\limits_{i=0}^n \sum\limits_{j \ge 0} \frac {(ix)^j}{j!}$$
$$=\sum\limits_{i=0}^n e^{ix}$$
$$=\frac {1-e^{(n+1)x}}{1-e^x}$$

算出来后将 $0$ 次项置为 $0$，并且将 $i$ 次项乘上 $(i-1)!$ 就行了。最后复杂度 $O(n \log n)$。

### Code:
```cpp
#include<bits/stdc++.h>
#define ll long long
#define pn putchar('\n')
#define mset(a,x) memset(a,x,sizeof a)
#define mcpy(a,b) memcpy(a,b,sizeof a)
#define all(a) a.begin(),a.end()
#define fls() fflush(stdout)
#define int ll
#define mod 998244353
#define N 524288
#define maxn 200005
using namespace std;
int re()
{
    int x=0;
    bool t=1;
    char ch=getchar();
    while(ch>'9'||ch<'0')
        t=ch=='-'?0:t,ch=getchar();
    while(ch>='0'&&ch<='9')
        x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
    return t?x:-x;
}
int ksm(int x,int y)
{
    int ret=1;
    while(y)
    {
        if(y&1)ret=ret*x%mod;
        x=x*x%mod,y>>=1;
    }
    return ret;
}
void dq(int &x)
{
    if(x>=mod)x-=mod;
    if(x<0)x+=mod;
}
void swap(int& x,int& y)
{
    x^=y^=x^=y;
}
namespace polynomial
{
    int gn[N<<1],gi[N<<1],rev[N<<1],iv[N+1];
    void poly_init()
    {
        for(int i=1;i<=N;i<<=1)
        {
            gn[i]=ksm(3,(mod-1)/i);
            gi[i]=ksm(gn[i],i-1);
        }
        gn[0]=gi[0]=1;
        for(int i=1;i<N<<1;i++)
        {
            int j=1<<__lg(i);
            gn[i]=gn[i-1]*gn[j]%mod;
            gi[i]=gi[i-1]*gi[j]%mod;
        }
        for(int i=2;i<=N;i<<=1)
        {
            for(int j=i;j<i<<1;j++)
            {
                rev[j]=rev[j-i>>1|i]>>1;
                if(j&1)
                    rev[j]|=i>>1;
            }
        }
        iv[0]=iv[1]=1;
        for(int i=2;i<=N;i++)
            iv[i]=(mod-mod/i)*iv[mod%i]%mod;
    }
    int getn(int n)
    {
        if(n==1)
            return 1;
        return 1<<__lg(n-1)+1;
    }
    struct Poly
    {
        int a[N];
        int& operator [] (int x)
        {
            return a[x];
        }
        void print(int n,int l=0)
        {
            for(int i=l;i<l+n;i++)
                printf("%lld ",a[i]);
            pn;
        }
        void cpy(Poly& t,int n,int l=0)
        {
            for(int i=l;i<l+n;i++)
                a[i]=t[i];
        }
        void clr(int n,int l=0)
        {
            for(int i=l;i<l+n;i++)
                a[i]=0;
        }
        void NTT(int n,int ty=1)
        {
            for(int i=0,*t=rev+n;i<n;i++,t++)
            {
                if(*t<i)
                    swap(a[i],a[*t]);
            }
            for(int i=1;i<n;i<<=1)
            {
                for(int j=0;j<n;j+=i<<1)
                {
                    int *x=(ty==1?gn:gi)+(i<<1)-1;
                    for(int k=j;k<j+i;k++,x++)
                    {
                        int l=a[k],r=*x*a[k+i]%mod;
                        a[k]=l+r,a[k+i]=l-r;
                        a[k]=a[k]>=mod?a[k]-mod:a[k];
                        a[k+i]=a[k+i]<0?a[k+i]+mod:a[k+i];
                    }
                }
            }
            if(ty==-1)
            {
                for(int i=0;i<n;i++)
                    a[i]=a[i]*iv[n]%mod;
            }
        }
        void mul(Poly& F,Poly& G,int n)
        {
            n=getn(n);
            F.NTT(n);
            G.NTT(n);
            for(int i=0;i<n;i++)
                a[i]=F[i]*G[i]%mod;
            NTT(n,-1);
        }
        void bni(Poly& t,int n)
        {
            if(n==1)
            {
                a[0]=ksm(t[0],mod-2);
                return;
            }
            clr(n>>1,n>>1);
            static Poly tni1,tni2;
            tni1.cpy(*this,n);
            tni2.cpy(t,n);
            tni1.mul(tni1,tni2,n);
            tni1.clr(n>>1);
            tni2.cpy(*this,n);
            tni1.mul(tni1,tni2,n);
            for(int i=n>>1;i<n;i++)
                dq(a[i]=-tni1[i]);
        }
        void ni(int n)
        {
            static Poly tni0;
            n=getn(n);
            tni0.cpy(*this,n);
            for(int i=1;i<=n;i<<=1)
                bni(tni0,i);
        }
        void dao(int n)
        {
            for(int i=1;i<n;i++)
                a[i-1]=i*a[i]%mod;
            a[n-1]=0;
        }
        void jf(int n)
        {
            for(int i=n-1;i;i--)
                a[i]=a[i-1]*iv[i]%mod;
            a[0]=0;
        }
        void ln(int n)
        {
            static Poly tln;
            n=getn(n);
            tln.cpy(*this,n<<1);
            tln.dao(n);
            ni(n);
            mul(*this,tln,n<<1);
            jf(n);
        }
        void exp(int n)
        {
            n=getn(n);
            static Poly texp0,texp1,texp2,texp3;
            texp0.cpy(*this,n);
            a[0]=1;
            a[1]=0;
            for(int len=2;len<=n;len<<=1)
            {
                texp1.bni(*this,len>>1);
                texp1.bni(*this,len);
                texp2.cpy(texp1,len);
                texp3.cpy(*this,len);
                texp3.dao(len);
                texp3.clr(len,len);
                texp2.clr(len,len);
                texp2.mul(texp2,texp3,len<<1);
                texp2.jf(len);
                dq(texp2[0]=1-texp2[0]);
                for(int i=1;i<len;i++)
                    dq(texp2[i]=texp0[i]-texp2[i]);
                clr(len,len);
                mul(*this,texp2,len<<1);
                clr(len,len);
                texp1.clr(len,len);
            }
        }
        void mi(int n,int m)
        {
            n=getn(n);
            ln(n);
            for(int i=0;i<n;i++)
                (a[i]*=m)%=mod;
            exp(n);
        }
    };
}
using namespace polynomial;
int n,m;
Poly F,G;
int jc[maxn],inv[maxn];
signed main()
{
    poly_init();
    m=re()+1,n=re()+1;
    jc[0]=1;
    for(int i=1;i<=n;i++)
        jc[i]=jc[i-1]*i%mod;
    inv[n]=ksm(jc[n],mod-2);
    for(int i=n;i;i--)
        inv[i-1]=inv[i]*i%mod;
    for(int i=1,cur=1;i<=n;i++)
    {
        (cur*=m)%=mod;
        F[i-1]=cur*inv[i]%mod;
        G[i-1]=inv[i];
    }
    G.ni(n);
    F.mul(F,G,n<<1);
    F[0]=0;
    for(int i=1;i<n;i++)
        (F[i]*=jc[i])%=mod;
    for(int i=1;i<n&&i<m;i++)
    {
        int t=ksm(i,i);
        for(int j=i,cur=i;j<n;j+=i)
        {
            (cur*=t)%=mod;
            dq(F[j]-=cur);
        }
    }
    for(int i=1;i<n;i++)
        (F[i]*=iv[i])%=mod;
    F.exp(n);
    for(int i=0;i<n;i++)
        printf("%lld ",F[i]);
    pn;
    return 0;
}
```
