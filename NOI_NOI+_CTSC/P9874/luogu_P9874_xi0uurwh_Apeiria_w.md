从题目给的条件可以得到以下信息：

- 每种字符的出现次数的上下界：对于一种字符，它在一条信息中一定是前面一段横杠，后面一段 X，中间可能有一些 O，否则无解。那么它的出现次数的下界就是横杠的数量加上 O 的数量，如果存在 X 的话上界也是这个数。
- 每个位置不能填/必须填某个字符。

设字符 $c$ 的出现次数上下界分别为 $r_c$ 和 $l_c$，那么 $\sum l_i > k$ 或 $l_c>r_c$ 则无解。然后考虑 dp，设 $f_{S}$ 目前填的字符构成的可重集为 $S$ 的方案数。

这个集合 $S$ 是可以用一个长度为 $k$ 的二进制数 $s$ 表示的，将 $s$ 二进制下按位分成 $27$ 组，长度分别为 $l_A \dots l_{Z}$ 和 $k-\sum l_i$。对于 $i \le 26$，第 $i$ 组的 $1$ 的个数表示填了多少个第 $i$ 个字符。然后还要考虑填的个数超过 $l_i$ 的情况，把这些字符丢到第 $27$ 组里表示就行。

时间复杂度为 $O(|\sum|2^k)$。

```cpp
#include <set>
#include <map>
#include <queue>
#include <ctime>
#include <cstdio>
#include <vector>
#include <cassert>
#include <cstring>
#include <algorithm>
#define fi first
#define se second
#define ep emplace
#define MISAKA main
#define ll long long
#define eb emplace_back
#define pii pair<int,int>
#define rg(x) x.begin(),x.end()
#define pc(x) __builtin_popcount(x)
#define mems(a,x) memset(a,x,sizeof(a))
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define _rep(i,a,b) for(int i=(a);i>=(b);--i)
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define FIO(FILE) freopen(FILE".in","r",stdin),freopen(FILE".out","w",stdout)
using namespace std;
bool __st;
inline int read(){
    char c=getchar();int f=1,x=0;
    for(;c<48||c>57;c=getchar())if(c=='-') f=-1;
    for(;47<c&&c<58;c=getchar()) x=(x<<3)+(x<<1)+(c^48);
    return x*f;
}
const int N=21,mod=1e9+7;
int f[1<<N],n,k,L[30],R[30],p[N],vis[N][30],sum[30];
char s[N],t[N];vector<int> vt;
int lowbit(int x){return x&-x;}
int get(int s,int c){
    return s|(lowbit(~(s>>sum[c]))<<sum[c]);
}
void add(int &x,int y){((x+=y)>=mod)&&(x-=mod);}
bool ck(int s,int c){
    int p=c==26?k-sum[c]:L[c],k=(s>>sum[c])&((1<<p)-1);
    return k!=(1<<p)-1;
}
void work(int s,int i){
    if(ck(s,i)) add(f[get(s,i)],f[s]);
    else if(R[i]==1270&&sum[26]!=k&&ck(s,26)) add(f[get(s,26)],f[s]);
}
void misaka(){
    n=read(),k=read();
    rep(i,0,25) R[i]=1270;
    rep(i,1,k) p[i]=-1;
    rep(__,1,n){
        scanf("%s%s",s+1,t+1);
        rep(c,0,25){
            int cnt=0,flag=0;
            rep(i,1,k)if(s[i]-'A'==c){
                if(t[i]=='O'){
                    if(vis[i][c]) puts("0"),exit(0);
                    rep(j,0,25)if(j^c) vis[i][j]=1;
                    p[i]=c,cnt++;
                }
                if(t[i]=='-'){
                    if(flag||p[i]==c) puts("0"),exit(0);
                    vis[i][c]=1,cnt++;
                }
                if(t[i]=='x'){
                    if(p[i]==c) puts("0"),exit(0);
                    flag=1,vis[i][c]=1;
                }
            }
            L[c]=max(L[c],cnt);
            if(flag) R[c]=min(R[c],cnt);
        }
    }
    rep(c,0,25)if(L[c]>R[c]) puts("0"),exit(0);
    rep(i,1,k)if((~p[i])&&vis[i][p[i]]) puts("0"),exit(0);
    f[0]=1;
    rep(i,1,26) sum[i]=sum[i-1]+L[i-1];
    if(sum[26]>k) puts("0"),exit(0);
    rep(s,0,(1<<k)-2)if(f[s]){
        int x=pc(s)+1;
        if(~p[x]) work(s,p[x]);
        else rep(i,0,25)if(!vis[x][i]) work(s,i);
    }
    printf("%d",f[(1<<k)-1]);
}
bool __ed;
signed MISAKA(){
    #ifdef LOCAL_MSK
    atexit([](){
    debug("\n%.3lfs  ",(double)clock()/CLOCKS_PER_SEC);
    debug("%.3lfMB\n",abs(&__st-&__ed)/1024./1024);});
    #endif
    
    int T=1;
    while(T--) misaka();
    return 0;
}
```
