前缀和转化，单个串直接在子序列自动机上 dp 一下高度。

两个串拼接即从第一个串上走到一条没有的出边，再从第二个串上继续走。

正反 dp 一下统计跨越高度和出边，其中反的 dp 应当是转置。

再加上第一个串内部的答案即可，时间复杂度 $O(nl^2+n^2l)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
constexpr int N=605,mod=1e9+7;
void inc(int &x,int y){x+=y,x-=x>=mod?mod:0;}
int n,m[N];char a[N][N];
int nxt[N][2],f[N][N];
int h[N],p[N][N][2],q[N][N][2];
int main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>n;rep(i,1,n){
        cin>>(a[i]+1),m[i]=strlen(a[i]+1);
        rep(k,0,1)nxt[m[i]][k]=0;per(j,m[i]-1,0){
            rep(k,0,1)nxt[j][k]=nxt[j+1][k];
            nxt[j][a[i][j+1]=='L']=j+1;
        }
        rep(j,0,m[i]+1)rep(k,0,m[i]+1)f[j][k]=0;f[0][0]=1;
        rep(j,0,m[i])rep(_,0,1){
            int v=nxt[j][_],w=_?1:-1;
            if(v)rep(k,max(0,-w),m[i])inc(f[v][k+w],f[j][k]);
            else rep(k,0,m[i])inc(p[i][k][_],f[j][k]);
        }
        rep(j,1,m[i])inc(h[i],f[j][0]);
        rep(j,0,m[i]+1)rep(k,0,m[i]+1)f[j][k]=0;
        per(j,m[i],1){
            int w=a[i][j]=='L'?-1:1;if(w>=0)inc(f[j][w],1);
            rep(_,0,1)if(nxt[j][_]){
                int v=nxt[j][_];
                rep(k,max(0,-w),m[i])inc(f[j][k+w],f[v][k]);
            }
        }
        rep(_,0,1)rep(k,0,m[i])inc(q[i][k][_],f[nxt[0][_]][k]);
    }
    rep(i,1,n)rep(j,1,n){
        int res=h[i];
        rep(k,0,min(m[i],m[j]))rep(_,0,1)inc(res,1ll*p[i][k][_]*q[j][k][_]%mod);
        cout<<res<<" \n"[j==n];
    }
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o %;size %;time ./% < A.in > A.out
*/
```
