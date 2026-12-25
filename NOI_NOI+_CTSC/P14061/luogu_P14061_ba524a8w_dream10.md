## Hints

- 怎么判断回文串？

::::info[]
 $\qquad$（哈希，Manacher）
::::

- 怎么解决单个询问？

::::info[]
$\qquad$（Dp，贪心）
::::
- 哪种方法更有前途？

::::info[]
$\qquad$（贪心）
::::

- 每一种长度的回文串都要考虑吗？如果不是，怎么更好地刻画。


::::info[]
$\qquad$（只要 $k,k+1$ 长度，按照某些字符左右拓展容易刻画）
::::

- 最终答案小的时候，有什么高效算法？
- $k$ 小的时候，有什么高效算法？

## Solution

先读提示。

只有 $k,k+1$ 长度的串有用，考虑贪心，从 $l$ 开始找到右端点最小的回文串 $[l^\prime,r^\prime],l\leq l^\prime$，答案加一，递归到 $[r^\prime+1,r]$ 的问题。容易想到可以倍增跳。

这里容易发现对 $k$ 分治。

### $k\leq B$

将所有 $k$ 相同的询问一起处理，提前处理倍增数组，达到 $O(nB\log n+q\log n)$。

发现可以平衡复杂度，于是使用 $O(1)$ 修改， $O(\sqrt{n})$ 查询的数据结构做到 $O(nB+q\sqrt{n})$。

### $k > B$

答案不超过 $n/B$，可以直接跳。

按照回文串奇偶性，维护中心点，需要查找后继。

无脑实现是平衡树 $O(n\log n+qn/B\log n)$。

然而发现如果是不断删除点可以用序列并查集维护，达到 $O(n+qn/B)$。

以下是参考代码：

::::info[Code]
```
#include<bits/stdc++.h>
using namespace std;
template<typename T>
void read(T &a){
    #define gc getchar()
    char c;a=0;int f=1;
    while(!isdigit(c=gc))if(c=='-')f=-1;
    do a=a*10+c-'0';
    while(isdigit(c=gc));
    a*=f;
}
template<typename T>
void write(T a){
    if(a<0)putchar('-'),a=-a;
    if(a>=10)write(a/10);
    putchar('0'+a%10);
}
char GC(){
    char c=getchar();
    while(c<=32)c=getchar();
    return c;
}
template<typename T>
void chmin(T &x,T y){if(x>y)x=y;}
template<typename T>
void chmax(T &x,T y){if(x<y)x=y;}
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
typedef unsigned int ui;
typedef pair<int,int> PII;
typedef pair<ll,int> PLI;
typedef __int128 lll;
mt19937 rng(chrono::system_clock::now().time_since_epoch().count());
int RRand(int n){return (ull)rng()*n>>32;}
int RRand(int l,int r){return l+RRand(r-l+1);}
bool bg_memory;
chrono::_V2::system_clock::time_point bg_clock,en_clock;
namespace GENSOKYO{
void gskinit(){
}
int n,q;
const int MAXN=400010;
char s[MAXN];
namespace MNC{
char s[MAXN];
int p[MAXN];
void init(char *_s,int n){
    s[0]='&';
    s[1]='#';
    for(int i=1;i<=n;++i){
        s[i*2]=_s[i];
        s[i*2+1]='#';
    }
    s[n*2+2]='|';
    p[1]=1;
    for(int i=2,l=1,r=1;i<=2*n+1;++i){
        if(i<=r)p[i]=min(p[2*l-i],r-i+1);
        else p[i]=1;
        while(s[i-p[i]]==s[i+p[i]])p[i]++;
        if(i+p[i]-1>r){
            r=i+p[i]-1;
            l=i;
        }
    }
    // for(int i=1;i<=2*n+1;++i)printf("%d ",p[i]);puts("");
}
bool check(int l,int r){
    return p[l+r]-1>=r-l+1;
}
}
int oans[MAXN];
struct Q{
    int l,r,id;
    Q(){}
    Q(int l,int r,int id):l(l),r(r),id(id){}
};
vector<Q> qs[MAXN];
vector<int> ps[MAXN];
int f[MAXN];
int g[MAXN];
namespace DS2{
    
const int B=450;
int cB;
int bel[MAXN],lB[MAXN],rB[MAXN];
int F[MAXN],G[MAXN];
void init(){
    cB=(n+B-1)/B;
    for(int i=1;i<=cB;++i){
        lB[i]=(i-1)*B+1;
        rB[i]=min(i*B,n);
        for(int j=lB[i];j<=rB[i];++j){
            bel[j]=i;
        }
    }
}
void build(){
    for(int i=1;i<=cB;++i){
        for(int j=rB[i];j>=lB[i];--j){
            if(f[j]>rB[i]){
                G[j]=g[j];
                F[j]=f[j];
            }else{
                G[j]=g[j]+G[f[j]];
                F[j]=F[f[j]];
            }
        }
    }
}
}
int ufa1[MAXN];
int gf1(int x){if(x>n)return n+1;return ufa1[x]==x?x:ufa1[x]=gf1(ufa1[x]);}
int ufa2[MAXN];
int gf2(int x){if(x>n)return n+1;return ufa2[x]==x?x:ufa2[x]=gf2(ufa2[x]);}
void main(){
    read(n),read(q);
    scanf("%s",s+1);
    MNC::init(s,n);
    for(int i=1,l,r,k;i<=q;++i){
        read(l),read(r),read(k);
        qs[k].emplace_back(Q(l,r,i));
    }
    for(int i=1;i<=n;++i){
        ps[MNC::p[i*2]].emplace_back(2*i);
        if(i>1)ps[MNC::p[i*2-1]].emplace_back(2*i-1);
    }
    DS2::init();
    int B=300;
    for(int i=1;i<=n+1;++i)ufa1[i]=ufa2[i]=i;
    for(int i=1;i<=n;++i){
        for(int j:ps[i]){
            //deactivate j
            if(j%2==0){
                ufa1[j/2]=j/2+1;
            }else{
                ufa2[j/2]=j/2+1;
            }
        }
        if(i<B)continue;
        for(auto j:qs[i]){
            int l=j.l,r=j.r;
            int p=l,p0,p1;
            while(p<=r){
                // printf("p = %d < %d i= %d\n",p,r,i);
                if(i%2==0){
                    p0=gf2(p+i/2-1)+i/2;
                    p1=gf1(p+i/2)+i/2;
                    // printf("pp %d %d(%d) %d [%d,%d] i=%d p[821*2+1]=%d\n",p,p0,gf2(p+i/2-1),p1,p,r,i,MNC::p[821*2+1]);
                    if(min(p1,p0)>r)break;
                    else{
                        p=min(p0,p1)+1;
                        oans[j.id]++;
                    }
                }else{
                    p0=gf2(p+i/2)+i/2+1;
                    p1=gf1(p+i/2)+i/2;
                    if(min(p1,p0)>r)break;
                    else{
                        p=min(p0,p1)+1;
                        oans[j.id]++;
                    }
                }
            }
        }
    }
    for(int i=1;i<=B-1;++i){
        if(!qs[i].size())continue;
        for(int j=1;j<=n;++j){
            if(j+i-1<=n&&MNC::check(j,j+i-1)){
                f[j]=j+i;
                g[j]=1;
            }else if(j+i+1-1<=n&&MNC::check(j,j+i+1-1)){
                f[j]=j+i+1;
                g[j]=1;
            }else{
                f[j]=j+1;
                g[j]=0;
            }
            // printf("j %d : %d %d\n",j,f[j],g[j]);
        }
        DS2::build();
        // puts("fdassdfdfsadsa");
        for(auto j:qs[i]){
            int l=j.l,r=j.r;
            int p=l;
            while(l<=r&&DS2::F[l]<=r+1){
                oans[j.id]+=DS2::G[l];
                l=DS2::F[l];
            }
            while(l<=r&&f[l]<=r+1){
                oans[j.id]+=g[l];
                l=f[l];
            }
        }
    }
    for(int i=1;i<=q;++i)write(oans[i]),putchar('\n');
}
}
bool en_memory;
signed main(){
    bg_clock=chrono::high_resolution_clock::now();
    GENSOKYO::gskinit();
    int T=1;//cin>>T;
    while(T--)GENSOKYO::main();
    en_clock=chrono::high_resolution_clock::now();
    auto duration_clock=chrono::duration_cast<chrono::microseconds>(en_clock-bg_clock);
    double duration_count=duration_clock.count()*0.001;
    double memory_used=(&en_memory-&bg_memory)/1024.0/1024;
    // cerr<<"Time:"<<duration_count<<"ms"<<endl;
    // cerr<<"Memory: "<<memory_used<<"MB"<<endl;
    return 0;
}
```
::::

## Gossip

我得了72分。第一没有考虑到 $k>B$ 的时候不考虑加而是删好做。然后写了一个分块平衡复杂度，不能通过。这启示我，再好的技巧，如果方向不对，还是没有高效的指望。第二没有考虑到 $k<B$ 的时候也可以平衡复杂度。我主要都在调大的平衡，没有注意到小的平衡。这启示我，要有整体观，更要有部分观。

发现任何一个优化应当都能通过。
