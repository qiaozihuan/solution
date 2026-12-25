先简要给出几个显然的观察：

- **观察一**：设前缀与数组为 $pre$，后缀与数组为 $suf$。令所有满足 $pre_i\not=pre_{i-1}$ 的位置 $i$ 称为前缀断点，后缀断点同理。则断点数目级别为 $O(\log V)$ 。
- **观察二**：如果交换了 $i,j\ (i<j)$，则选择的 $k$ 必定在 $[i,j)$ 之间，否则交换不起作用。
- **观察三**：交换两个非断点的数只会让答案变劣，因为交换后前后缀和只会变得更小。

对于一次交换可以在 $O(n)$ 内完成。所以不交换和交换两个断点的情况可以 $O(n\log^2 V)$ 解决。接下来考虑仅交换一个断点的情况，不妨设它为前缀断点 $x$。

对于前缀与数组，可以令 $x$ 所在位置为 $2^{31}-1$。对于后缀与数组，可以在序列的末尾加入一个 $a_x$。设新得到的数组分别为 $pre'$ 和 $suf'$。此时如果交换 $x,i$，位置 $k$ 的贡献就是 $(a_i \ \& \ pre'_k)+suf'_{k+1}$。

类似于之前的观察，最优解中的 $k$ 一定位于 $suf'$ 数组的后缀断点的前一位。这又是 $O(\log V)$ 级别的了。一共要枚举 $O(\log V)$ 个断点，总时间复杂度依然是 $O(n\log^2V)$。

```cpp
#include<bits/stdc++.h>
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=1e5;

inline int read()
{
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0' || ch>'9')
    {
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0' && ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}

int T,n,ans,a[Maxn+5],pr[Maxn+5],sf[Maxn+5];

inline int Count()
{
    pr[0]=INT_MAX; For(i,1,n) pr[i]=pr[i-1]&a[i];
    sf[n+1]=INT_MAX; Rof(i,n,1) sf[i]=sf[i+1]&a[i];
    int res=0; For(i,1,n-1) res=max(res,pr[i]+sf[i+1]); return res;
}
inline int Solve(int x)
{
    pr[0]=INT_MAX; For(i,1,n) pr[i]=(i==x)?pr[i-1]:pr[i-1]&a[i];
    sf[n+1]=a[x]; Rof(i,n,1) sf[i]=sf[i+1]&a[i]; int res=0;
    for(int l=x+1,r;l<=n;l=r+1)
    {
        for(r=l;r<n && sf[r+1]==sf[l];++r);
        For(i,l,n) res=max(res,(pr[l-1]&a[i])+sf[l]);
    } return res;
}
inline void Solve()
{
    n=read(); For(i,1,n) a[i]=read();
    ans=Count(); vector<int> v1,v2;
    For(i,1,n) if(pr[i]!=pr[i-1]) v1.push_back(i);
    Rof(i,n,1) if(sf[i]!=sf[i+1]) v2.push_back(i);
    for(auto i:v1) for(auto j:v2) if(i!=j)
        swap(a[i],a[j]),ans=max(ans,Count()),swap(a[i],a[j]);
    for(auto i:v1) ans=max(ans,Solve(i));
    reverse(a+1,a+n+1);
    for(auto i:v2) ans=max(ans,Solve(n-i+1));
    cout<<ans<<endl;
}

int main()
{
    T=read();
    while(T--) Solve();
    return 0;
}
```
