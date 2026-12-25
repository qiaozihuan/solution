优雅的暴力。

从 [uoj772](https://uoj.ac/problem/772) 得知，如果 $s_i$ **互不相同**，设询问串为 $t_i$，那么 $\sum_{i=1}^n\sum_{j=1}^m [s_i  \subseteq t_j]=O(L^{\frac 43})$。

证明：令 $B=L^{\frac 13}$，如果 $|s_i|<B$，这样的 $s_i$ 造成的贡献至多为 $LB$。可以看作把所有询问串拼成一个长为 $L$ 的大串 $T$，$T$ 的每个长度不超过 $B$ 的子串至多对应一个 $s_i$。如果 $|s_i|\ge B$，那么 $[s_i\subseteq t_j]$ 就要求 $|t_j|\ge B$，这样的 $(i,j)$ 至多有 $\frac{L^2}{B^2}$ 种。

那么查询的时候直接在 ACAM 上跳树边找出所有出现过的 $s_i$，注意跳的时候经过重复点时直接结束，然后按照拓扑序求出它的出现次数，最后对 $cnt_i\times v_i$ 调用一遍 nth_element。

但是 $s_i$ 可重就不能这样做了。这样的话可以在 ACAM 上每个状态用 vector 存对应的 $v_i$，然后从小到大排序。查询的时候外层二分值域，内层再二分统计排名，就做到了 $O(L^{\frac 43}\log n\log v)$。而且数据并没有针对，所以跑得很快。

多个有序序列的 kth 可以做到单 log，如果想的话复杂度能去掉一个 $\log v$。

::::info[code]
```cpp
#include<set>
#include<map>
#include<queue>
#include<ctime>
#include<cstdio>
#include<vector>
#include<random>
#include<cassert>
#include<cstring>
#include<algorithm>
#define fi first
#define se second
#define ep emplace
#define ll long long
#define eb emplace_back
#define pii pair<int,int>
#define rg(x) x.begin(),x.end()
#define pc(x) __builtin_popcount(x)
#define rep(i,a,b) for(int i=a;i<=(b);++i)
#define per(i,a,b) for(int i=a;i>=(b);--i)
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define FIO(FILE) freopen(FILE".in","r",stdin),freopen(FILE".out","w",stdout)
using namespace std;
bool __st;
inline int read(){
    char c=getchar();int f=1,x=0;
    while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
    while(c>='0'&&c<='9'){x=(x<<3)+(x<<1)+(c^48);c=getchar();}
    return x*f;
}
const int N=5e5+10,mod=998244353;
int n,m,ch[N][4],fa[N],g[N],idx,q[N],h,t,c[N],tg[N],d[N],st[N],a[N];
vector<int> vt[N];
char s[N];
void misaka(int _ID){
    n=read(),m=read();
    rep(i,1,n){
        scanf("%s",s+1);
        int m=strlen(s+1),p=0;
        rep(j,1,m){
            int &v=ch[p][s[j]-'a'];
            if(!v) v=++idx;
            p=v;
        }
        vt[p].eb(read());
    }
    rep(i,1,idx) sort(rg(vt[i]));
    h=1,t=0;
    for(int v:ch[0])if(v) q[++t]=v,g[v]=vt[v].size()?v:0;
    while(t>=h){
        int u=q[h++];
        rep(i,0,3){
            int f=fa[u],&v=ch[u][i];
            if(!v) v=ch[f][i];
            else fa[v]=ch[f][i],g[v]=vt[v].size()?v:g[fa[v]],q[++t]=v;
        }
    }
    rep(_,1,m){
        scanf("%s",s+1);
        int m=strlen(s+1),p=0,top=0,ln=0;
        h=1,t=0;
        rep(i,1,m){
            p=ch[p][s[i]-'a'];
            if(g[p]) c[g[p]]++;
            for(int x=g[p];x;x=g[fa[x]]){
                if(tg[x]) break;
                tg[x]=1,d[g[fa[x]]]++,st[++top]=x;
            }
        }
        rep(i,1,top){
            int x=st[i];
            if(!d[x]) q[++t]=x;
        }
        int sum=0;
        while(t>=h){
            int x=q[h++],y=g[fa[x]];
            a[++ln]=x,sum+=vt[x].size();
            if(y){
                c[y]+=c[x];
                if(!--d[y]) q[++t]=y;
            }
        }
        int k=sum-read()+1;
        if(k<=0) puts("0");
        else{
            int l=0,r=5e8;
            while(r>=l){
                int m=l+r>>1,cnt=0;
                rep(i,1,ln){
                    auto &V=vt[a[i]];
                    cnt+=upper_bound(rg(V),m/c[a[i]])-V.begin();
                }
                if(cnt<k) l=m+1;
                else r=m-1;
            }
            printf("%d\n",l);
        }
        rep(i,1,ln) tg[a[i]]=c[a[i]]=0;
    }
}
bool __ed;
signed main(){
    #ifdef LOCAL_MSK
    atexit([](){
    debug("\n%.3lfs  ",(double)clock()/CLOCKS_PER_SEC);
    debug("%.3lfMB\n",abs(&__st-&__ed)/1024./1024);});
    #endif
    
    int T=1;
    rep(i,1,T) misaka(i);
    return 0;
}

```
::::
