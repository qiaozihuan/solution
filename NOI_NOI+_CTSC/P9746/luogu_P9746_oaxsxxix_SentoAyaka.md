先考虑一个 $O(n^6)$ 的方法：设 $f_{l,r}$ 表示 $[l,r]$ 是否能合成一个点，转移考虑枚举 $[l,a],[b,c],[d,r]$ 满足三个区间均合法且异或和为 $0$。

考虑优化，设 $f1_{l,r,x,0/1}$ 表示在 $[l,r]$ 区间内，是否存在合法的 $[l,a]$ 或 $[l,a],[b,c]$ 使其异或和为 $x$。通过中间变量 $f1$ 可以优化至 $O(n^3a)$。

接着优化，发现对于 $f1_{l,r,x,1}$ 我们只用记录在确定 $l,x$ 下的最小 $r$ 即可，于是设 $h_{l,x,0/1}$ 表示从 $l$ 开始，合法的   $[l,a]$  或 $[l,a],[b,c]$ 使其异或和为 $x$ 中最小的 $a$ 或 $c$。考虑怎么通过 $h_{l,x,0}$ 转移到 $h_{l,x,1}$。

我们再设中间变量 $g_{l,x}$ 表示左端点 $\ge l$ 中且区间异或后为 $x$ 的最小端点，可以通过 $g_{h_{l,a,0}+1,b}$ 转移到 $h_{l,a\oplus b,1}$。

思考一下我们的转移，对于 $g$ 的转移依赖于后面的 $l$，于是从后往前枚举 $l$，继承之前的 $g$，判断新的 $f_{l,r}$ 并依此更新 $h_{l,x,0},g_{l,x},h_{l,x,1}$。复杂度 $O(n^3)$。

没有卡常就过了。

```cpp
#include<bits/stdc++.h>
#define db double
// #define int ll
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
const int N=505,M=515,inf=1e9;
int n,lim=512,a[N],f[N][N],h[2][N][M],g[N][M];
int pos[N],pf[N][N],ph[N][M];pii pg[N][M];
inline bool chkmin(int &x,int y){if(x>y)return x=y,1;else return 0;}
inline int calc(int l,int r){return a[r]^a[l-1];}
inline void upd(int l,int r){
    int a=calc(l,r);
    if(chkmin(g[l][a],r))pg[l][a]=MP(l,r);
    if(chkmin(h[0][l][a],r)){
        if(r==n)return ;
        for(int b=0;b<lim;b++){
            if(chkmin(h[1][l][a^b],g[h[0][l][a]+1][b]))
                ph[l][a^b]=h[0][l][a];
        }
    }
}
inline void clear(){
    for(int i=1;i<=n;i++)pos[i]=i;
    for(int i=1;i<=n;i++)for(int j=i;j<=n;j++)f[i][j]=0;
    for(int i=1;i<=n;i++)for(int a=0;a<lim;a++)g[i][a]=h[0][i][a]=h[1][i][a]=n+1;
}
vector<array<int,3>>ans;
inline void print(int l,int r){
    if(l==r)return ;
    int d=pf[l][r],C=calc(d,r);
    int a=ph[l][C],A=calc(l,a);pii t=pg[a+1][C^A];
    int b=t.fi,c=t.se;
    print(l,a),print(b,c),print(d,r);
    ans.push_back({pos[l],pos[b],pos[d]});
    int del=b-a+d-c;
    for(int i=r+1;i<=n;i++)pos[i]-=del;
}
void MAIN(){
    n=read();clear();
    for(int i=1;i<=n;i++)a[i]=read()^a[i-1],f[i][i]=1;
    for(int l=n;l>=1;l--){
        if(l<n)for(int a=0;a<lim;a++)g[l][a]=g[l+1][a],pg[l][a]=pg[l+1][a];
        upd(l,l);
        for(int r=l+2;r<=n;r++){
            for(int i=l+2;i<=r;i++)if(f[i][r]){
                int a=calc(i,r);
                if(h[1][l][a]<i){f[l][r]=1,pf[l][r]=i,upd(l,r);break;}
            }
        }
    }
    if(f[1][n]){
        puts("Huoyu");print(1,n);
        cout<<ans.size()<<"\n";
        for(auto i:ans)cout<<i[0]<<' '<<i[1]<<' '<<i[2]<<"\n";
        ans.clear();
    }
    else puts("Shuiniao");
}
signed main(){
//    freopen("read.in","r",stdin);
//	freopen("write.out","w",stdout);
    int T=read();while(T--)MAIN();
//  printf("\nTIME:%lf\n",(double)clock()/CLOCKS_PER_SEC);
    return 0;
}

```
