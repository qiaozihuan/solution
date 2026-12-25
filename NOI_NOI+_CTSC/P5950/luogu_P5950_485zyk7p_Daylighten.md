注意到不同的数之间没有太大的关系，我们对于每一个数字，求出其第一个不满足的数，然后把这 $10$ 个数的结果取最小值就是答案。

现在考虑求出数字 $d>0$ 的最小不合法的数，定义 $cnt_{i,d}$ 为数字 $d$ 在 $i$ 中的出现次数，$w_d$ 是盒子里 $d$ 的个数，我们定义：

$$G(n)=cnt_{n,d}-w_d\\
F(n)=\sum_{i=1}^nG(i)$$

那么这个数第一个不合法的数 $x$ 就是第一个满足 $F(x)>0$ 的数。考虑怎么求，注意到 $F(x)$ 不存在单调性，所以不能二分。考虑从高位往低位填，每一位从小到大填，直到存在数 $x$ 使得这个 $x$ 的前缀和已经确定的前缀相同且满足 $F(x)>0$，然后就把这一位确定为这个数，然后考虑低位。

比如说，我们已经确定了前缀 $145????$，后面的 $?$ 就是还未确定的位，然后枚举最高的 $?$ 该填什么，我们先填 $0$，然后检查 $1450???$ 是否存在 $F(x)>0$，也就是检查是否有 $x\in[1450000,1450999]$，满足 $F(x)>0$。如果没有，就把这一位改为 $1$，然后检查 $x\in[1451000,1451999]$；如果有，就把这一位定为 $0$，然后考虑下一个 $?$ 该填什么。以此类推，我们可以枚举出来这一位该填什么。

这个过程有点像一个字符集为 $0\sim 9$ 数字的 Trie 树向下走的过程。

那么现在的问题就是如何快速检查一个类似 $x\in[1450000,1450999]$，也就是确定一个前缀后，后面剩下的 $i$ 位随便填的 $x$ 是否有 $F(x)>0$。实际上，也就是检查这个范围里的 $x$ 的 $F(x)$ 的最大值是否 $>0$。

我们设前面已经确定的一个前缀里 $d$ 的出现次数为 $k$，那么我们就可以只枚举后 $i$ 位是什么，而不管前面的位具体是什么了，也就是上面例子中只枚举 $x\in [0,999]$，每一个数 $x$ 的贡献 $G'(x)=cnt_{x,d}+k-w_d$。后面的 $k-w_d$ 对于所有 $x$ 来说是一个定值，所以可以当成一个数 $p=k-w_d$。

于是定义 $sum_{i,p}$ 是前缀带来的变化量是 $p$，这一段 $x\in[0,10^i)$ 的 $G'$ 的和，也就是：

$$sum_{i,p}=\sum_{x=0}^{10^i-1}G'(x)=\sum_{x=0}^{10^i-1}(cnt_{x,d}+p)$$

同时，我们设 $mx_{i,p}$ 表示 $G'(x)$ 的前缀和的最大值，也就是

$$mx_{i,p}=\max_{j=0}^{10^i}\sum_{x<j}G'(x)$$

这个 $sum$ 和 $mx$ 可以用记忆化搜索做：

- 如果 $i=0$，则 $sum_{i,p}=p,mx_{i,p}=\max(0,p)$。
- 否则，则枚举最高位是什么，所以有：

  $$sum_{i,p}=9sum_{i-1,p}+sum_{i-1,p+1}
  \\mx_{i,p}=\max_{j=0}^9(mx_{i-1,p+[j=d]}+\sum_{k<j}sum_{i-1,p+[k=d]})$$

那么现在去确定了一个前缀，且变化量是 $p$，判断后 $i$ 位随便填这样组成的数 $x$ 是否存在 $x$ 满足 $F(x)>0$ 只需要判断 $mx_{i,p}+F(y-1)$ 是否 $>0$，其中我们定义 $y$ 是所有未定的位全填 $0$ 后形成的数。我们可以定一个变量 $cur=F(y-1)$，如果这个区间里没有非法的 $x$，就直接让 $cur\gets cur+sum_{i,p}$，这样新的 $cur$ 就是下一个区间的 $F(y-1)$ 了。这个 $cur$ 初始时赋值为 $0$。

现在考虑，特殊的，若 $d=0$ 该怎么处理？我们不应该把前导 $0$ 计入出现个数里，而如果我们直接套用上面 $d>0$ 的做法，则会把前导 $0$ 算进去。其实可以先从小到大枚举真实数位的个数（也就是非 $0$ 最高位在哪），然后判断这么多位范围内是否存在非法的 $x$，如果不存在则枚举更大的位。如果存在，则固定这一位，然后再去确定更低位。这样的话就可以在枚举到当前数的真实数位时将这个数考虑进去，而不会被前导 $0$ 影响了。其实你会发现，为了方便实现， $d>0$ 时也可以这样做。

我们可以发现，这个做法在从 $len$ 位作为最高位开始枚举的话，不算高精度的时间复杂度是 $O(len^2)$ 的。因为我们所有可能会被使用到的 $sum_{i,p}$ 的 $i,p\le len$。转移是近乎 $O(1)$ 的。

现在考虑答案最大可能是多少位，在本题中，每个盒子里的每种数不超过 $9$ 个，那么 $\sum_d w_d\le 90$，所以当位数 $>90$ 时新的盒子里的数就不够用了，还需要额外再用一些数，所以以前没用的数会被用上，所以剩下的数会越来越少。于是可以证明，答案的位数一定 $\le 91$。

然后就要写高精度了，因为答案的位数 $\le 91$，所以高精度维护的位数只用开答案位数 $+2$。这里同样开 $100$ 能过。

加上高精度，时空复杂度都是 $O(len^3)$，$len$ 可以取 $100$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=105;
#define ll long long
int w[N],d;
int read()
{
    int x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
struct Big
{
    static const int B=10000;
    static const int L=30;
    int a[L],sgn;
    Big(long long x=0)
    {
        memset(a,0,sizeof(a));
        if(x<0) sgn=-1,x=-x;
        else if(x>0) sgn=1;
        else sgn=0;
        for(int i=0;x;i++) a[i]=x%B,x/=B;
    }
    bool absless(const Big &b)const
    {
        for(int i=L-1;i>=0;i--)
        {
            if(a[i]!=b.a[i]) return a[i]<b.a[i];
        }
        return false;
    }
    void norm()//规范符号
    {
        bool fl=0;
        for(int i=0;i<L;i++) fl|=a[i];
        if(!fl) sgn=0;
    }
    Big operator -()const
    {
        Big c=*this;
        c.sgn=-c.sgn;
        return c;
    }
    Big operator +(const Big &b) const
    {
        if(!sgn) return b;
        if(!b.sgn) return *this;
        Big c;
        if(sgn==b.sgn)
        {
            c.sgn=sgn;
            int carry=0;
            for(int i=0;i<L;i++)
            {
                int x=a[i]+b.a[i]+carry;
                c.a[i]=x%B;
                carry=x/B;
            }
        }
        else
        {
            const Big *x=this,*y=&b;
            int sg=sgn;
            if(absless(b))//如果 |a|<|b|
            {
                x=&b;
                y=this;
                sg=b.sgn;
            }
            //始终保持 |x|>|y|

            c.sgn=sg;
            int borrow=0;//高精减
            for(int i=0;i<L;i++)
            {
                int v=(x->a[i])-(y->a[i])-borrow;
                if(v<0) v+=B,borrow=1;
                else borrow=0;
                c.a[i]=v;
            }       

            c.norm();
        }
        return c;
    }
    Big& operator += (const Big &b)
    {
        *this=*this+b;
        return *this;
    }
    Big operator * (int k)const
    {
        Big c;
        if(!sgn||k==0) return c;
        if(k<0) c.sgn=-sgn,k=-k;
        else c.sgn=sgn;

        ll carry=0;
        for(int i=0;i<L;i++)
        {
            ll x=1ll*a[i]*k+carry;
            c.a[i]=x%B;
            carry=x/B;
        }
        c.norm();
        return c;
    }
    friend Big operator * (int k,const Big &a)
    {
        return a*k;
    }
    bool operator<(const Big &b)const
    {
        if(sgn!=b.sgn) return sgn<b.sgn;
        if(!sgn) return false;
        if(sgn>0) return absless(b);
        else return b.absless(*this);
    }
    bool operator>(const Big &b)const
    {
        return b<*this;
    }
};
unordered_map<int,Big> mx[N],sum[N];
Big SUM(int i,int p)
{
    if(sum[i].count(p)) return sum[i][p];
    if(!i) return p;
    sum[i][p]=9*SUM(i-1,p)+SUM(i-1,p+1);
    return sum[i][p];
}
Big MX(int i,int p)
{
    if(mx[i].count(p)) return mx[i][p];
    if(!i) return max(0,p);
    Big tmp=0;
    Big mxw=0;
    for(int j=0;j<10;j++)
    {
        mxw=max(mxw,MX(i-1,p+(j==d))+tmp);
        tmp+=SUM(i-1,p+(j==d));
    }
    mx[i][p]=mxw;
    return mx[i][p];
}
Big ans,res;
int dig[N];
void solve()
{
    for(int i=0;i<100;i++) mx[i].clear(),dig[i]=0;
    Big tmp=0;
    int p=-w[d];
    int now=0;
    for(int i=0;i<100;i++)
    {
        for(int j=1;j<10;j++)
        {
            if(MX(i,p+(j==d))+tmp>0)
            {
                now=i;
                dig[i]=j;
                p+=(j==d);
                break;
            }
            tmp+=SUM(i,p+(j==d));
        }
        if(dig[i]) break;
    }
    for(int i=now-1;i>=0;i--)
    {
        for(int j=0;j<10;j++)
        {
            if(MX(i,p+(j==d))+tmp>0)
            {
                dig[i]+=j;
                p+=(j==d);
                break;
            }
            tmp+=SUM(i,p+(j==d));
        }
    }
    res=Big();
    res.sgn=1;
    for(int i=0;i<100;i+=4)
    {
        res.a[i/4]=dig[i]+dig[i+1]*10+dig[i+2]*100+dig[i+3]*1000;
    }
    res.norm();
}
int main()
{
    for(int i=0;i<10;i++) w[i]=read();
    ans.sgn=1;
    ans.a[29]=9999;
    for(d=0;d<10;d++)
    {
        solve();
        ans=min(ans,res);
    }
    ans+=(-1);
    bool fl=0;
    for(int i=29;i>=0;i--)
    {
        if(!fl&&ans.a[i]) printf("%d",ans.a[i]);
        else if(fl)
        {
            if(!ans.a[i]) printf("0000");
            else
            {
                int w=log10(ans.a[i]);
                for(int i=0;i<3-w;i++) putchar('0');
                printf("%d",ans.a[i]);
            }
        }
        fl|=ans.a[i];
    }
    if(!fl) putchar('0');
    return 0;
}
```
