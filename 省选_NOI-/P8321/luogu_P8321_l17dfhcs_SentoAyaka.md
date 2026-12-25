来一种不需要与外星人沟通的做法。

可以无脑先写出一个 $O(n^4)$ 的 dp，设 $f_{i,j,k,l}$ 表示考虑到 $A$ 的第 $i$ 位，有 $j$ 个钦定为 $\min$ 且未填，$B$ 中同理。转移就考虑是作为 $\min$ 还是匹配之前的 $\min$。

发现 $i,k$ 的转移顺序必须从小到大还能满足匹配关系，于是可以把 $A,B$ 合并成一个序列，再设 $f_{i,j,k}$ 表示到新序列的第 $i$ 位， $A$ 中有 $j$ 个为 $\min$ 且未填，$B$ 中有 $k$ 个为 $\min$ 且未填。$A$ 转移如下，$B$ 同理：

$$f_{i,j+1,k}\leftarrow f_{i-1,j,k}\times A_i$$

$$f_{i,j,k-1}\leftarrow f_{i-1,j,k}\times k$$

这是一个 $O(n^3)$ 的，还得优化。

假设我们到新序列的 $i$，之前总共有 $x$ 个 $A$，$y$ 个 $B$。如果有 $j$ 个 $\min$ 未填，那么有 $x-j$ 个 $A$ 取 $\max$ 或 $\min$ 已填，这也代表着有 $x-j$ 个 $B$ 取 $\max$ 或 $\min$ 已填，因为 $A,B$ 是两两匹配的，于是 $k=y-(x-j)$。

所以我们只需要记录 $f_{i,j}$ 即可，$k$ 可以计算得到。复杂度 $O(n^2)$。

```cpp
#include<bits/stdc++.h>
#define db double
#define int ll
#define ll long long
#define ull unsigned long long
#define pb emplace_back
#define MP make_pair
#define pii pair<int, int>
#define vec vector<int>
#define fi first
#define se second
#define ls k<<1
#define rs k<<1|1
#define CLK (double)clock()/(double)CLOCKS_PER_SEC
using namespace std;
mt19937 rnd(time(0));
inline int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
inline void write(int x){
    if(x<0){putchar('-');x=-x;}
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
const int N=5005,mod=998244353;
int n,m,f[2*N][N];pii a[N*2];
void add(int &x,int y){(x+=y)%=mod;}
int Qpow(int b,int p){
    int res=1ll;
    while(p){
        if(p&1)(res*=b)%=mod;
        (b*=b)%=mod;p>>=1;
    }
    return res;
}
void MAIN(){
    n=read(),m=0;
    for(int i=1;i<=n;i++)a[++m]=MP(read(),0);
    for(int i=1;i<=n;i++)a[++m]=MP(read(),1);
    sort(a+1,a+1+m);
    f[0][0]=1;
    for(int i=1,A=0,B=0;i<=m;i++){
        for(int j=0;j<=A;j++){
            int k=B-(A-j);
            if(a[i].se){
                add(f[i][j],f[i-1][j]*a[i].fi%mod);
                if(j)add(f[i][j-1],f[i-1][j]*j%mod);
            }
            else {
                add(f[i][j+1],f[i-1][j]*a[i].fi%mod);
                if(k)add(f[i][j],f[i-1][j]*k%mod);
            }
        }
        if(a[i].se)B++;else A++;
    }
    int inv=1;for(int i=1;i<=n;i++)inv=inv*i%mod;
    cout<<f[m][0]*Qpow(inv,mod-2)%mod;
}
signed main(){
    // freopen("read.in","r",stdin);
//	freopen("write.out","w",stdout);
    int T=1;while(T--)MAIN();
//  printf("\nTIME:%lf\n",(double)clock()/CLOCKS_PER_SEC);
    return 0;
}
```
