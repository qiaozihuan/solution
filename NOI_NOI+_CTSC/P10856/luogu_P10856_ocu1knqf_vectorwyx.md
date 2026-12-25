> 提示：学习过 01trie **可能**有助于理解本题结构

首先注意到区间 $[l,r]$ 的颜色段数等于 $1+\sum_{i=l}^{r-1}[a_i\not=a_{i+1}]$。那么假设当前所有操作 1 的 $x$ 的异或和为 $X$，操作 2 即为查询 $1+\sum_{i=l}^{r-1}[a_{i\oplus X}\not=a_{(i+1)\oplus X}]$，即我们需要的信息是 $\sum_{i=l}^{r-1}[a_{i\oplus X}\not=a_{(i+1)\oplus X}]$。

接下来考虑一个区间 $[l,r)$ 内的所有下标异或上 $X$ 有什么影响。直觉是 $[l,r)$ 顶多变成 $O(\log (r-l+1))$ 个不交的区间（当然，区间内部顺序可能改变）。为什么？因为如果一个区间形如 $[a2^b,(a+1)2^b)$，那么对于任意的 $X$ 存在 $a'$ 使得 $\forall i\in[a2^b,(a+1)2^b),(i\oplus X)\in[a'2^b,(a'+1)2^b)$，我们把这样的区间称作**特殊**的。实际上可以直接算出 $a'=a\oplus\lfloor\frac{X}{2^b}\rfloor$。放到 01trie 上理解可能更直观，就是说一棵子树异或上一个数之后还是一棵子树，只不过是把某些点的左右儿子互换了而已。

而如果对整个序列建一棵线段树，那它的每个结点对应的都是特殊区间（比如根结点是 $[0,2^k)$），只需按照正常线段树的查询方式就可以将 $[l,r)$ 分裂成 $O(\log (r-l+1))$ 个特殊区间。区间接壤处的贡献是好处理的，而分裂出的每个特殊区间异或上 $X$ 之后还是一个特殊区间，所以问题只剩下求某个特殊区间的信息。注意到一个区间的信息只与它在异或 $X$ 后的内部顺序有关，假设区间长度为 $2^w$，那么内部顺序只与 $X$ 最低的 $w$ 位有关，所以一共有 $2^w$ 种。我们直接把所有情况的答案预处理出来，即对于每个结点 $[l,r](r-l+1=2^w)$ 和 $[0,2^w)$ 中的每个 $x$ 求出 $\sum_{i=l}^{r-1}[a_{i\oplus x}\not=a_{(i+1)\oplus x}]$。这个当然不能暴力枚举，但是可以由这个结点的左右儿子的信息合并上来。具体就是按 $x<2^{w-1}$ 和 $x\ge 2^{w-1}$ 分类讨论，因为 $x$ 的最高位会影响左右儿子在异或 $x$ 后的顺序，抛却最高位剩下的信息都在左右儿子那里处理过了，直接加起来就行。合并的复杂度是 $O(1)$ 的，于是预处理的时空复杂度都是 $O(2^k k)$，因为每个位置都被 $k$ 个结点的区间包含，因此贡献了 $O(k)$ 的复杂度。如果你学过猫树，理解起来应该并不困难；如果你没学过猫树，我建议你去学一学（x

预处理完毕后，查询某个特殊区间的信息的复杂度变成 $O(1)$，那么询问 $[l,r]$ 的复杂度是 $O(k)$ 的。至此我们解决了本题。

赛时懒得写线段树了，就差分了一下，毕竟 $[0,r)$ 是很容易裂成 $O(\log r)$ 个特殊区间的。

代码如下：（码字不易，点个赞再走呗 QAQ，非常感谢！！）

```cpp
#include<bits/stdc++.h>
namespace vectorwyx{
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
#define eb emplace_back
#define mk make_pair
#define sml(x,y) (x=min(x,y))
#define big(x,y) (x=max(x,y))
#define ll long long
#define uint unsigned
#define ull unsigned long long
#define umap unordered_map
#define db double
#define fo(i,x,y) for(int i=(x);i<=(y);++i)
#define go(i,x,y) for(int i=(x);i>=(y);--i)
#define ptc putchar
#define gtc getchar
#define emp emplace
#define re return
#define co continue
#define brk break
#define HH (ptc('\n'))
#define bctz __builtin_ctz
#define bclz __builtin_clz
#define bppc __builtin_popcount
using namespace std;
ll seed=chrono::system_clock::now().time_since_epoch().count();
mt19937 rnd(seed);
inline int rm(int x,int y){return (int)(rnd()%(y-x+1ll)+x);}
inline int read(){signed ch=getchar();int x=0,f=1;while(!isdigit(ch)){if(ch==(int)('-'))f=-1;ch=getchar();}while(isdigit(ch)){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}return x*f;}
template<typename T> void out(T *a,int l,int r){fo(i,l,r) cout<<*(a+i)<<' ';puts("");}

const int N=1<<19;
int a[N],n,lg,q,ct,X,f[19][N];
struct Node{
    int l,r,v;
}bit[30];

namespace Pool{
const int N=1e7;
int pool[N],id=1;
int* get(int len){
    int* ret=&pool[id];
    id+=len;
    re ret;
}
}

namespace Seg{
int* tr[20][N<<1];

void build(){
    for(int i=0;i<lg;i++){
        for(int j=0;j<n;j+=1<<i){
            tr[i][j]=Pool::get(1<<i);
            if(!i) co;
            int mid=j+(1<<(i-1))-1;
            int s=(1<<(i-1));
            fo(k,0,s-1){
                tr[i][j][k]=tr[i-1][j][k]+tr[i-1][j+s][k]+(a[mid^k]!=a[(mid+1)^k]);
                tr[i][j][k|s]=tr[i-1][j^s][k]+tr[i-1][(j+s)^s][k]+(a[mid^(k|s)]!=a[(mid+1)^(k|s)]);
            }
        }
    }
}
}

int ask(int r){//开区间
    int l=0,ret=0;
    ct=0;
    go(i,lg-1,0) if(r>>i&1){
        ++ct;
        bit[ct].v=i;
        bit[ct].l=l;
        bit[ct].r=l+(1<<i)-1;
        l+=1<<i;
    }
    int lst=0;
    fo(j,1,ct){
        int i=bit[j].v;
        int qwq=(bit[j].l^((X>>i<<i)));
        ret+=Seg::tr[i][qwq][X&((1<<i)-1)];
        ret+=a[bit[j].r^X]!=a[(bit[j].r+1)^X];
    }
    re ret;
}

signed main(){
    int oo=read();cin>>lg>>q;
    n=1<<lg;
    fo(i,0,n-1) a[i]=read();
    Seg::build();
    int lst=0;
    while(q--){
        int o=read();
        if(o==1){
            int x=read();if(oo) x^=lst;
            X^=x;
            co;
        }
        int l=read(),r=read();if(oo) l^=lst,r^=lst;
        if(l>r) swap(l,r);
        int ans=1+ask(r)-ask(l);
        cout<<ans<<'\n';
        if(oo) lst=ans;
    }
    return 0;
}
}
/*
-------------------------------------------------
*/










signed main(){re vectorwyx::main();}
```
