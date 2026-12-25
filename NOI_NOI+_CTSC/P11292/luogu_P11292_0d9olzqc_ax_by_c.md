复杂度里明明有 $O(n^3l)$ 为什么要开这么大，写了正解不卡常只有 92 分还以为自己是暴力。

贡献为选择两条同色 $l$ 个点路径的方案数，拆到每一对路径 $(A,B)$ 上贡献 $k^{n-|A\cup B|+1}$ 次。

$$k^{n-|A\cup B|+1}=k^{n-2l+1}\times k^{|A\cap B|}$$

钦定子集。

$$k^{|A\cap B|}=\sum_{S\in A\cap B}(k-1)^{|S|}$$

设 $f_{u,x,y}$ 表示 $u\in A\cap B$ 且 $A,B$ 在走到 $u$ 及之前分别有 $x,y$ 个点的方案数。

转移枚举下一个点 $v$ 以及 $A,B$ 各走了 $\Delta x,\Delta y$ 个点。

$O(n^3l)$ 预处理 $g_{x,y,z}$ 表示起点为 $x$ 终点为 $y$ 共有 $z$ 个点的路径数。

$$f_{u,x,y}\times g_{u,v,\Delta x}\times g_{u,v,\Delta y}\rightarrow f_{v,x+\Delta x,y+\Delta x}$$

$\Delta x,\Delta y$ 不会同时用到，分步转移。

$$f_{u,x,y}\rightarrow F_{u,v,x',y}\rightarrow f_{v,x',y'}$$

时间复杂度 $O(n^2l^3+n^3l)$，注意将 $F$ 压掉以及计算 $S=\varnothing$ 时的贡献。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
#define fir first
#define sec second
using namespace std;
typedef pair<int,int> pii;
constexpr int mod=998244353,N=305,L=25;
void inc(int &x,int y){x+=y,x-=x>=mod?mod:0;}
int ksm(int a,int b,int p){
    if(b<0)return ksm(ksm(a,-b,p),p-2,p);
    a%=p;int r=1;while(b){if(b&1)r=r*1ll*a%p;a=a*1ll*a%p,b>>=1;}return r%p;
}
int csid,n,l,k,m;vector<pii>g[N];
int in[N];queue<int>que;int id[N],idx;
int pth[L][N][N],sp[N][L],tp[N][L];
int f[N][L][L],ff[L][L];
int main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>csid>>n>>k>>l>>m;
    rep(i,1,m){int u,v,w;cin>>u>>v>>w;g[u].pb({v,w}),in[v]++;}
    rep(i,1,n)if(!in[i])que.push(i);while(!que.empty()){
        int u=que.front();que.pop(),id[++idx]=u;
        for(auto e:g[u])if(!--in[e.fir])que.push(e.fir);
    }
    rep(s,1,n){
        pth[1][s][s]=1;rep(_,1,n){
            int u=id[_];rep(i,1,l)if(pth[i][s][u])
            for(auto e:g[u])inc(pth[i+1][s][e.fir],pth[i][s][u]*1ll*e.sec%mod);
        }
        rep(t,1,n)rep(i,1,l)inc(sp[s][i],pth[i][s][t]),inc(tp[t][i],pth[i][s][t]);
    }
    rep(s,1,n)rep(x,1,l)rep(y,1,l)inc(f[s][x][y],tp[s][x]*1ll*tp[s][y]%mod*(k-1)%mod);
    rep(_,1,n){
        int x=id[_];rep(__,_+1,n){
            int y=id[__];rep(p,1,l)rep(q,1,l)ff[p][q]=0;
            rep(z,2,l)if(pth[z][x][y]){
                const int t=pth[z][x][y];
                rep(p,1,l-z+1)rep(q,1,l)if(f[x][p][q])
                inc(ff[p+z-1][q],f[x][p][q]*1ll*t%mod);
            }
            rep(z,2,l)if(pth[z][x][y]){
                const int t=pth[z][x][y]*1ll*(k-1)%mod;
                rep(p,1,l)rep(q,1,l-z+1)if(ff[p][q])
                inc(f[y][p][q+z-1],ff[p][q]*1ll*t%mod);
            }
        }
    }
    int ans=0;rep(s,1,n)inc(ans,sp[s][l]);ans=ans*1ll*ans%mod;
    rep(t,1,n)rep(x,1,l)rep(y,1,l)inc(ans,f[t][x][y]*1ll*sp[t][l-x+1]%mod*sp[t][l-y+1]%mod);
    ans=ans*1ll*ksm(k,n-l*2+1,mod)%mod,cout<<ans<<'\n';
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static B.cpp -o %;size %;time ./% < B.in > B.out
*/
```
