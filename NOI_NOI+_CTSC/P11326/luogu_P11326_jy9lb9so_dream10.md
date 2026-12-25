## Solution

首先对于一个固定的 $01$ 串进行分析 Alice 的胜利条件。

Alice 的操作不改变 $1$ 的奇偶性，Bob 的操作只有 $00$ 会改变奇偶性。而且 Bob 肯定有方法做 $00$ 以外的操作，否则是全 $0$ 串。

假设 Bob 全部都进行 $00$ 以外的操作，那么会改变 $\lfloor \frac{n-1}{2} \rfloor$ 次奇偶。而且如果 Bob 可以选择 00 的话，他必然可以决定最后的结果，所以不能让 Bob 有操作00 的机会。所以必要条件是 

- $1$ 的个数和 $\lfloor \frac{n-1}{2} \rfloor$ 奇偶性不同。
- 没有多于一次出现 00 子串。

而且这两个条件还是充要的。

然后进行 dp，$dp_{i,0/1,0/1,0/1}$ 表示前 $i$ 个数，最后一个数是 $0/1$，出现过 $00$ 的次数，$1$ 的个数的奇偶性。

然后矩阵光速幂优化。 $O((T+\sum m)8^2)$ （向量乘矩阵）

提醒下，ans 向量设初值的时候要让他结尾是 $4$，否则会多算 $00$。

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
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
typedef unsigned int ui;
typedef pair<int,int> PII;
typedef pair<ll,int> PLI;
typedef __int128 lll;
mt19937 eg;
const int P=1000000007;
ll qpow(ll a,ll b){ll c=1;for(;b;b>>=1,a=a*a%P)if(b&1)c=c*a%P;return c;}
ll n,m;
const int MAXN=500010;
struct Node{
    ll a;int v;
}a[MAXN];
struct Vec{
    ll a[8];
    Vec(){memset(a,0,sizeof a);}
};
struct Mat{
    ll a[8][8];
    Mat(){
        memset(a,0,sizeof a);
    }
    void _1(){
        memset(a,0,sizeof a);
        for(int i=0;i<8;++i)a[i][i]=1;
    }
};
Mat operator * (Mat A,Mat B){
    Mat C;
    for(int i=0;i<8;++i)
        for(int j=0;j<8;++j)
            for(int k=0;k<8;++k)
                C.a[i][j]=(C.a[i][j]+A.a[i][k]*B.a[k][j])%P;
    return C;
}
Vec operator * (Vec A,Mat B){
    Vec C;
    for(int j=0;j<8;++j)
        for(int k=0;k<8;++k)
            C.a[j]=(C.a[j]+A.a[k]*B.a[k][j])%P;
    return C;
}
Mat pre[4][65536];
int T;
signed main(){
    // freopen("game5.in","r",stdin);
    // freopen("game.out","w",stdout);
    eg.seed(chrono::system_clock::now().time_since_epoch().count());
    pre[0][0]._1();
    pre[0][1].a[0][2]=1;
    pre[0][1].a[0][5]=1;
    pre[0][1].a[1][3]=1;
    pre[0][1].a[1][4]=1;
    pre[0][1].a[2][7]=1;
    pre[0][1].a[3][6]=1;
    pre[0][1].a[4][0]=1;
    pre[0][1].a[4][5]=1;
    pre[0][1].a[5][1]=1;
    pre[0][1].a[5][4]=1;
    pre[0][1].a[6][2]=1;
    pre[0][1].a[6][7]=1;
    pre[0][1].a[7][3]=1;
    pre[0][1].a[7][6]=1;
    for(int i=2;i<65536;++i)pre[0][i]=pre[0][1]*pre[0][i-1];
    pre[1][0]._1();pre[1][1]=pre[0][65535]*pre[0][1];
    for(int i=2;i<65536;++i)pre[1][i]=pre[1][1]*pre[1][i-1];
    pre[2][0]._1();pre[2][1]=pre[1][65535]*pre[1][1];
    for(int i=2;i<65536;++i)pre[2][i]=pre[2][1]*pre[2][i-1];
    pre[3][0]._1();pre[3][1]=pre[2][65535]*pre[2][1];
    for(int i=2;i<65536;++i)pre[3][i]=pre[3][1]*pre[3][i-1];
    cin>>T;
    while(T--){
        cin>>n>>m;
        for(int i=1;i<=m;++i)read(a[i].a),read(a[i].v);
        ll res=0;
        Vec ans;
        ans.a[4]=1;
        a[0].a=0;
        a[m+1].a=n;
        for(int i=1;i<=m+1;++i){
            ll c=a[i].a-a[i-1].a;
            ans=ans*pre[0][c&65535]*pre[1][c>>16&65535]*pre[2][c>>32&65535]*pre[3][c>>48&65535];
            if(i==m+1)continue;
            if(a[i].v==1)for(int j=0;j<4;++j)ans.a[j]=0;
            else for(int j=4;j<8;++j)ans.a[j]=0;
        }
        for(int i=0;i<8;++i)
            if((i&1)!=(((n-1)/2)&1))
                res=(res+ans.a[i])%P;
        res=res*qpow(2,m)%P;
        printf("%lld\n",res);
    }
    return 0;
}
```
