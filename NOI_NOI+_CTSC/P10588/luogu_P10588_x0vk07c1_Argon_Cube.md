将坐标视为长为 $n$ 的二进制串，则每走一条边相当于将串的某一位反转。显然当 $m$ 和 $l$ 奇偶性不同或 $m<l$ 时答案为 $0$。以下我们忽略这两种情况。

枚举每一位被反转了几次得到：

$$\sum_{|a|=n,\sum a=m,a_i\bmod 2=[i\le l]}\binom{m}{a_1,a_2,\cdots,a_n}=m!\sum_{|a|=n,\sum a=\frac{m-a}2}\frac{1}{(2a_i+[i\leq l])!}$$

令 $m'=0.5(m-l)$，显然我们需要将奇偶性不同的位置分开：

$$
\begin{aligned}
&m!\sum_{i=0}^{m'}\left(\sum_{|a|=l,\sum a=i}\frac{1}{(2a_i+1)!}\right)\left(\sum_{|a|=n-l,\sum a=m'-i}\frac{1}{(2a_i)!}\right)
\\=&m!\sum_{i}[x^{2i+l}]\sinh^l[x^{2m'-2i}]\cosh^{n-l}
\\=&\left[\frac{x^m}{m!}\right]\sinh^l\cosh^{n-l}
\\=&2^{-n}\sum_{i=0}^n(2i-n)^m\sum_j(-1)^{l+i-j}\binom l{i-j}\binom {n-l}{j}
\end{aligned}
$$

以上省略了大量简单的中间过程，最后一步是将 $\sinh$ 展开为 $0.5(e^x-e^{-x})$。

后面关于 $j$ 的和式显然是卷积，于是本题可以做到 $\Omicron(n\log n)$。

~~怎么会有人因为快速幂被卡了一页啊？？？~~

```cpp
constexpr int maxn=1<<21,moder=998244353;
array<long long,maxn+1> facts,ifacts;
polynomial<maxn+1> polya,polyb,polyans;

inline long long binom(int n,int m)
{
    return facts[n]*ifacts[m]%moder*ifacts[n-m]%moder;
}

int main(int argc,char* argv[],char* envp[])
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    facts[0]=1;
    for(int i=1;i<=maxn;i++)
        facts[i]=facts[i-1]*i%moder;
    ifacts[maxn]=inverse(facts[maxn],moder);
    for(int i=maxn;i;i--)
        ifacts[i-1]=ifacts[i]*i%moder;
    int testcnt;
    cin>>testcnt;
    while(testcnt--)
    {
        int n,a;
        unsigned long long m;
        cin>>n>>m>>a;
        if((m-a&1)||m<a)
        {
            cout<<"0\n";
            continue;
        }
        long long answer=0;
        for(int i=0;i<=a;i++)
            polya[i]=binom(a,i)*(a-i&1?moder-1:1)%moder;
        for(int i=0;i<=n-a;i++)
            polyb[i]=binom(n-a,i);
        mult(a+1,n-a+1,polya,polyb,polyans,n);
        polyans[0]=polya[0],polyans[n]=1;
        for(int i=0;i<=n;i++)
            polya[i]=polyb[i]=0;
        for(int i=0;i<=n;i++)
            answer+=polyans[i]*fast_pow((i+i-n+moder)%moder,m%(moder-1)+(m>=moder-1)*(moder-1),moder)%moder;
        cout<<answer%moder*fast_pow(moder+1>>1,n,moder)%moder<<'\n';
    }
    return 0;
}
```
