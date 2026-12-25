## 前言

不好玩。

## Solution

注意到 $r\times c\le 400$，显然有 $\min(r, c)\le 20$。

接下来我们认为 $r\ge c$。

因为 $c$ 这一维巨小，所以考虑状压成 $2^c$ 位，在 $r$ 的一维上转移。

但是直接暴力转移需要枚举所有可能的位掩码，这样一次转移是 $O(2^{2c})$ 的了。严肃爆炸。

但是注意到一件事情，当 $s$ 和 $t$ 分别合法的时候，我们能从 $s$ 转移到 $t$ 当且仅当 $s$ 是 $t$ 的补集的子集。

注意到这个东西可以用 SOSDP 优化，一次转移就变成 $O(c2^c)$ 了。

然后很不幸地发现空间会爆炸，所以滚一下就过了。

时间复杂度 $O(rc2^{\min(r, c)})$。

## Code

:::success[代码]
```
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

static const unsigned long long mod=998244353;
struct modint{
    // ...
};

int n,m;
int a[410][30];

struct node{
    int v;
    modint cnt;

    node(int _v=-inf,modint _cnt=0):v(_v),cnt(_cnt){}
    friend node operator+(const node x,const node y){
        node ans(max(x.v,y.v),0);
        if(ans.v==x.v&&x.v>=0) ans.cnt+=x.cnt;
        if(ans.v==y.v&&y.v>=0) ans.cnt+=y.cnt;
        return ans;
    }
    node &operator+=(const node other){return *this=*this+other;}
}f[1048576],g[1048576];

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n>>m;
    
    int sum=0;
    vector<vector<int> > t(n+1,vector<int>(m+1,0));
    for(int i=1;i<=n;i++) for(int j=1;j<=m;j++){
        char c;cin>>c;
        t[i][j]=c-'0',sum+=(c=='2');
    }

    if(n<m){
        for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) a[j][i]=t[i][j];
        swap(n,m);
    }else for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) a[i][j]=t[i][j];

    // m <= 20 
    f[0]={0,1};
    for(int b=0;b<(1<<m);b++) f[b]={0,1};
    for(int i=1;i<=n;i++){
        for(int b=0;b<(1<<m);b++){
            g[b]={-inf,0};

            bool ilg=false;
            for(int j=1;j<=m&&!ilg;j++) if((a[i][j]==0&&(b>>(j-1)&1))||(a[i][j]==2&&(~b>>(j-1)&1))) ilg=true;
            for(int j=1;j+1<=m&&!ilg;j++) if((b>>(j-1)&1)&&(b>>j&1)) ilg=true;
            if(ilg) continue;

            int r_b=0;
            for(int j=1;j<=m;j++) if(~b>>(j-1)&1) r_b|=(1<<(j-1));
            
            auto [val,cnt]=f[r_b];
            val+=__builtin_popcount(b);
            g[b]=node(val,cnt);

            // cout<<b<<": "<<g[b].v<<" "<<g[b].cnt<<"\n";
        }
        // cout<<"\n";
        for(int id=0;id<m;id++) for(int b=0;b<(1<<m);b++) if(~b>>id&1) g[b|(1<<id)]+=g[b];
        swap(f,g);
    }

    node ans=f[(1<<m)-1];
    cout<<ans.v-sum<<" "<<ans.cnt<<"\n";

    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
