[P7076](https://www.luogu.com.cn/problem/P7046)。

### 前言

前排提醒一下，题目中相同子串只保留一个指对于 $Q$ 个子串中若存在 $i<j$ 且 $s[l_i,r_i]=s[l_j,r_j]$，则第 $j$ 次插入作废。

所以 [这篇题解](https://www.luogu.com.cn/article/pokm5vru) 对于 SAM 的初始节点的处理其实是有误的，因为前 $k+1$ 次插入操作中可能有操作无效。

### 题解

注意到题目中涉及的都是后缀相关查询，很容易想到后缀数据结构。考虑把 SAM 建出来。

查询 $s[l,r]$ 是简单的，保存每个前缀 $s[1,i]$ 在 SAM 上的位置 $ep_i$，在 parent 树上倍增跳到最深的长度 $\le r-l+1$ 的节点即为 $s[l,r]$ 处于的节点。

插入一个字符串很直观的就是在树上该点到父亲的路径上的所有点出现次数加一，两种询问分别为查询出现次数 $>k$ 的子串个数和最大长度。

如果我们知道一个串在哪些时候被插入了就可以很好地维护以上两种查询，于是很经典地想到线段树二分寻找第 $k+1$ 次插入在哪里。所以每次插入时在插入的点上标记时刻，离线下来做线段树合并即可。若一个串在 $t$ 时刻第一次造成贡献，则其会在所有 $T\ge t$ 的时刻 $T$ 造成贡献，直接差分维护即可。

然而以上所有讨论均基于只有一个子串，而实际上 SAM 中一个节点 $p$ 包含了 $le_p-le_{lk_p}$ 个子串（$le$ 为 maxlen，$lk$ 为其 parent 树上的父亲）。

考虑在当前节点插入长度为 $d_1$ 的子串会对所有 $d_2\le d_1$ 的子串产生贡献，启发我们按照插入字串的长度从大到小排序，防止插入的小串对大串产生不必要贡献。

对于相同子串的判定，显然若两个子串在 SAM 上位于同一个节点且长度相同则两子串相同，也就是每一个长度只需记录一次也就是最早的一次插入。

[record](https://www.luogu.com.cn/record/226965356)，码风并不是很好看。

```cpp
#include <bits/stdc++.h>
#define lint __int128
// #define int long long
#define Il inline
#define fi first
#define se second
#define vec vector
#define pb push_back
#define IT ::iterator
#define p_q priority_queue

using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
typedef double db;
const int N=1e6;
const db eps=1e-9,pi=acos(-1.0);

mt19937 rnd(time(0));
Il int rint(int l,int r){return rnd()%(r-l+1)+l;}

int n,kk,Q,lg[N+5],ep[N+5],a2[N+5];
ll a1[N+5];
int sz=1,las=0,sam[N+5][30],le[N+5],lk[N+5][25],rt[N+5],ls[N*30+5],rs[N*30+5],sm[N*30+5],id=0;
vec<int>v[N+5];
vec<pii>qu[N+5];//位于该点的插入操作
string s;

Il void ins(int c){
    int p=sz++,ps=las;las=p,le[p]=le[ps]+1;
    for(;(~ps)&&!sam[ps][c];ps=lk[ps][0])sam[ps][c]=p;
    if(ps<0)return;
    if(le[ps]+1==le[sam[ps][c]])lk[p][0]=sam[ps][c];
    else{
        int np=sz++,fp=sam[ps][c];le[np]=le[ps]+1,lk[np][0]=lk[fp][0],lk[fp][0]=lk[p][0]=np;
        for(int i=0;i<26;i++)sam[np][i]=sam[fp][i];
        for(;(~ps)&&sam[ps][c]==fp;ps=lk[ps][0])sam[ps][c]=np;
    }
    return;
}

Il int merge(int x,int y){
    if(!x||!y)return x|y;
    if(!ls[x]&&!rs[x]&&!ls[y]&&!rs[y]){sm[x]|=sm[y];return x;}
    ls[x]=merge(ls[x],ls[y]),rs[x]=merge(rs[x],rs[y]);
    sm[x]=sm[ls[x]]+sm[rs[x]];
    return x;
}

Il int qur(int l,int r,int p,int K){
    if(sm[p]<K)return 0;
    if(l==r)return l;
    int mid=(l+r)>>1;
    return sm[ls[p]]>=K?qur(l,mid,ls[p],K):qur(mid+1,r,rs[p],K-sm[ls[p]]);
}

Il void add(int ps,int l,int r,int &p){
    if(!p)p=++id;
    sm[p]++;if(l==r)return;
    int mid=(l+r)>>1;
    if(ps<=mid)add(ps,l,mid,ls[p]);
    else add(ps,mid+1,r,rs[p]);
    return;
}

Il void dfs(int p){
    for(int i:v[p])dfs(i),rt[p]=merge(rt[p],rt[i]);
    sort(qu[p].rbegin(),qu[p].rend());//从大到小排序
    int lal=le[p];//上一次插入的长度为 lal 这一次插入的长度为 le，显然总共包含 lal-le 个子串
    for(int i=0,j=0;i<(int)qu[p].size();lal=qu[p][i].fi,i=j+1){
        while(j+1<(int)qu[p].size()&&qu[p][j+1].fi==qu[p][i].fi)j++;
        int tk=qur(1,Q,rt[p],kk);if(tk)a1[tk]+=lal-qu[p][i].fi,a2[tk]=max(a2[tk],lal);
        add(qu[p][j].se,1,Q,rt[p]);//由于 pair 的双关键字排序长度相同时编号小的会排在后面。
    }
    int tk=qur(1,Q,rt[p],kk);if(tk)a1[tk]+=(p?lal-le[lk[p][0]]:1),a2[tk]=max(a2[tk],lal);
    return;
}

signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>Q>>kk>>s;kk++,s=" "+s;lk[0][0]=-1;for(int i=1;i<=n;i++)ins(s[i]-'a'),ep[i]=las;
    for(int i=1;i<sz;i++)v[lk[i][0]].pb(i);
    for(int i=2;i<=sz;i++)lg[i]=lg[i>>1]+1;
    for(int j=1;j<=lg[sz];j++)for(int i=1;i<sz;i++)lk[i][j]=lk[lk[i][j-1]][j-1];
    for(int _=1;_<=Q;_++){
        int lq,rq,pp;cin>>lq>>rq;if(mp[lq][rq])continue;
        pp=ep[rq],mp[lq][rq]=1;
        for(int k=lg[sz];~k;k--)if((~lk[pp][k])&&le[lk[pp][k]]>=rq-lq+1)pp=lk[pp][k];
        qu[pp].pb({rq-lq+1,_});
    }
    dfs(0);for(int i=1;i<=Q;i++)cout<<(a1[i]+=a1[i-1])<<' '<<(a2[i]=max(a2[i],a2[i-1]))<<'\n';
    return 0;
}
```
