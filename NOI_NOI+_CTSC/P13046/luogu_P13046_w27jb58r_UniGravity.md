需要较少数学和注意力的做法！

首先参照 hash 的写法，考虑记 $S_i=\sum_1^i a_j\cdot10^{i-j},w(l,r)=S_r-S_l\cdot 10^{r-l}$，被 $D$ 整除的序列有 $S_l\cdot 10^{r-l}\equiv S_r \pmod D$。

一种思路是扫描线，每次加入固定的 $l$，查询 $r$ 对应的答案。看起来很好，但是当 $\gcd(10,D)\neq 1$ 时 $10$ 可能不存在逆元，此时就倒闭了！

考虑直接维护这个式子，我们维护一个 map，$key=S_l\cdot 10^{r-l}$，$val$ 存的是 dp 值。考虑扫描线时每当 $r\gets r+1$ 就重构这个 map，所有的 $key\gets key\cdot 10\bmod D$。

不难发现 $key$ 连出去的边构成了基环树。感性理解或打表可以发现环上的点拥有足够多的 $2,5$，其数量至少等于 $D$ 中 $2,5$ 的数量。具体证明可以考虑：

* 当 $2,5$ 数量不足时每次操作都会增加其的数量，因此此时连出了内向树。

* 当 $2,5$ 数量足够时，记 $d$ 表示 $D$ 一直除以 $2$ 和 $5$ 直到无法整除时的结果。发现相当于转化成所有值在 $d$ 这个小环上走（$\gcd(10,d)=1$ 的情况）。

这样有什么好处呢？

* 由于每次不在环上走一步都会增加 $2,5$ 的数量，因此只要走 $\log_2 D$ 步（最多 $20$ 步）就能获得充足的 $2,5$ 然后走到环上。

* 环上的 dp 值相对位置没有变化，因此可以 $O(1)$ 修改、移动和查询。

因此我们就可以动态维护 $l$ 的 map 了。map 维护的 dp 值就和朴素的 dp 一样，直接写就可以了。

```cpp
// Code by UniGravity
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define forto(i,a,b) for(int i=(a),_##i(b);i<=_##i;i++)
#define forbk(i,a,b) for(int i=(a),_##i(b);i>=_##i;i--)
#define forv(i,a) for(int i(0),_##i(a);i<_##i;i++)
#define il inline
#define eb emplace_back
#define mkp make_pair
using namespace std;
il int read(){
    int x=0,f=1;char c=getchar();
    while(c<'0'||'9'<c)c=='-'?(f=-1):0,c=getchar();
    while('0'<=c&&c<='9')x=x*10+c-'0',c=getchar();
    return x*f;
}

const int N=1000005,P=1000000007;
il void addto(int &x,int y){x+=y;if(x>=P)x-=P;}
il void delto(int &x,int y){x-=y;if(x<0)x+=P;}
int n,d,to[N];char s[N];
vector<int>e[N];
int rid[N],rpos[N];
vector<int>ring[N];
bool vis[N],vis2[N];
int tot=0;vector<int>stk;
il void dfs1(int x){
    if(vis2[x]){
        while(stk.back()!=x){
            ring[tot].eb(stk.back()),stk.pop_back();
        }
        ring[tot].eb(stk.back()),stk.pop_back();
        return;
    }
    vis2[x]=1,stk.eb(x),dfs1(to[x]);
}
il void dfs2(int x){
    vis[x]=1;
    for(int y:e[x])if(!vis[y])dfs2(y);
}
il void find(int x){
    stk.clear(),++tot;
    dfs1(x);
    reverse(ring[tot].begin(),ring[tot].end());
    forv(i,ring[tot].size())rid[ring[tot][i]]=tot,rpos[ring[tot][i]]=i;
    dfs2(x);
}
unordered_map<int,pii>val1;
int turn=0;
vector<pii>val2[N];
il void addto(pii &x,pii y){
    x.first=(x.first+y.first)%P,x.second=(x.second+y.second)%P;
}
il void add(int x,pii v){
    if(rid[x]){
        int l=ring[rid[x]].size();
        addto(val2[rid[x]][(rpos[x]-turn%l+l)%l],v);
    }else{
        addto(val1[x],v);
    }
}
il pii ask(int x){
    if(rid[x]){
        int l=ring[rid[x]].size();
        return val2[rid[x]][(rpos[x]-turn%l+l)%l];
    }else{
        if(!val1.count(x))return mkp(0,0);
        return val1[x];
    }
}
int f[N][2];

il void work(int _t){
    stk.clear(),tot=turn=0,val1.clear();
    forv(i,N)to[i]=s[i]=rid[i]=rpos[i]=vis[i]=vis2[i]=f[i][0]=f[i][1]=0,e[i].clear(),ring[i].clear(),val2[i].clear();
    scanf("%s",s+1),n=strlen(s+1),d=read();
    forv(i,d){
        to[i]=i*10%d;
        e[i].eb(to[i]),e[to[i]].eb(i);
    }
    forv(i,d)if(!vis[i])find(i);
    forto(i,1,tot)val2[i].resize(ring[i].size(),mkp(0,0));
    f[0][0]=0,f[0][1]=1;int sum1=1,val=0;
    add(0,mkp(0,1));
    vector<pair<int,pii>>tmp;
    int tmpc=0;
    forto(i,1,n){
        // move
        tmp.clear();
        for(auto[p,v]:val1)tmp.eb(p,v);
        turn++,val1.clear();
        for(auto[p,v]:tmp)add(to[p],v),tmpc++;
        // ask
        val=(val*10+s[i]-'0')%d;
        pii p=ask(val);
        f[i][1]=(p.first+p.second)%P,f[i][0]=(sum1-p.second+P)%P,addto(sum1,f[i][1]);
        // add
        add(val,mkp(f[i][0],f[i][1]));
    }
    printf("Case #%d: %d\n",_t,(f[n][0]+f[n][1])%P);
}

signed main(){
    int t=read();
    forto(i,1,t)work(i);
    return 0;
}
```
