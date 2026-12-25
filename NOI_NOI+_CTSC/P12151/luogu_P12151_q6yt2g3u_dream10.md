## Hint

1. 如何利用 $k$ 很小的性质？ 考虑状压 dp。
2. 对于询问的区间，如何快速进行 dp？使用矩阵乘法，区间数据结构。
3. 然而复杂度仍然很大，如果询问的所有 $x$ 都相同，有什么优化的技巧？使用位运算。

## Solution

对于这个问题，有一个朴素的 dp，设 $f(i,j)$ 表示处理了前 $i$ 个位置，$[i-k,i-1]$ 这个区间点被激活的情况，这些点的最大值的最小值。转移就枚举自己的子集，取所有转移可能的最小值。

然后发现这个东西其实可以用矩阵乘法刻画，对于一个区间，如果 dp 进去的状态是 $S$ 出来的状态是 $T$，那么可以算出这个区间处理之后的最大值的最小值，可以使用线段树加上 $(\min,\max)$ 操作的矩阵乘法维护。（注意，这里是把 $\min$ 当成加法，把 $\max$ 当成乘法，因为 $\max$ 有对 $\min$ 的分配律。）对于询问就向量乘矩阵。

此时分析复杂度为 $O(n8^k+q\log n4^k)$。

被特殊性质 B 启发，如果 $x$ 只有一种，我们就可以轻松使用位运算优化了。

如何推广呢？我们利用单调性，把询问进行升序排序，那么对于这些矩阵来说只有 0 变成 1，好处理了很多。接着就要找到 0 变成 1 的时间。首先，对于叶子，可以直接算出 dp 值，然后在合适的时候加入。但是对于非叶子，就不好算了，如果还是进行矩阵乘法，非常的劣。我们只从左右儿子被更新的部分进行矩阵乘法的过程。发现最多只有 $O(n4^k)$ 次翻转，每次进行到父亲的处理都会翻转一次，复杂度均摊。

继续分析复杂度，需要对叶子节点的值进行加入，这里大概有 $O(n4^k)$ 个值，使用计数排序和之前提到的均摊的父亲从左右儿子更新的部分转移，使用压位可以快速找到需要翻转的位，总复杂度可以做到 $O(n \log n + n4^k)$。然后处理叶子节点的 dp 值要 $O(n 3^k)$，询问是 $O(\frac{q\log n4^k}{w})$。

总共复杂度 $O(n4^k+\frac{q\log n4^k}{w})=O(\frac{n8^k}{w}+\frac{q\log n4^k}{w})$。

这题卡常数，记得使用 `__builtin_ctz`，快读快写，自底向上加剪枝，静态全局 `vector`进行优化。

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
int ccc=0;
namespace GENSOKYO{
int n,q,K;
const int MAXN=20010,INF=10000000,KK=1<<5;
int c[MAXN],a[MAXN],b[MAXN],d[MAXN][KK];
int popc[KK];
int leaf[MAXN];
bool ans[100010];
struct Q{
    int l,r,id;
    Q(){}
    Q(int l,int r,int id):l(l),r(r),id(id){}
};
vector<Q> qs[1000010];
struct P{
    int pos,y,z;
    P(){}
    P(int pos,int y,int z):pos(pos),y(y),z(z){}
};
vector<P> ps[1000010];
struct Mat{
    ui a[KK],b[KK];
    void clear(){
        for(int i=0;i<1<<K;++i)a[i]=b[i]=0;
    }
};
struct Vec{
    ui a;
    void clear(){
        a=0;
    }
};
Vec operator*(const Vec &A,const Mat &B){
    Vec C;C.clear();
    for(int j=0;j<1<<K;++j)
        if(A.a&B.b[j])
            C.a|=1<<j;
    return C;
}
Mat tr[MAXN<<2];
void build(int x,int L,int R){
    tr[x].clear();
    if(L==R){
        for(int i=0;i<1<<K;++i){
            for(int j=i;;j=(j-1)&i){
                int val=c[L]-d[L][j];
                if(val<=1000000)
                    ps[max(0,val)].emplace_back(P(L,i,((i^j)<<1)&((1<<K)-1)));
                if(val+a[L]<=1000000)
                    ps[max(0,val+a[L])].push_back(P(L,i,((i^j)<<1|1)&((1<<K)-1)));
                if(!j)break;
            }
        }
        leaf[L]=x;
    }else{
        int mid=L+R>>1;
        build(x<<1,L,mid);
        build(x<<1|1,mid+1,R);
    }
}
Vec res;
void upd(int pos,int y,int z){
    static vector<pair<int,int>> tmp1,tmp2;
    int x=leaf[pos],fx;
    tr[x].a[y]|=1<<z;
    tr[x].b[z]|=1<<y;
    tmp1.assign({{y,z}});
    while(x!=1){
        fx=x>>1;
        if(~x&1){
            if(!tmp1.size())return;
            tmp2.clear();
            for(auto &_i:tmp1){
                int i=_i.first,j=_i.second;
                ui mask=~tr[fx].a[i]&tr[x^1].a[j];
                while(mask){
                    int pos=__builtin_ctz(mask);
                    mask^=1<<pos;
                    tr[fx].a[i]|=1<<pos;
                    tr[fx].b[pos]|=1<<i;
                    tmp2.emplace_back(i,pos);
                }
            }
            tmp1.swap(tmp2);
        }else{
            if(!tmp1.size())return;
            tmp2.clear();
            for(auto &_i:tmp1){
                int i=_i.first,j=_i.second;
                ui mask=~tr[fx].b[j]&tr[x^1].b[i];
                while(mask){
                    int pos=__builtin_ctz(mask);
                    mask^=1<<pos;
                    tr[fx].a[pos]|=1<<j;
                    tr[fx].b[j]|=1<<pos;
                    tmp2.emplace_back(pos,j);
                }
            }
            tmp1.swap(tmp2);
        }
        if(!tmp1.size())break;
        x>>=1;
    }
}
void qry(int x,int L,int R,int l,int r){
    if(l<=L&&R<=r){
        res=res*tr[x];
    }else{
        int mid=L+R>>1;
        if(l<=mid)qry(x<<1,L,mid,l,r);
        if(r>mid)qry(x<<1|1,mid+1,R,l,r);
    }
}
void main(){
    for(int i=0;i<KK;++i)popc[i]=__builtin_popcount(i);
    cin>>n>>q>>K;
    for(int i=1;i<=n;++i)read(c[i]);
    for(int i=1;i<=n;++i)read(a[i]);
    for(int i=1;i<=n;++i)read(b[i]);
    for(int i=1;i<=n;++i){
        for(int j=0;j<1<<K;++j){
            d[i][j]=0;
            for(int o=0;o<K;++o)
                if((j>>o&1)&&i-1-o>=1)
                    d[i][j]+=b[i-1-o];
        }
    }
    for(int i=0;i<=1000000;++i)ps[i].clear(),qs[i].clear();
    build(1,1,n);
    for(int i=1,l,r,x;i<=q;++i){
        read(l),read(r),read(x);
        qs[x].emplace_back(Q(l,r,i));
    }
    for(int i=0;i<=1000000;++i){
        for(auto &j:ps[i]){
            upd(j.pos,j.y,j.z);
        }
        for(auto &j:qs[i]){
            res.a=1;
            qry(1,1,n,j.l,j.r);
            ans[j.id]=!!res.a;
        }
    }
    for(int i=1;i<=q;++i)
        puts(ans[i]?"Yes":"No");
}
}
signed main(){
    int T=1;cin>>T>>T;
    while(T--)GENSOKYO::main();
    cerr<<(double)clock()/CLOCKS_PER_SEC<<endl;
    return 0;
}
```

蓬莱人形好题！我非常喜欢。

感谢 Liuxizai 给我提供了特殊性质 B 推广的思路。
