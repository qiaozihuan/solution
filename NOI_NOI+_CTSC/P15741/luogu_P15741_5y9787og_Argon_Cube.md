想假了以为是写假了调了一年，，，成功被蓝题击杀了，，，，，

本题需要的性质只有 如果 $a>b$ 则 $\gcd(a,b)\leq a-b$。

以下令区间内的最大值为 $r$，严格次大值为 $r_2$，最小值为 $l$，被涂红的数的集合为 $R$，被涂蓝的数的集合为 $B$。

-----

显然这个东西的分组方案一定很简单，不然区间询问维护不了一点。直接感性理解就能猜出来一定有一组只有一种数，而且这种数一定比较大。

首先同一种数显然全放到一组，所以接下来我们不妨假设每种数只有一个。接下来，如果区间内只有一种数，答案显然是 $2r$；如果只有两种，答案显然是 $l+r$。接下来我们认为 $l<r_2<r$。

一定有一组只有一个数是容易证明的。

::::info[Proof：一定有一组只有一个数]

显然答案有下界 $r+1$，只要把 $r$ 放 $R$ 剩下的数全放 $B$ 即可。接下来我们不妨令 $l$ 在 $B$ 中，则 $\gcd B\leq l$。假设 $R$ 中有两个数 $a,b(a>b)$，显然 $\gcd R\leq a-b\leq r-l$，那么 $\gcd B+\gcd R\leq l+r-l<r+1$，所以一定是不优的。

::::

那么不妨令 $R$ 中只有一个数 $x$。$x$ 可以是什么呢？看起来 $x$ 一定要比较大，但是 $x$ 不一定是最大值（考虑 $[{\color{blue}100},{\color{red}97},{\color{blue}90}]$）。接下来再进行一些感性分析可以猜到，$x\in\{r,r_2\}$。

::::info[Proof：$x\in\{r,r_2\}$]
假设 $x<r_2$，那么 $r$ 和 $r_2$ 都在 $B$ 中，$\gcd B+\gcd R\leq r-r_2+x<r+1$。所以显然这是不优的。
::::

所以，最优的分组方案一定形如 $r$ 或 $r_2$ 单开一组，剩下的数放在另一组。由于我们不关心每个数出现了几次，使用 ST 表维护每个区间的 $r$ 和 $r_2$，以及剩下的数的 $\gcd$ 即可。时间复杂度 $\Omicron(N(\log N+\log V)+Q\log V)$。

----

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
#include <bitset>
#include <string>
#include <array>

#define rgall(arr)          (arr).begin(),(arr).end()
#define rgo1(arr,cnt)       (arr).begin()+1,(arr).begin()+1+(cnt)
#define rgcnt(arr,cnt)      (arr).begin(),(arr).begin()+(cnt)
#define rgany(arr,rgl,rgr)  (arr).begin()+(rgl),(arr).begin()+(rgr)
#define fori(i,a,b)         for(int i=(a);i<=(b);i++)
#define ford(i,a,b)         for(int i=(a);i>=(b);i--)
#define fori0(i,a,b)        for(int i=(a);i<(b);i++)
#define ford0(i,a,b)        for(int i=(a);i>(b);i--)
#define fr first
#define sc second

using namespace std;

struct val
{
    long long a,mx,sx;
    val operator+(val b)const
    {
        vector<long long> vm{mx,sx,b.mx,b.sx,0};
        sort(rgall(vm),greater<long long>()),vm.erase(unique(rgall(vm)),vm.end());
        b.a=__gcd(b.a,a);
        while(vm.size()>2)
            b.a=__gcd(b.a,vm.back()),vm.pop_back();
        return b.mx=vm[0],b.sx=vm[1],b;
    }
};

array<array<val,200001>,20> ST;

int main(int argc,char* argv[],char* envp[])
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n,q;
    cin>>n;
    fori(i,1,n)
    {
        long long a;
        cin>>a;
        ST[0][i]={0,a,0};
    }
    for(int i=1;1<<i<=n;i++)
        fori(j,1,n-(1<<i)+1)
            ST[i][j]=ST[i-1][j]+ST[i-1][j+(1<<i-1)];
    cin>>q;
    while(q--)
    {
        int l,r;
        cin>>l>>r;
        int a=__lg(r-l+1);
        auto ans=ST[a][l]+ST[a][r-(1<<a)+1];
        cout<<(ans.sx?max(ans.mx+__gcd(ans.sx,ans.a),ans.sx+__gcd(ans.mx,ans.a)):ans.mx*2)<<'\n';
    }
    return 0;
}
```
