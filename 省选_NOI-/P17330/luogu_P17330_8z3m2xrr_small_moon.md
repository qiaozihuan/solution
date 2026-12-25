豪丸。

在下文中，称 $t$ 的前缀翻转后得到的字符串为翻转前缀。

题目要求在 $s$ 中选择一个子串，再在 $t$ 串中选出一个**比前面选出的子串短**的前缀，问一共有几种选法使得子串与前缀拼起来是一个回文串。

观察一下性质，发现对于一个子串，它可以和一个 $t$ 的前缀 $t_0$ 拼出回文串的充要条件是：$t_0$ 对应的翻转前缀是它的**真**前缀，剩下的部分是一个回文串。


于是你就可以刻画出一个合法方案的结构：对于 $s$ 的一个子串 $s_0$，如果可以把它分割成两部分，满足：前半部分是 $t$ 的某个翻转前缀，后半部分是一个回文串，那么这个**分割方案**就等价于一种选择方案。注意，一个子串可能可以贡献出多种拼接方案。

然后你就可以思考怎么数数了。

令 $f_i$ 表示以 $i+1$ 为开头的子串中回文串的个数。

考虑枚举 $s$ 中选出的子串的**右端点** $i$，找到最小的 $j$，满足 $s[j,i]$ 为 $t$ 的翻转前缀。显然，可以贡献出 $f_i\times(i-j+1)$ 种拼接方案。注意这里一定要枚举右端点，原因在后面会讲到。

朴素地求解 $f_i$ 和总贡献的复杂度是 $O(n^2)$的。

考虑枚举回文中心 $i$，使用 Manacher 或哈希+二分求出最长回文的左端点 $j$，显然 $\forall j-1\le k< i,f(k)\leftarrow f(k)+1$，使用差分维护。

然后思考计算总贡献。时间复杂度的瓶颈在于寻找最小的、满足 $s[j,i]$ 为 $t$ 的翻转前缀的 $j$。发现翻转前缀这个东西性质不太好，于是考虑把 $s[j,i]$ 翻转一下，问题就变成了找最长的 $s[j,i]$ 翻转后为 $t$ 的前缀。这个时候，前面枚举右端点的优势就来了，你会发现在右端点固定的时候，$s[j,i]$ 是否是 $t$ 的翻转前缀是单调的，于是你就可以二分求出这个 $j$。

::::info[单调性证明]

考虑以 $i$ 为中心，把 $s$ 的左半部分翻折到右边，称翻折得到的字符串为 $s'$，于是问题就变成了找到最大的 $j'$，使得 $s'[i,j']$ 为 $t$ 的前缀。这显然是具有单调性的。

::::

::::info[为什么枚举左端点不单调？]

因为枚举左端点可以看作确定了 $t$ 的前缀的右端点，但是随着子串的长度的变化，在 $t$ 的前缀的右端点是一直在变化的，所以枚举左端点不单调。

::::

我使用哈希实现，求解 $f_i$ 和总贡献都是 $O(n\log n)$的，足以通过这道题。

::::success[Code]
``` cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=1e6+10,b=37;
using ull = unsigned long long;
using ll = long long;
string s,t;
int n,m;
ll ans;
ll f[N];
int d[N];
ull bas[N],hshs[N][2],hsht[N];
inline void init()
{
    bas[0]=1;
    for(int i=1;i<N;i++)
        bas[i]=bas[i-1]*b;
}
inline bool ispal(int l,int r)
{
    return (hshs[r][0]-hshs[l-1][0])*bas[n-r]==(hshs[n-l+1][1]-hshs[n-r][1])*bas[l-1];
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);

    init();

    cin>>s>>t;
    n=s.length(); m=t.length();
    s=" "+s; t=" "+t;

    for(int i=1;i<=n;i++)
        hshs[i][0]=hshs[i-1][0]+bas[i]*(s[i]-'a');
    for(int i=1;i<=n;i++)
        hshs[i][1]=hshs[i-1][1]+bas[i]*(s[n-i+1]-'a');
    for(int i=1;i<=m;i++)
        hsht[i]=hsht[i-1]+bas[i]*(t[i]-'a');

    for(int i=1;i<=n;i++)
    {
        int l=1,r=min(i,n-i+1),res=1;
        while(l<=r)
        {
            int mid=l+r>>1;
            if(ispal(i-mid+1,i+mid-1)) l=mid+1,res=mid;
            else r=mid-1;
        }
        d[i-res]++; d[i]--;
    } 
    for(int i=1;i<n;i++)
    {
        int l=1,r=min(i,n-i),res=0;
        while(l<=r)
        {
            int mid=l+r>>1;
            if(ispal(i-mid+1,i+mid)) l=mid+1,res=mid;
            else r=mid-1;
        }
        d[i-res]++; d[i]--;
    } 

    f[0]=d[0];
    for(int i=1;i<=n;i++)
        f[i]=f[i-1]+d[i];

    for(int i=1;i<=n;i++)
    {
        int l=1,r=min(i,m),res=-1;
        //s[i-res+1,i] t[1,res]
        while(l<=r)
        {
            int mid=l+r>>1;
            if(hsht[mid]*bas[n-mid]==(hshs[n-i+mid][1]-hshs[n-i][1])*bas[i-mid]) l=mid+1,res=mid;
            else r=mid-1;
        }
        if(res==-1) continue;
        ans+=f[i]*res;
    }

    printf("%lld",ans);
    return 0;
}
::::
