首先我们证明 $a_{i}\operatorname{xor} a_{k}\ge \min(a_{i}\operatorname{xor}a_{j},a_{j}\operatorname{xor}a_{k})$（$a_{i}<a_{j}<a_{k}$）,我们先将其写为二进制，设 $a_{i},a_{j},a_{k}$ 在第 $x$ 位（$x$ 要最大）存在不同，设其分别为 $A,B,C$，显然 $A\ne C$，然后对 $B$ 分类讨论：

1. 若 $B=A$，显然 $a_{i}\operatorname{xor} a_{k}\ge a_{i}\operatorname{xor}a_{j}$。
2. 若 $B=C$，显然 $a_{i}\operatorname{xor} a_{k}\ge a_{j}\operatorname{xor}a_{k}$。

所以 $a_{i}\operatorname{xor} a_{k}\ge \min(a_{i}\operatorname{xor}a_{j},a_{j}\operatorname{xor}a_{k})$（$a_{i}<a_{j}<a_{k}$）。

然后考虑原问题，先将 $a$ 从小到大排序。设 $F_{i,j,k}$ 表示考虑到第 $i$ 位，第一道菜的末尾是 $j$，第二道菜的末尾是 $k$ 的方案数，大力 `DP` 的复杂度是 $O(n^3)$。

由于 $j,k$ 中一定有一个是 $i$，所以我们设 $F_{i,j,1/2}$ 表示考虑到第 $i$ 位，$i$ 是第 $1/2$ 道菜的末尾，另一道菜的末尾是 $j$ 的方案数，复杂度 $O(n^2)$。

转移方程：
$$
F_{i,j,t}=F_{i,j,t}+F_{i-1,j,t}[a_{i}\operatorname{xor}a_{i-1}\ge k_{t}]
$$

$$
F_{i,i-1,t}=F_{i,i-1,t}+\sum F_{i-1,j,3-t}[a_{j}\operatorname{xor}a_{i}\ge k_{t}]
$$

然后我们可以考虑用字典树维护 $F_{i,j,1/2}$，$O(\log V)$ 求 $\sum F_{i-1,j,3-t}[a_{j}\operatorname{xor}a_{i}\ge k_{t}]$，复杂度是 $O(n\log V)$。

实现时我们可以考虑设 $a_{0}=2^{60}$，最后减去 $F_{n,0,t}$，可以减少初始化的难度。

```cpp
// Fzrcy
#include <bits/stdc++.h>
using namespace std;

typedef long long LL;

namespace IO{
    #define gc ((b1==b2)&&(b2=(b1=buf)+fread(buf,1,1<<20,stdin),b1==b2)?EOF:*b1++)

    char buf[1<<20],*b1=buf,*b2=buf;

    inline int in(){
        char c; int x=0; bool ok=0; while(!isdigit(c=gc))if(c=='-')ok=1;
        while(isdigit(c))x=(x<<3)+(x<<1)+(c^48),c=gc; return ok?-x:x;
    }

    inline LL inLL(){
        char c; LL x=0; bool ok=0; while(!isdigit(c=gc))if(c=='-')ok=1;
        while(isdigit(c))x=(x<<3)+(x<<1)+(c^48),c=gc; return ok?-x:x;
    }

    inline void wr(int x){
        if(x<0)putchar('-'),x=-x;
        if(x>=10)wr(x/10);
        putchar(x%10+'0');
    }
} using IO::in; using IO::wr; using IO::inLL;

constexpr int N=2e5+9;
constexpr int mod=1e9+7;

inline void Mod(int&x){x=(x<0?x+mod:(x>=mod?x-mod:x));}

int n; LL a[N],k1,k2;

struct Trie{
    int ch[N*63][2],s[N*63],cnt;

    inline void up(int x){
        Mod(s[x]=s[ch[x][0]]+s[ch[x][1]]);
    }

    inline int ask(int u,LL V,LL K,int d){
        if(d<0)return s[u];
        int c=((V^K)>>d)&1,ans=0;
        if((K>>d&1)==0)ans=s[ch[u][c^1]];
        return Mod(ans+=ask(ch[u][c],V,K,d-1)),ans;
    }

    inline void ins(int&u,LL V,int f,int d){
        !u&&(u=++cnt);
        if(d==-1){Mod(s[u]+=f);return;}
        return ins(ch[u][V>>d&1],V,f,d-1),up(u);
    }

    inline int Q(int u,LL v,int d){
        if(d==-1)return s[u];
        return Q(ch[u][v>>d&1],v,d-1);
    }
}Tr[2];

int r1,r2;

int main(){
    //FILE* fin=freopen("a.in","r",stdin);
    n=in(),k1=inLL(),k2=inLL();
    for(int i=1;i<=n;i++)a[i]=inLL();
    sort(a+1,a+n+1),a[0]=1ll<<60;
    Tr[0].ins(r1,a[0],1,60);
    Tr[1].ins(r2,a[0],1,60);
    for(int i=2;i<=n;i++){
        int v1=Tr[0].ask(r1,a[i],k2,60);
        int v2=Tr[1].ask(r2,a[i],k1,60);
        if((a[i]^a[i-1])>=k1);else r1=0;
        if((a[i]^a[i-1])>=k2);else r2=0;
        Tr[0].ins(r1,a[i-1],v2,60);
        Tr[1].ins(r2,a[i-1],v1,60);
    }
    int ans=Tr[0].s[r1]+Tr[1].s[r2];
    Mod(ans);
    Mod(ans-=Tr[0].Q(r1,1ll<<60,60));
    Mod(ans-=Tr[1].Q(r2,1ll<<60,60));
    return wr(ans),0;
}
```
