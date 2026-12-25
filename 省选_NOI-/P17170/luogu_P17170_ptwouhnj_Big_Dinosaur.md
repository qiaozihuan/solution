一个不需要扫描线的做法。

设第 $i$ 行所有操作异或和为 $b_i$，第 $j$ 列所有操作异或和为 $c_j$，则要满足 $b_i\oplus c_j=a_{i,j}$。

先处理掉没有符合要求的 $b,c$ 的情况。

那么，注意到：

- $b_1\oplus c_1=a_{1,1}$。
- $b_2\oplus c_1=a_{2,1}$。

两式异或得到 $b_1 \oplus b_2 = a_{1,1}\oplus a_{2,1}$。

同理，对于任意 $i(i<n)$：

- $b_i\oplus c_1=a_{i,1}$。
- $b_{i+1}\oplus c_1=a_{i+1,1}$。

$b_i \oplus b_{i+1} = a_{i,1}\oplus a_{i+1,1}$。

这样，可以得到对于任意 $i$，有 $b_i = b_1 \oplus a_{1,1} \oplus a_{i,1}$。

对于列，也有类似结论，$c_i = c_1 \oplus a_{1,1} \oplus a_{1,i}$。

又由于 $b_1\oplus c_1=a_{1,1}$，有 $b_1\oplus a_{1,1}=c_1$。这样所有 $b,c$ 中的元素可以用 $b_1 \oplus x$ 表示。

接下来，考虑得到一个 $b_i$ 或 $c_j$ 需要多少次操作。观察得若 $b_i=0$ 无需操作。若 $0<b_i\leq R_i$ 只需一次操作。若 $R_i<b_i<2^{\lfloor\log R_i\rfloor+1}$，则需要两次：第一次 $2^{\lfloor\log R_i\rfloor}$，第二次 $b_i \oplus 2^{\lfloor\log R_i\rfloor}$。若 $b_i\geq 2^{\lfloor\log R_i\rfloor+1}$，则 $b_i$ 最高位无论如何都不可以变成 $1$，没有合法操作方案。$c_j$ 同理。

至此，已经将问题转化为这样：

你需要选择一个数 $k$，你需要最小化 $\sum_{i=1}^{n+m}[k\oplus x_i>0]+[k\oplus x_i > p_i]+\operatorname{inf}\times[k\oplus x_i \geq 2^{\lfloor\log p_i\rfloor+1}]$。

异或操作考虑 01-Trie。对于每一个方括号可以在 01-Trie 上选出 $O(\log W)$ 个结点（$W$ 为 $a_{i,j},R_i,C_j$ 的值域）使得这些结点覆盖方括号中条件成立的 $x$，对这些结点打上权值标记。最后跑一遍 01-Trie 即可。记录一个结点所有祖先标记之和，若到一个空结点，则这个结点对应范围已经没有标记了，这里面的数贡献为这个和。否则，继续搜两个子树的根节点。

具体实现可以见代码。

:::info[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define ri int
#define fi first
#define se second
#define pii pair<int,int>
#define mp make_pair
#define pb push_back
using namespace std;
namespace IO{
    char ibuf[(1<<20)+1],*iS,*iT;
    #if ONLINE_aUDGE
        #define getc() (iS==iT?iT=(iS=ibuf)+fread(ibuf,1,(1<<20)+1,stdin),(iS==iT?EOF:*iS++):*iS++)
    #else
        #define getc() getchar()
    #endif
    inline int r(){
        int o=1,p=0;
        char c=getc();
        while(c<'0'||c>'9'){if(c=='-')o=-1;c=getc();}
        while(c>='0'&&c<='9'){p=(p<<1)+(p<<3)+(c^48);c=getc();}
        return o*p;
    }
    inline char gc(){char q=getc();while(q<=' ')q=getc();return q;}
    inline string gs(){string s="";char g=getc();while(g<=' ')g=getc();while(g>' '){s+=g;g=getc();}return s;}
    inline void Wi(int a){
        if(a==0)return;if(a<0){a=-a;putchar('-');}
        Wi(a/10);putchar((a%10)^48);
    }
    inline void wln(int a){if(a==0)putchar('0');else Wi(a);putchar('\n');}
    inline void w(int a){if(a==0)putchar('0');else Wi(a);}
    inline void ww(int a){if(a==0)putchar('0');else Wi(a);putchar(' ');}
}
using namespace IO;
const int N=50002,inf=1e18;
namespace D1n0{
    int ans,n,m,mb[N],mc[N],b[N],c[N];
    vector<int>a[N];
    struct trie{
        int son[N*180][2],t[N*180],cnt;
        inline void ins(int x,int y,int z){
            int id=1;
            //if k^x > y val+=z
            for(ri i=29;~i;--i){
                int k=(x>>i)&1,k2=(y>>i)&1;
                if(!son[id][k^k2])son[id][k^k2]=++cnt;
                if(!k2){
                    if(!son[id][1^k])son[id][1^k]=++cnt;
                    t[son[id][1^k]]+=z;
                }
                id=son[id][k^k2];
            }
        }
        inline void clear(){
            for(ri i=1;i<=cnt;++i)son[i][0]=son[i][1]=t[i]=0;
            cnt=1;
        }
        inline void query(int id,int res){
            if(!id){ans=min(ans,res);return;}
            res+=t[id];
            query(son[id][0],res);
            query(son[id][1],res);
        }
    }tr;
    inline void solve(){
        n=r();m=r();
        tr.clear();
        for(ri i=1;i<=n;++i)mb[i]=r();
        for(ri i=1;i<=m;++i)mc[i]=r();
        for(ri i=1;i<=n;++i){
            a[i].resize(m+1);
            for(ri j=1;j<=m;++j)a[i][j]=r();
        }
        b[1]=0;
        for(ri i=2;i<=n;++i)b[i]=b[i-1]^(a[i][1]^a[i-1][1]);
        c[1]=a[1][1];
        for(ri i=2;i<=m;++i)c[i]=c[i-1]^(a[1][i]^a[1][i-1]);
        for(ri i=1;i<=n;++i)
        for(ri j=1;j<=m;++j)
        if(a[i][j]!=(b[i]^c[j])){wln(-1);return;}
        for(ri i=1;i<=n;++i){
            tr.ins(b[i],0,1);
            tr.ins(b[i],mb[i],1);
            int k=__lg(mb[i]);
            if(k!=29)tr.ins(b[i],(1ll<<k+1)-1,3e5);
        }
        for(ri i=1;i<=m;++i){
            tr.ins(c[i],0,1);
            tr.ins(c[i],mc[i],1);
            int k=__lg(mc[i]);
            if(k!=29)tr.ins(c[i],(1ll<<k+1)-1,3e5);
        }
        ans=inf;
        tr.query(1,0);
        if(ans>=300000)wln(-1);else wln(ans);
    }
    inline void _(){
        int t=r();
        while(t--)solve();
    }
}
signed main(){
    D1n0::_();
}
```
:::
