## [[P1393] Mivik 的标题](https://www.luogu.com.cn/problem/P1393)

正难则反，我们考虑求出所有不包含 $S$ 的标题数量，然后用 $m^n$ 减去就行了。

对于这种“不包含”的问题，很自然会想到用容斥，但是“钦定 $S$ 出现了 $i$ 次”这种情况不太好直接算，因为名字可能出现相交的情况，例如在字符串 $\text{ababa}$ 中，子串 $\text{aba}$ 就出现了两次。

我们不妨将标题拆成若干个字符串来考虑。我们定义，若两个子串的出现位置相交，那么他们就在一个连续段内。例如，在字符串 $\text{ababac}$ 中，两个 $\text{aba}$ 就在同一个连续段 $\text{ababa}$ 内，而在字符串 $\text{abaaba}$ 和字符串 $\text{abacaba}$ 中则不是。

假设当前有一个连续段，那么我们可以在其后面加上一个 $S$ 的后缀来得到一个新的连续段，而且这个后缀要满足他前面那一串是 $S$ 的一个 $\text{Border}$。例如，若 $S$ 为 $\text{ababa}$ ，那么我们可以添加的后缀有 $\text{ba}$，$\text{baba}$，而不能添加后缀 $\text{a}$，$\text{aba}$。显然每个连续段都是由 $S$ 添加若干个后缀得到的，因此我们设 $H = \sum\limits_{\text{T is a border of S},T \neq S} x^{|S|-|T|}$，即所有可添加的后缀的长度，那么连续段数量的生成函数 $G = -x^{|S|} \sum\limits_{i=0}^{\inf} (-H)^i = -x^{|S|} \frac 1{1+H}$。注意，这里取负是因为我们用的是容斥，因此权值要乘上 $(-1)^i$。

那么标题的数量的生成函数就是 $F = \sum\limits_{i=0}^{\inf} (G+mx)^i = \frac 1{1-mx-G}$，也就是在当前标题后面添加一个单个字符，或者一个连续段。最后的答案就是 $\frac {m^n - f_n}{m^n}$。

### 附上代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define pn putchar('\n')
#define mset(a,x) memset(a,x,sizeof a)
#define mcpy(a,b) memcpy(a,b,sizeof a)
#define all(a) a.begin(),a.end()
#define fls() fflush(stdout)
#define int ll
#define N 262144
#define mod 998244353
#define maxn 100005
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
            static Poly texp0;
            texp0.cpy(*this,n);
            a[0]=1;
            a[1]=0;
            for(int len=2;len<=n;len<<=1)
            {
                static Poly texp1,texp2,texp3;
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
int n,k,m;
int a[maxn],nex[maxn];
Poly F;
signed main()
{
    poly_init();
    n=re(),k=re(),m=re();
    for(int i=1;i<=m;i++)
        a[i]=re();
    for(int i=2,j=0;i<=m;i++)
    {
        while(j&&a[j+1]!=a[i])
            j=nex[j];
        if(a[j+1]==a[i])
            j++;
        nex[i]=j;
    }
    for(int i=m;i;i=nex[i])
        F[m-i]=1;
    F.ni(n+1);
    for(int i=n;i>=m;i--)
        F[i]=F[i-m];
    F.clr(m);
    F[0]=1;
    dq(F[1]-=k);
    F.ni(n+1);
    int ans=(ksm(k,n)-F[n])*ksm(k,n*(mod-2))%mod;
    dq(ans);
    printf("%lld\n",ans);
    return 0;
}
```
