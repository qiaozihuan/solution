非常好题目，爱来自沈阳。

首先把 $A,B$ 两个序列放在一起从大往小排序，得到一个新的序列 $C$。设原来在 $A$ 序列中的数为红色，否则为蓝色。匹配有两种形式，红色到蓝色或蓝色到红色。设 $f_{i,a,b}$ 表示考虑到第 $i$ 个数，两种匹配的个数分别有 $a,b$ 种，则有转移：
$$
\begin{cases}
f_{i-1,a,b}\times C_i\times a & \to f_{i,a-1,b} && (C_i \ \text{is blue})\\
f_{i-1,a,b} & \to f_{i,a,b+1} && (C_i \ \text{is blue})\\
f_{i-1,a,b} & \to f_{i,a+1,b} && (C_i \ \text{is red})\\
f_{i-1,a,b}\times C_i\times b & \to f_{i,a,b-1} && (C_i \ \text{is red})
\end{cases}
$$
朴素实现是 $O(n^3)$ 的，尝试优化。

在与外星人尝试沟通之后，我们发现 $s_a-s_b-a+b$ 恒等于零，其中 $s_a,s_b$ 分别为当前红色与蓝色的数字个数。

那我们就只需要存 $f_{i,a}$ 即可，因为 $b$ 可以通过计算得出。时间复杂度 $O(n^2)$。

```cpp
#include<bits/stdc++.h>
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=1e4,Mod=998244353;

inline int Pow(int x,int y)
{
    int res=1;
    while(y)
    {
        if(y&1) res=1ll*res*x%Mod;
        x=1ll*x*x%Mod,y>>=1;
    }
    return res;
}

int n,m,A[Maxn+5],B[Maxn+5];
int f[Maxn+5][Maxn+5];
struct Node{int k,op;} h[Maxn+5];

int main()
{
    cin>>n; m=n*2;
    For(i,1,n) cin>>A[i],h[i]=Node{A[i],1};
    For(i,1,n) cin>>B[i],h[n+i]=Node{B[i],2};
    sort(h+1,h+m+1,[](Node a,Node b){return a.k>b.k;});
    f[0][0]=1;
    int sa=0,sb=0;
    For(i,1,m)
    {
        int ta=sa,tb=sb; if(h[i].op==1) ta++; else tb++;
        For(a,0,n) if(f[i-1][a])
        {
            int b=a+sb-sa,res=f[i-1][a]; if(b<0) continue;
            if(h[i].op==2)
            {
                if(a) f[i][a-1]=(f[i][a-1]+1ll*res*h[i].k%Mod*a)%Mod;
                f[i][a]=(f[i][a]+res)%Mod;
            }
            else
            {
                f[i][a+1]=(f[i][a+1]+res)%Mod;
                if(b) f[i][a]=(f[i][a]+1ll*res*h[i].k%Mod*b)%Mod;
            }
        }
        sa=ta,sb=tb;
    }
    int ans=f[m][0];
    For(i,1,n) ans=1ll*ans*Pow(i,Mod-2)%Mod;
    cout<<ans<<endl;
    return 0;
}
```
