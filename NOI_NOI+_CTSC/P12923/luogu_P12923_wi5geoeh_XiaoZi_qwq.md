首先可能成为答案的串一定是原串的前缀。一个 trivial 的想法是如果这个串是原串的一个周期，那么可以在 $\dfrac{n}{i}$ 次匹配后求出答案。这启发我们用定长分块来判断一个长度是否合法。

具体地，在判断长度 $i$ 是否可以合法时，我们将原串分为 $\lceil\dfrac{n}{i}\rceil$ 个块，（除了最后一个散块）每一个块的块长为 $i$。这样的好处是如果存在合法匹配方案，那么对于每一个块，存在使用至多两次匹配来覆盖该块的方案。找匹配位置可以在每一个位置 $x$ 维护 $L_x,R_x$，满足：
$$
\begin{aligned}
L_x&=\max_k [S[1:k]=S[x:x+k-1]]k\\
R_x&=\max_k [S[1:k]=\operatorname{reverse}(S[x-k+1:x])]k
\end{aligned}
$$
也就是对于长度在 $[1,L_x]$ 的前缀，$x$ 是其一次出现的起始位置；对于长度在 $[1,R_x]$ 的前缀，$x$ 是其反串一次出现的结束位置。

接下来考虑怎么判断一个块是否被覆盖。如果只使用一次覆盖，那么只需要判断 $\max(L_l,R_r)$ 和 $i$ 的大小关系即可；使用两次覆盖，需要进行分类讨论：

- 如果由两次正串的匹配覆盖：容易发现两次匹配的起始位置 $x,y$ 满足 $x<l<y$，于是找到最小 $y$ 和最大的 $x$，判断是否存在 $y-x\le i$ 即可。
- 如果由两次反串的匹配覆盖：容易发现两次匹配的结束位置 $x,y$ 满足 $x<r<y$，于是找到最小 $y$ 和最大的 $x$，判断是否存在 $y-x \le i$ 即可；
- 如果由一次正串匹配和一次反串匹配覆盖：记正串的起始位置为 $x$ 和反串的结束位置为 $y$：
  - 如果 $x,y\in (l,r)$ ：满足 $x\le y+1$，找到大于 $l$ 的最小 $x$ 和小于 $r$ 的最大 $y$ 判断即可。
  - 如果 $x,y \notin (l,r)$：满足 $y-x<2i$，找到小于 $l$ 的最大 $x$ 和大于 $r$ 的最小 $y$ 判断即可。

接下来只需要维护结束位置和起始位置集合，支持询问一个数的前驱和后继，和删除一个位置。这个用并查集容易维护，时间复杂度 $O(n\alpha(n)\log n)$。

```cpp
const int N=1e6+500,k=131,k1=233,p=998244353;
int n,f[N],g[N];
ull H[N],revH[N],pw[N];
ll H1[N],revH1[N],pw1[N];
char s[N];
inline ull Hash(int l,int r){return H[r]-H[l-1]*pw[r-l+1];}
inline ull revHash(int l,int r){return revH[l]-revH[r+1]*pw[r-l+1];}
inline ull Hash1(int l,int r){return ((H1[r]-H1[l-1]*pw1[r-l+1]%p)%p+p)%p;}
inline ull revHash1(int l,int r){return ((revH1[l]-revH1[r+1]*pw1[r-l+1]%p)%p+p)%p;}
#define vilid(x) (1<=(x) && (x)<=n)
struct DSU{
    int f[N];
    void init(){
        For(i,1,n+1) f[i]=i;
    }
    int find(int x){return f[x]==x ? x : (f[x]=find(f[x]));}
    void link(int u,int v){
        f[find(u)]=find(v);
    }
}pref,suff,preg,sufg;
void del_f(int x){
    pref.link(x,x-1);
    suff.link(x,x+1);
}
void del_g(int x){
    preg.link(x,x-1);
    sufg.link(x,x+1);
}
vector<int> fq[N],gq[N];
int main()
{
    scanf("%s",s+1),n=strlen(s+1);
    pw[0]=pw1[0]=1;
    For(i,1,n){
        H[i]=H[i-1]*k+s[i];
        H1[i]=(H1[i-1]*k1+s[i])%p;
        pw[i]=pw[i-1]*k;
        pw1[i]=pw1[i-1]*k1%p;
    }
    Down(i,n,1){
        revH[i]=revH[i+1]*k+s[i];
        revH1[i]=(revH1[i+1]*k1+s[i])%p;
    }
    For(i,1,n){
        int L=1,R=n-i+1,mid,ans=0;
        while(L<=R){
            mid=L+R>>1;
            if(Hash(1,mid)==Hash(i,i+mid-1) && Hash1(1,mid)==Hash1(i,i+mid-1))
                ans=mid,L=mid+1;
            else
                R=mid-1;
        }
        f[i]=ans;
        L=1,R=i,mid,ans=0;
        while(L<=R){
            mid=L+R>>1;
            if(Hash(1,mid)==revHash(i-mid+1,i) && Hash1(1,mid)==revHash1(i-mid+1,i))
                ans=mid,L=mid+1;
            else
                R=mid-1;
        }
        g[i]=ans;
    }
    pref.init(),preg.init(),suff.init(),sufg.init();
    For(i,1,n) fq[f[i]].ep(i),gq[g[i]].ep(i);
    For(i,1,n){
        for(int x : fq[i-1])
            del_f(x);
        for(int x : gq[i-1])
            del_g(x);
        int l,r=0;
        bool flag=1;
        while(r!=n){
            l=r+1,r=min(n,r+i);
            int u,v;
            u=suff.find(l),v=pref.find(l);
            if(vilid(u) && vilid (v) && u-v<=i)
                continue;
            u=sufg.find(r),v=preg.find(r);
            if(vilid(u) && vilid (v) && u-v<=i)
                continue;
            u=pref.find(l);
            if(vilid(u) && r-u<i)
                continue;
            u=suff.find(l),v=preg.find(r);
            if(vilid(u) && vilid(v) && u<=v+1)
                continue;
            u=pref.find(l),v=sufg.find(r);
            if(vilid(u) && vilid(v) && v-u<2*i)
                continue;
            flag=0;
            break;
        }
        if(flag) printf("%d ",i);
    }
    return 0;
}
```
