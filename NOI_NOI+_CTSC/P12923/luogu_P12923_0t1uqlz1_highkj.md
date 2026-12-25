# 前言
主播主播，我不会 Z 函数怎么办，别急会我们 SAM 就行了，但是要卡空间。
# 思路
首先我们考虑一个暴力，先枚举长度 $i$ 那么我们发现假设当前的 $1\sim lst$ 已经标为已覆盖的状态了我们只需要快速找到最靠近 $lst$ 且小于等于 $lst+1$ 的一个可匹配串，然后暴力把 $lst$ 延长这样的复杂度是对的，因为我们跳一次 $lst$ 之后在匹配一次一定会匹配一个与当前前缀不交的串，这个显然所以均摊下来就是 $n\ln(n)$ 次跳跃，那么我们现在考虑如何快速找到一个位置 $j$ 使得 $s_{j\sim j+i-1}$ 可以和 $s_{1\sim i}$ 匹配，这里的匹配是指前者要么等于后者要么等于后者的翻转串，先考虑如何维护 $s_{j\sim j+i-1}=s_{1\sim i}$ 这个我们考虑维护 $f_i$ 表示从 $i$ 开始能匹配的最长长度使得 $s_{i\sim i+f_i-1}=s_{1\sim f_i}$ 这个放在 SAM 上就是先将串翻转一边然后求一个前缀和整个串能匹配的最大后缀长度，直接建出 Parent Tree 之后求最近公共祖先即可，由于空闲有点小所以只能用树剖求。

然后对于 $s_{i\sim i+j-1}=s_{j\sim 1}$ 的情况还是同样的考虑让他变成公共后缀长度，所以考虑定义 $g_i$ 表示以 $i$ 为结尾能匹配的最长的长度 $g_i$ 使得 $s_{i-g_i+1\sim i}=s_{g_i\sim 1}$ 这个我们考虑用 $1\sim i$ 这个串和翻转的整个串求一个最长公共后缀，同样是用最近公共祖先即可。

维护完上述部分之后其实也可以按照其他题解里面说的并查集做，但是主播太菜了只会一个 $n\ln(n)\log(n)$ 的做法，考虑让长度从大往小枚举，那么我们在长度为 $i$ 的时候能贡献的点就是 $f_x\geq i$ 或者 $g_x\geq i$ 所以每次我们考虑加入 $f_x=i$ 或者 $g_x=i$ 的点然后我们没次求的就是一个前缀中最靠后的点 $x$ 使得 $f_x\geq i$ 或者是一个前缀中最靠右的点使得 $g_x\geq i$ 这个直接用数据结构不难维护，因为空间问题用的树状数组（本质上就是个单点取 $\max$ 和前缀查值），然后这里可以加一个剪枝就是你可以先用哈希判断一下 $s_{n-i+1\sim n}$ 是否满足条件，这样就能跑得很快了。
# 代码
先给一个卡空间之前的代码。
```cpp
#include <bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include <ext/rope>
using namespace __gnu_pbds;
using namespace std;
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;i++)
#define rep1(i,x,y) for(register int i=x;i>=y;--i)
#define fire signed
#define il inline
template<class T> il void print(T x) {
    if(x<0) printf("-"),x=-x;
    if (x > 9) print(x / 10);
    putchar(x % 10 + '0');
}
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
const int N=1e6+10,mod=998244353,ba=131;
string s;
int ha[N];
int jc[N];
int has(int l,int r) {
    return (ha[r]-1ll*ha[l-1]*jc[r-l+1]%mod+mod)%mod;
}
struct nn{
    int fa,ml;
    int c[26];
}t[N<<1];
vector<int>v[N<<1];
int lst=1,tot=1,len;
int top[N<<1],siz[N<<1],dep[N<<1];
void insert(int c) {
    t[++tot].ml=++len;
    int p=lst;
    for(;p&&!t[p].c[c];p=t[p].fa) t[p].c[c]=tot;
    lst=tot;
    if(!p) {
        t[tot].fa=1;
    }else {
        int q=t[p].c[c];
        if(t[q].ml==t[p].ml+1) {
            t[tot].fa=q;
        }else {
            int iq=++tot;
            t[iq]=t[q];
            t[iq].ml=t[p].ml+1;
            t[lst].fa=t[q].fa=iq;
            for(;p&&t[p].c[c]==q;p=t[p].fa) t[p].c[c]=iq;
        }
    }
}
void dfs(int x,int fa) {
    siz[x]=1;
    dep[x]=dep[fa]+1;
    for(auto to:v[x]) {
        if(to==fa) continue;
        dfs(to,x);
        siz[x]+=siz[to];
    }
}
void dfs1(int x,int hd) {
    top[x]=hd;
    int mx=0,son=0;
    for(auto to:v[x]) {
        if(to==t[x].fa) continue;
        if(mx<siz[to]) {
            mx=siz[to];
            son=to;
        }
    }
    if(!son) return;
    dfs1(son,hd);
    for(auto to:v[x]) {
        if(to!=t[x].fa&&to!=son) {
            dfs1(to,to);
        }
    }
}
int lca(int x,int y) {
    while(top[x]!=top[y]) {
        if(dep[top[x]]<dep[top[y]]) swap(x,y);
        x=t[top[x]].fa;
    }
    if(dep[x]<dep[y]) return x;
    return y;
}
void init() {
    rep(i,2,tot) v[t[i].fa].pb(i);
}
int f[N],g[N];// f i~n 和 1~n 的最长公共前缀
vector<int>ve[N];
int tr[N],n,tt[N];
int lowbit(int x) {
    return x&-x;
}
void add(int x,int k) {
    for(;x<=n;x+=lowbit(x)) tr[x]=max(tr[x],k);
}
void add1(int x,int k) {
    for(;x<=n;x+=lowbit(x)) tt[x]=max(tt[x],k);
}
int Ans1(int x) {
    int res=0;
    for(;x;x-=lowbit(x)) res=max(res,tt[x]);
    return res;
}
int Ans(int x) {
    int res=0;
    for(;x;x-=lowbit(x)) res=max(res,tr[x]);
    return res;
}
void solve() {
    cin>>s;
    n=s.size();
    jc[0]=1;
    rep(i,1,n) {
        ha[i]=(1ll*ha[i-1]*ba%mod+s[i-1]-'a'+1)%mod;
        jc[i]=1ll*jc[i-1]*ba%mod;
    }
    reverse(s.begin(),s.end());
    for(auto to:s) insert(to-'a');
    int pos=1;
    init();
    dfs(1,0);
    dfs1(1,1);
    rep(i,1,n) {
        pos=t[pos].c[s[i-1]-'a'];
        f[n-i+1]=t[lca(pos,lst)].ml;
    }
    reverse(s.begin(),s.end());
    int now=1,len=false;
    rep(i,0,n-1) {
        while(now&&!t[now].c[s[i]-'a']) now=t[now].fa,len=t[now].ml;
        now=t[now].c[s[i]-'a'];
        if(!now) now=1,len=0;
        else len++;
        g[i+1]=min(t[lca(now,lst)].ml,len);
    }
    rep(i,1,n) v[i].clear();
    rep(i,1,n) {
        v[f[i]].pb(i);
        ve[g[i]].pb(i);
    }
    vector<int>ans;
    vector<int>hh(n,0);
    int lt=0;
    rep(i,1,n) {
        hh[i-1]=(lt+1ll*jc[i-1]*(s[i-1]-'a'+1)%mod)%mod;
        lt=hh[i-1];
    }
    reverse(hh.begin(),hh.end());
    rep1(i,n,1) {
        for(auto to:v[i]) add(to,to);
        for(auto to:ve[i]) add1(to,to);
        int ha1=has(n-i+1,n);
        int a1=has(1,i),b1=hh[n-i];
        if(a1!=ha1&&b1!=ha1) {
            continue;
        }
        int lst=i,fl=0;
        while(lst<n) {
            int it=Ans(lst+1),it1=Ans1(min(n,lst+i));
            int mx=max(it+i-1,it1);
            if(mx<=lst) {
                fl=1;
                break;
            }
            lst=mx;
        }
        if(!fl) ans.pb(i);
    }
    reverse(ans.begin(),ans.end());
    for(auto to:ans) printf("%d ",to);
}
fire main() {
    while(T--) {
        solve();
    }
    return false;
}
```
至于如何卡空间也就是将 SAM 的字符集大小去掉还有尽量少用 vector 以及共用一些数组即可。

下面是可以通过的代码，已经改得面目全非了。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;i++)
#define rep1(i,x,y) for(register int i=x;i>=y;--i)
#define fire signed
#define il inline
template<class T> il void print(T x) {
    if(x<0) printf("-"),x=-x;
    if (x > 9) print(x / 10);
    putchar(x % 10 + '0');
}
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
const int N=1e6+10,mod=998244353,ba=13331;
string s;
int ha[N];
int jc[N];
int has(int l,int r) {
    return (ha[r]-1ll*ha[l-1]*jc[r-l+1]%mod+mod)%mod;
}
struct nn{
    int fa,ml;
    int head;
}t[N<<1];
int to[N<<2],nxt[N<<2];
short ch[N<<2];
vector<int>v[N<<1];
int lst=1,tot=1,len;
int top[N<<1],siz[N<<1],dep[N<<1];
int idd=1;
void add(int x,int y,short c) {
    to[++idd]=y;
    ch[idd]=c;
    nxt[idd]=t[x].head;
    t[x].head=idd;
}
int find(int p,int c,int f) {
    for(int i=t[p].head;i;i=nxt[i]) {
        if(ch[i]==c){
            if(!f) return 1;
            else {
                if(f==to[i]) return 1;
                return false;
            }
        } 
    }
    return false;
}
int gg(int p,int c) {
    for(int i=t[p].head;i;i=nxt[i]) {
        if(ch[i]==c){
            return to[i];
        } 
    }return false;
}
void cg(int p,int c,int k) {
    for(int i=t[p].head;i;i=nxt[i]) {
        if(ch[i]==c){
            to[i]=k;
            return;
        } 
    }
}
void copy(int x,int y) {
    t[x].fa=t[y].fa;
    t[x].ml=t[y].ml;
    t[x].head=false;
    for(int i=t[y].head;i;i=nxt[i]) {
        add(x,to[i],ch[i]);
    }
}
void insert(int c) {
    t[++tot].ml=++len;
    int p=lst;
    for(;p&&!find(p,c,0);p=t[p].fa) {
        add(p,tot,c);
    }
    lst=tot;
    if(!p) {
        t[tot].fa=1;
    }else {
        int q=gg(p,c);
        if(t[q].ml==t[p].ml+1) {
            t[tot].fa=q;
        }else {
            int iq=++tot;
            copy(iq,q);
            t[iq].ml=t[p].ml+1;
            t[lst].fa=t[q].fa=iq;
            for(;p&&find(p,c,q);p=t[p].fa) {
                cg(p,c,iq);
            }
        }
    }
}
void dfs(int x,int fa) {
    siz[x]=1;
    dep[x]=dep[fa]+1;
    for(auto to:v[x]) {
        if(to==fa) continue;
        dfs(to,x);
        siz[x]+=siz[to];
    }
}
void dfs1(int x,int hd) {
    top[x]=hd;
    int mx=0,son=0;
    for(auto to:v[x]) {
        if(to==t[x].fa) continue;
        if(mx<siz[to]) {
            mx=siz[to];
            son=to;
        }
    }
    if(!son) return;
    dfs1(son,hd);
    for(auto to:v[x]) {
        if(to!=t[x].fa&&to!=son) {
            dfs1(to,to);
        }
    }
}
int lca(int x,int y) {
    while(top[x]!=top[y]) {
        if(dep[top[x]]<dep[top[y]]) swap(x,y);
        x=t[top[x]].fa;
    }
    if(dep[x]<dep[y]) return x;
    return y;
}
void init() {
    rep(i,2,tot) v[t[i].fa].pb(i);
}
pair<int,int> f[N],g[N];// f i~n 和 1~n 的最长公共前缀
int n;
int lowbit(int x) {
    return x&-x;
}
void add(int x,int k) {
    for(;x<=n;x+=lowbit(x)) top[x]=max(top[x],k);
}
void add1(int x,int k) {
    for(;x<=n;x+=lowbit(x)) siz[x]=max(siz[x],k);
}
int Ans1(int x) {
    int res=0;
    for(;x;x-=lowbit(x)) res=max(res,siz[x]);
    return res;
}
int Ans(int x) {
    int res=0;
    for(;x;x-=lowbit(x)) res=max(res,top[x]);
    return res;
}
void solve() {
    cin>>s;
    n=s.size();
    jc[0]=1;
    rep(i,1,n) {
        ha[i]=(1ll*ha[i-1]*ba%mod+s[i-1]-'a'+1)%mod;
        jc[i]=1ll*jc[i-1]*ba%mod;
    }
    reverse(s.begin(),s.end());
    for(auto to:s) insert(to-'a');
    int pos=1;
    init();
    dfs(1,0);
    dfs1(1,1);
    rep(i,1,n) {
        pos=gg(pos,s[i-1]-'a');
        f[n-i+1]={t[lca(pos,lst)].ml,n-i+1};
    }
    reverse(s.begin(),s.end());
    int now=1;
    int nowlen=0;
    rep(i,0,n-1) {
        short id=s[i]-'a';
        while(now&&!find(now,id,0)) now=t[now].fa,nowlen=t[now].ml;
        now=gg(now,id);
        if(now==0) {
            nowlen=0;
        }else nowlen++;
        if(!now) now=1,g[i+1]={0,i+1};
        else {
            g[i+1]={min(nowlen,t[lca(now,lst)].ml),i+1};
        }
    }
    rep(i,1,n) siz[i]=top[i]=false;
    vector<int>ans;
    vector<int>hh(n,0);
    int lt=0;
    rep(i,1,n) {
        hh[i-1]=(lt+1ll*jc[i-1]*(s[i-1]-'a'+1)%mod)%mod;
        lt=hh[i-1];
    }
    reverse(hh.begin(),hh.end());
    sort(f+1,f+1+n);
    sort(g+1,g+1+n);
    reverse(f+1,f+1+n);
    reverse(g+1,g+1+n);
    int i1=1,j1=1;
    rep1(i,n,1) {
        while(i1<=n&&f[i1].first>=i) {
            add(f[i1].second,f[i1].second);
            i1++;
        }
        while(j1<=n&&g[j1].first>=i) {
            add1(g[j1].second,g[j1].second);
            j1++;
        }
        int ha1=has(n-i+1,n);
        int a1=has(1,i),b1=hh[n-i];
        if(a1!=ha1&&b1!=ha1) {//剪枝
            continue;
        }
        int lst=i,fl=0;
        while(lst<n) {
            int it=Ans(min(n,lst+1)),it1=Ans1(min(n,lst+i));
            int mx=max(it+i-1,it1);
            if(mx<=lst) {
                fl=1;
                break;
            }
            lst=mx;
        }
        if(!fl) ans.pb(i);
    }
    reverse(ans.begin(),ans.end());
    for(auto to:ans) printf("%d ",to);
}
fire main() {
    while(T--) {
        solve();
    }
    return false;
} 
```
