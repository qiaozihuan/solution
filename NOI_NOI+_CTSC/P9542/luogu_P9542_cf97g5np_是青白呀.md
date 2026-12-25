首先由于棋子是可以重合的，所有我们希望他们尽量聚集在最大边权的边两端。根据部分分提示，依次考虑下面几种情况。

- 环。
  - 是奇环时，每个棋子都可以独立地走到任意位置去，答案为黑点数乘白点数，再乘最大边权。
  - 是偶环时，两两棋子之间的距离奇偶性不变。所以对环进行黑白染色，有任意点对同异色情况始终不变。在该限制下，所有棋子是可以任意移动的。于是答案为白点上黑子树乘黑点上白子数，加上白点上白子数乘黑点上黑子数，最后乘最大边权。这提示我们可以对原图尝试进行黑白染色。
  
- 树。树是二分图，所以理论上界只能达到偶环情况下的答案。同样考虑将棋子尽可能合并到一起。
  - 对于有三度点的树，考虑依次操作三个方向的叶子。由于每个方向的棋子都是向中心（三度点处）走两步，再退一步，最终可以合并的棋子一定会在三度点处合并。因此可以取到偶环的答案。
  - 对于一条链，显然不完全能合并成希望的样子。此时，一个合法的状态需要满足的条件是任意点之间距离不增，且奇偶性不变。考虑设 $dp_{i,l,r}$ 表示在第 $i$ 个位置放置编号在 $[l,r]$ 之间的棋子的最大值，每次转移枚举下一组棋子的放置位置 $j$。一个合法的转移需要满足如下几个要求：
     - 区间 $[l,r]$ 内的棋子可以被放到一起。这个过程中距离显然不增，因此只需要满足区间 $[l,r]$ 内的所有点原距离均为偶数即可。
     
     - $[l,r]$ 与之前所有点的距离都不减。由于距离不减是可以结合的，这里实际上只需要 $l$ 和 $l-1$ 的距离不减即可。
     
     - $[l,r]$ 与之前所有点的距离奇偶性都不变。奇偶性不变的性质也是可以结合的，因此只需要$l$ 和 $l-1$ 的距离奇偶性不变即可。
  
     在此限制下，你发现可行的 $j$ 需要满足 $j-i\leq pos_l-pos_{l-1}$，因此 $O(n^2)$ 个二元组 $(i,l)$ 对应的可行转移点 $j$ 共有 $O(n^2)$ 个，再加上另外两维的枚举复杂度，总转移复杂度可以做到 $O(n^4)$。这里跑得很快。
  
- 图。有了前面的经验，我们可以直接考虑分是否是二分图讨论。
  - 是二分图，则它一定存在一个含三度点的生成树，因此其答案与偶环（含三度点的树）一致。
  - 不是二分图，则可以先在三度点生成树上将所有点合并成偶环的状态，再借用奇环将所有黑点并起来、所有白点并起来，故最终答案与奇环一致，为黑点数乘白点数，再乘全局最大边权。

故对原图进行二分图染色，先特判链的情况跑 dp，然后根据是否是二分图来计算答案即可。复杂度瓶颈在链的部分。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
#define int long long
#define qingbai 666
using namespace std;
typedef long long ll;
const int N=105,M=6,S=(1<<15)+5,inf=(ll)1e18+7,mo=1e9+7;
const double eps=1e-8;
void read(int &p){
	int x=0,w=1;
	char ch=0;
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n,m,k;
pii c[N];
vector<pii>e[N];
int vis[N],dfn[N],cnt[2][2],sit[N],cntp,stp=1,deg[N],nw[N],cntc[N][N][2];
bool bin=1;
int maxv=0;
void dfs(int x){
    dfn[x]=++cntp,nw[cntp]=x;
    for(auto j:e[x]){
        if(vis[j.fir]>=0){
            if(vis[j.fir]==vis[x])bin=0;
            continue;
        }
        vis[j.fir]=vis[x]^1;
        dfs(j.fir);
    }
}
bool cmpp(pii x,pii y){
    return dfn[x.fir]<dfn[y.fir];
}
bool leg[N][N];
int dp[N][N][N];
void solve1(){//link
    sort(c+1,c+k+1,cmpp);
    rep(i,1,k){
        leg[i][i]=1;
        rep(j,i+1,k){
            if((dfn[c[j].fir]-dfn[c[j-1].fir])&1)break;
            else leg[i][j]=1;
        }
    }
    rep(i,1,k){
        rep(j,i,k){
            cntc[i][j][0]=cntc[i][j-1][0],cntc[i][j][1]=cntc[i][j-1][1];
            if(sit[c[j].fir]>=0)cntc[i][j][sit[c[j].fir]]++;
        }
    }
    rep(i,0,n){
        rep(j,0,k){
            rep(l,0,k)
                dp[i][j][l]=-inf;
        }
    }
    dp[0][0][0]=0;
    int ans=0;
    rep(i,1,n){
        rep(l,1,k){
            int dis=abs(dfn[c[l].fir]-dfn[c[l-1].fir]);
            rep(r,l,k){
                if(!leg[l][r])break;
                if(l==1)dp[i][l][r]=max(dp[i][l][r],0ll);
                int nwv=0;
                for(auto j:e[nw[i]])
                    if(j.fir==nw[i-1])nwv=j.sec;
                rep(x,0,l-1){
                    if(dp[i-1][x][l-1]<0)continue;
                    if(!((dfn[c[l].fir]-dfn[c[l-1].fir])&1))break;
                    dp[i][l][r]=max(dp[i][l][r],dp[i-1][x][l-1]+(cntc[x][l-1][0]*cntc[l][r][1]+cntc[x][l-1][1]*cntc[l][r][0])*nwv);
                }
                repp(j,i-1,1){
                    if(i-j>dis)break;
                    if(((dfn[c[l].fir]-dfn[c[l-1].fir])&1)^((i-j)&1))continue;
                    rep(x,0,l-1)
                        dp[i][l][r]=max(dp[i][l][r],dp[j][x][l-1]);
                }
                if(r==k)ans=max(ans,dp[i][l][r]);
            }
        }
    }
    printf("%lld\n",ans);
}
void solve2(){//not link
    rep(i,1,n)
        if(sit[i]>=0)cnt[vis[i]][sit[i]]++;
    if(bin)printf("%lld\n",maxv*(cnt[1][0]*cnt[0][1]+cnt[0][0]*cnt[1][1]));
    else printf("%lld\n",maxv*(cnt[0][0]+cnt[1][0])*(cnt[1][1]+cnt[0][1]));
}
signed main(){
    read(n),read(m),read(k);
    rep(i,1,n)
        sit[i]=-1;
    rep(i,1,k)
        read(c[i].fir),read(c[i].sec),sit[c[i].fir]=c[i].sec;
    int maxdeg=0;
    rep(i,1,m){
        int x,y,w;
        read(x),read(y),read(w);
        e[x].push_back(mp(y,w)),e[y].push_back(mp(x,w));
        deg[x]++,deg[y]++;
        maxdeg=max({maxdeg,deg[x],deg[y]}),maxv=max(maxv,w);
    }
    rep(i,1,n)
        vis[i]=-1;
    rep(i,1,n)
        if(deg[i]<deg[stp])stp=i;
    vis[stp]=1,dfs(stp);
    if(m==n-1&&maxdeg==2)solve1();
    else solve2();
    return 0;
}
```
