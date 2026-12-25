DP。

以下的 $n$ 为原来的 $N$。

先考虑一个更简单的问题：不能选取 $(n,n+1)$ 和 $(1,2n)$ 时怎么做。

设 $f_{i,j,k}$ 为考虑 $1\sim i,n+1\sim n+i$ 这些位置，位置 $i,n+i$ 是否已经被匹配的最大配对数以及对应的方案数。如果一个位置是空的，则视为已经匹配。后面 $f_{i,j,k}+x$ 指将 $f_{i,j,k}$ 最大配对数加上 $x$ 的结果，箭头指将结果贡献带另一个状态。

考虑从 $i-1$ 到 $i$ 的转移，如果 $i,n+i$ 可以配对，那么有一种方案：将两者配对，即 $f_{i-1,j,k}+1\to f_{i,1,1}$。

如果不可以配对或者可以配对但是不选择配对，只能进行 $(i-1,i),(n+i-1,n+i)$ 的配对。设要从 $f_{i-1,j,k}$ 转移，则：

- 不进行匹配，$f_{i-1,j,k}\to f_{i,[s_i=\texttt{x}],[s_{n+i}=\texttt{x}]}$。
- 如果 $j=1$ 且 $s_i=\texttt{x}$，则 $(i-1,i)$ 可以配对。$f_{i-1,j,k}+1\to f_{i,1,[s_{n+i}=\texttt{x}]}$。
- 如果 $k=1$ 且 $s_{n+i}=\texttt{x}$，则 $(n+i-1,n+i)$ 可以配对。$f_{i-1,j,k}+1\to f_{i,[s_{i}=\texttt{x}],1}$。
- 如果第二条可第三条的条件同时满足，则可以同时匹配两者。$f_{i-1,j,k}+2\to f_{i,1,1}$。

接下来加入 $(n,n+1)$ 和 $(1,2n)$ 的配对。$(n,n+1)$ 和 $(1,2n)$ 的配对总共只有四种情况，直接分类讨论即可。

:::info[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define pii pair<int,int>
#define mp make_pair
#define pb push_back
using namespace std;
namespace IO{
    char ibuf[(1<<20)+1],*iS,*iT;
    #if ONLINE_JUDGE
        #define getch() (iS==iT?iT=(iS=ibuf)+fread(ibuf,1,(1<<20)+1,stdin),(iS==iT?EOF:*iS++):*iS++)
    #else
        #define getch() getchar()
    #endif
    inline int r(){
        int o=1,p=0;
        char c=getch();
        while(c<'0'||c>'9'){if(c=='-')o=-1;c=getch();}
        while(c>='0'&&c<='9'){p=(p<<1)+(p<<3)+(c^48);c=getch();}
        return o*p;
    }
    inline char gc(){char q=getch();while(q<=' ')q=getch();return q;}
    inline string gs(){string s="";char g=getch();while(g<=' ')g=getch();while(g>' '){s+=g;g=getch();}return s;}
    inline void Wi(int a){
        if(a==0)return;if(a<0){a=-a;putchar('-');}
        Wi(a/10);putchar((a%10)^48);
    }
    inline void wln(int a){if(a==0)putchar('0');else Wi(a);putchar('\n');}
    inline void w(int a){if(a==0)putchar('0');else Wi(a);}
    inline void ww(int a){if(a==0)putchar('0');else Wi(a);putchar(' ');}
}
using namespace IO;
const int N=1e6+3,inf=1e18,p=998244353;
namespace D1n0{
    int n;
    string s,s1,s2;
    struct node{
        int mx,sum;
    }f[N][2][2];
    inline int MOD(int x){
        if(x>=p)return x-p;return x;
    }
    inline node operator+(node x,node y){
        if(x.mx>y.mx)return x;
        if(x.mx<y.mx)return y;
        return {x.mx,MOD(x.sum+y.sum)};
    }
    inline node work(){
        for(int i=0;i<=n;++i)f[i][0][0]=f[i][0][1]=f[i][1][0]=f[i][1][1]={-inf,0};
        f[0][1][1]={0,1};
        for(int i=1;i<=n;++i){
            if(s1[i-1]=='o'&&s2[i-1]=='o'){
                for(int j:{0,1})
                for(int k:{0,1}){
                    node lst=f[i-1][j][k];
                    ++lst.mx;
                    f[i][1][1]=f[i][1][1]+lst;
                }
            }
            for(int j:{0,1})
            for(int k:{0,1}){
                node lst=f[i-1][j][k];
                int tj=s1[i-1]=='x',tk=s2[i-1]=='x';
                f[i][tj][tk]=f[i][tj][tk]+lst;
                if(!j&&!tj){
                    ++lst.mx;
                    tj=1;
                    f[i][tj][tk]=f[i][tj][tk]+lst;
                    tj=0;
                    --lst.mx;
                }
                if(!k&&!tk){
                    ++lst.mx;
                    tk=1;
                    f[i][tj][tk]=f[i][tj][tk]+lst;
                    tk=0;
                    --lst.mx;
                }
                if(!j&&!tj&&!k&&!tk){
                    lst.mx+=2;
                    tj=tk=1;
                    f[i][tj][tk]=f[i][tj][tk]+lst;
                }
            }
        }
        return f[n][0][0]+f[n][1][0]+f[n][0][1]+f[n][1][1];
    }
    inline void _(){
        n=r();s=gs();
        for(int i=0;i<n;++i)s1+=s[i],s2+=s[i+n];
        if(n==1){
            ww(s=="oo");wln(1);
            return;
        }
        node ans=work();
        if(s1[0]=='o'&&s2[n-1]=='o'){
            s1[0]='x',s2[n-1]='x';
            node res=work();
            ++res.mx;
            ans=ans+res;
            s1[0]='o',s2[n-1]='o';
        }
        if(s2[0]=='o'&&s1[n-1]=='o'){
            s2[0]='x',s1[n-1]='x';
            node res=work();
            ++res.mx;
            ans=ans+res;
            s2[0]='o',s1[n-1]='o';
        }
        if(s1[0]=='o'&&s2[n-1]=='o'&&s2[0]=='o'&&s1[n-1]=='o'){
            s1[0]='x',s2[n-1]='x';
            s2[0]='x',s1[n-1]='x';
            node res=work();
            res.mx+=2;
            ans=ans+res;
            s1[0]='o',s2[n-1]='o';
            s2[0]='o',s1[n-1]='o';
        }
        ww(ans.mx);wln(ans.sum);
    }
}
signed main(){
    D1n0::_();
}
```
:::
