由 VP [2025 辽宁省赛 B 题：被抠的键盘](https://qoj.ac/contest/2642/problem/14743) 的经验，我们可以得到 $R(k)=\dfrac{10^k-1}{9}$，因此 $\dfrac{10^k-1}{9}\mid N$，即  $10^k-1\mid 9N$，接下来取 $M\to 9N$。

小学的时候我们学过一个性质：判断一个数 $x$ 能否被 $9$ 整除，就相当于从后向前将 $x$ 的每一位拆开加和，如果这个和是 $9$ 的倍数，那么就有 $9 \mid x$。

那么我们不妨猜想，判断一个数 $x$ 能否被 $10^k-1$ 整除，是否就相当于从后向前将 $x$ 的每 $k$ 位拆开加和，如果这个和是 $10^k-1$ 的倍数，那么就有 $10^k-1 \mid x$ 呢？

我们不妨举一个例子：$10989=999\times 11$，我们将 $10989$ 拆成 `10|989`，有 $10+989=999$，显然是 $999$ 的倍数。所以这个性质其实是成立的。

下面我们不妨记 $f=10^k-1$。

那么由 $f\mid M$，我们就从后向前将 $M$ 的每 $k$ 位拆开加和，得到的这个和值记为 $g$。那么如果这个 $g$ 是 $f$ 的倍数，这个 $k$ 就是合法的。

思路部分结束，接下来我们考虑一下实现问题。由于本题中 $\lvert N \rvert \leq 10^5$ 且 $\lvert M\rvert=\lvert9N \rvert \leq 10^5+1$，所以我们正常计算显然是不合适的，不管是 `ull` 还是 `int128` 都会爆掉，因此我们首先考虑到字符串哈希。

由于我们本题需要正常进行计算，所以我们考虑取 $base=10$，同时在 `makehash` 的过程中将`s[i]-'0'`，这样相当于我们可以维持数值不变，将字符串哈希变成一个数字哈希。

那么第一步 $M=9N$，我们手写一发高精度。接着我们 `makehash`，得到的 $p$ 数组实质上就是 $10^k$，那么就有 $f=p_k-1$。我们不妨从大到小枚举 $k$，得到的第一个 $k$ 即为答案。

那么我们数字哈希过后就可以 $O(1)$ 计算出每一个长度为 $k$ 的子段的数字，然后加在一起就是 $g$，注意特殊处理一下最后一段不足 $k$ 为的情况。

得到 $f$ 和 $g$ 之后我们不妨考虑一下如何判断 $g$ 是否是 $f$ 的倍数。首先由于我们进行了模运算，我们显然无法直接用 $g$ $\text{mod}$ $f=0$ 进行判断，那么我们考虑一下是否可以进行枚举操作，也就是考虑 $\dfrac{g}{f}$ 是否具有上界。那么对于每一个长度为 $k$ 的子段，它的数值一定 $\leq 10^k-1=f$，设 $g$ 的长度为 $n$，那么一定有 $g\leq \dfrac{n}{k}f$，也就是一定有 $\dfrac{g}{f} \leq \dfrac{n}{k}$，那么我们枚举到 $\dfrac{n}{k}$ 一定有解。

这样的话我们考虑一下复杂度，外层循环 $O(n)$，内层循环为 $\sum_{k=1}^{n} O(\frac{n}{k}) = O(n \sum_{k=1}^{n} \frac{1}{k})$，其中 $\sum_{k=1}^{n} \frac{1}{k}$ 为调和级数，其极限为 $ln(n)$，因此总复杂度为 $O(tn\log n)$。

原数据哈希 `ull` 自然溢出就能通过，但是 QOJ 上卡了我的常用模数单哈希、自然溢出和常用模数+自然溢出双哈希，因此以后还是直接写一个非常用模数和常用模数的双哈希好了，用结构体封装一下，下面的调用就类似强制类型转换的写法了，后续操作十分简洁。

```cpp
#include<bits/stdc++.h>
#define Std_Maker lhm
#define ll long long
#define ull unsigned long long
using namespace std;
const int N=1e5+10,base=10,mod1=717213713,mod2=1e9+7;
struct box
{
    ull x,y;
    box(ull val=0){x=val,y=val;}
    box(ull xx,ull yy){x=xx,y=yy;}
    box operator + (const box &b) const{return box((x+b.x)%mod1,(y+b.y)%mod2);}
    box operator - (const box &b) const{return box((x+mod1-b.x)%mod1,(y+mod2-b.y)%mod2);}
    box operator * (const box &b) const{return box((x*b.x)%mod1,(y*b.y)%mod2);}
    bool operator == (const box &b) const{return x==b.x and y==b.y;}
};
ll t,n,res,val;
box f,g,h[N],p[N];
string s;
void makehash(string &s,box h[],box p[])
{
    p[0]=box(1);
	ll l=s.length()-1;
	for(int i=1;i<=l;i++) h[i]=h[i-1]*box(base)+box(s[i]-'0');
	for(int i=1;i<=l;i++) p[i]=p[i-1]*box(base);
	return;
}
box gethash(string &s,box h[],box p[],ll l,ll r)
{
	return h[r]-h[l-1]*p[r-l+1];
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>t;
    while(t--)
    {
        cin>>s;
        res=0;
        for(int i=s.length()-1;i>=0;i--)
        {
            val=(s[i]-'0')*9+res;
            s[i]=(val%10)+'0';
            res=val/10;
        }
        if(res>0) s=char(res+'0')+s;
        s=" "+s;
        makehash(s,h,p);
        n=s.length()-1;
        for(int k=n;k>=1;k--)
        {
            f=p[k]-box(1);
            if(n%k!=0) g=gethash(s,h,p,1,n%k);
            else g=box(0);
            for(int i=1;i<=n/k;i++) g=g+gethash(s,h,p,n-i*k+1,n-(i-1)*k);
            bool ok=0;
            for(int i=1;i<=n/k;i++)
            {
                if(box(i)*f==g)
                {
                    ok=1;
                    cout<<k<<endl;
                    break;
                }
            }
            if(ok==1) break;
        }
    }
    return 0;
}
```
