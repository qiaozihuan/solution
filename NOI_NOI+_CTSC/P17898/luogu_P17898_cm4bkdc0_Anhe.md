完蛋题。假设循环一次能使用矩阵乘法转移，那么可以使用经典 trick 预处理出转移矩阵的 $2$ 的整数次幂的次幂，然后每次询问处理一个向量乘对数个矩阵。又发现 $998244353$ 是 ntt 模数，存在原根 $3$，使用经典 trick 把所有数转成模意义 $3^x$ 的形式，这样使用加乘矩乘并对 $mod-1$ 取模即可。

但是这样做我们还需要求解 $O(qn)$ 次离散对数，直接做朴素 BSGS 可能卡不过，但注意到 BSGS 是一个根号平衡算法，所以调大块长即可。

然后因为 $0$ 没有离散对数，所以特殊处理一下 $0$。具体来说再记一个矩阵记录每个位置是否为 $0$。

```cpp
#include<bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/hash_policy.hpp>
using namespace std;
using ull=unsigned long long;
#define int long long
#define pii pair<int,int>
#define fi first
#define se second
//using namespace __gnu_pbds;

int read(){
    int s=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        s=s*10+c-'0';
        c=getchar();
    }
    return s*f;
}

const int N=205;
const int mod=998244353;
const int B=1e6;

int n,m,q;

struct Mat{
    int a[N][N],b[N][N];
    Mat operator*(const Mat& x)const{
        Mat res;memset(res.a,0,sizeof(res.a));
        memset(res.b,0,sizeof(res.b)); 
        for(int i=1;i<=n;i++)
            for(int j=1;j<=n;j++)
                for(int k=1;k<=n;k++)
                    if(b[i][k]&&x.b[k][j]){
                        res.a[i][j]=(res.a[i][j]+a[i][k]*x.a[k][j])%(mod-1);
                        res.b[i][j]=1;
                    }
        return res;
    }
};

int qpow(int a,int b){
    int res=1;
    while(b){
        if(b&1)res=res*a%mod;
        a=a*a%mod;
        b>>=1;
    }
    return res;
}

Mat f[20];

__gnu_pbds::gp_hash_table<int,int> mp;
int invr;
void init(){
    int cnt=q*n;
    mp.clear();
    int cur=1;
    for(int j=0;j<B;j++){
        mp[cur]=j;
        cur=cur*3%mod;
    }
    invr=qpow(3,mod-1-B);
}

int solve(int val){
    for(int i=0;i<=(mod-2)/B;i++){
        auto it=mp.find(val);
        if(it!=mp.end()){
            int j=it->second;
            int x=i*B+j;
            if(x<mod-2)return x;
        }
        val=val*invr%mod;
    }
    return -1;
}
int e[N],b[N],ne[N],nb[N];

signed main(){
    n=read(),m=read(),q=read();
    int tmp=qpow(3,B);
    Mat A;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            A.a[i][j]=0;
            A.b[i][j]=0;
        }
        A.a[i][i]=1;
        A.b[i][i]=1;
    }
    for(int i=1;i<=m;i++){
        int x=read(),u=read(),v=read();
        for(int j=1;j<=n;j++){
            int nv=A.a[u][j]+A.a[v][j];
            if(nv>=mod-1)nv-=mod-1;
            int np=A.b[u][j]|A.b[v][j];
            A.a[x][j]=nv;
            A.b[x][j]=np;
        }
    }
    f[0]=A;
    for(int i=1;i<20;i++)
        f[i]=f[i-1]*f[i-1];
    init();

    while(q--){
        int k=read();
        for(int i=1;i<=n;i++){
            int x=read();
            if(x==0)b[i]=1,e[i]=0;
            else b[i]=0,e[i]=solve(x);
        }
        for(int s=0;s<20;s++){
            if(!((k>>s)&1))continue;
            for(int i=1;i<=n;i++)ne[i]=nb[i]=0;
            for(int i=1;i<=n;i++)
                for(int j=1;j<=n;j++){
                    ne[i]=(ne[i]+f[s].a[i][j]*e[j])%(mod-1);
                    if(f[s].b[i][j]&&b[j])nb[i]=1;
                }
            for(int i=1;i<=n;i++)e[i]=ne[i],b[i]=nb[i];
        }
        for(int i=1;i<=n;i++){
            int ans=b[i]?0:qpow(3,e[i]);
            printf("%lld ",ans);
        }puts("");
    }

    return 0;
}
```
