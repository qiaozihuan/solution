提供一种比较考验码力的做法。（吗？

后面会把前面覆盖，所以把操作倒过来考虑，先执行的操作不会被后执行的操作覆盖。

因为值域是 $[1,2]$，先填两个都是 $2$ 的一定不劣，最后填两个都是 $1$ 的一定不劣。

剩下一个 $1$ 一个 $2$ 的操作。

如果到一个操作执行的时候填 $1$ 的地方被填成了 $2$ 那么执行这个操作一定不劣，把 $1$ 的位置向 $2$ 连一条边跑一个 dfs 可以得到这些操作的执行顺序。

最后剩下 $1$ 和 $2$ 的位置都没有被填的，$2$ 的位置被填了的和两个位置都被填了的三种操作。容易发现后面两种操作放在全 $1$ 操作的前面就不会对答案造成更劣的影响。

把剩下的唯一一种操作继续从 $1$ 的位置向 $2$ 的位置连边。问题转化成给你一个有向图，选取最少个起点使得从这些起点出发的路经可以覆盖所有边。

缩点后所有入度为 $0$ 的点随便贡献一个点出来即可。

代码比较复杂冗余，建议不看。

```cpp
#include <bits/stdc++.h>
#define lint __int128
#define int long long
#define Il inline
#define fi first
#define se second
#define vec vector
#define pb push_back
#define IT ::iterator
#define p_q priority_queue  

using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int> pii;
typedef double db;
const int N=5e5,mod=1e9+7;
const db eps=1e-9,pi=acos(-1.0);

mt19937 rnd(time(0));
Il int rint(int l,int r){return rnd()%(r-l+1)+l;}

// bool P1;

int T,n,Q,in[N+5],b[N+5],df[N+5],lw[N+5],scc,sc[N+5],id,stk[N+5],tp,ci[N+5];
bool a[N+5],vis[N+5],Vis[N+5],ins[N+5];
struct Node{
    int px,x,py,y,id;
    Il bool operator <(const Node &s)const{
        return x+y>s.x+y;
    }
}qu[N+5];
stack<int>a1;
queue<int>a2,q,ans;
vec<pii>v[N+5];

Il void dfs(int p){
    vis[p]=1;
    for(pii i:v[p]){
        a[i.fi]=Vis[i.se]=1,a1.push(i.se);
        if(vis[i.fi])continue;
        dfs(i.fi);
    }
    return;
}

Il void taj(int p){
    stk[++tp]=p,ins[p]=1,df[p]=lw[p]=++id;
    for(pii i:v[p]){
        if(!df[i.fi]){
            taj(i.fi),lw[p]=min(lw[p],lw[i.fi]);
        }else if(ins[i.fi]){
            lw[p]=min(lw[p],df[i.fi]);
        }
    }
    if(df[p]==lw[p]){
        ci[++scc]=p;
        for(;stk[tp+1]^p;tp--){
            sc[stk[tp]]=scc,ins[stk[tp]]=0;
        }
    }
    return;
}

Il void yuanshenqidong(){
    cin>>n>>Q;
    for(int i=1;i<=n;i++){
        b[i]=in[i]=stk[i]=df[i]=lw[i]=ci[i]=ins[i]=a[i]=vis[i]=0,v[i].resize(0);
    }
    stk[n+1]=0;
    for(int i=1;i<=Q;i++){
        Vis[i]=0;
    }
    for(int _=1;_<=Q;_++){
        cin>>qu[_].px>>qu[_].x>>qu[_].py>>qu[_].y;
        if(qu[_].x==1&&qu[_].y==1){
            a2.push(_),Vis[_]=1;
        }else if(qu[_].x==2&&qu[_].y==2){
            a1.push(_),a[qu[_].px]=a[qu[_].py]=Vis[_]=1;
        }else{
            if(qu[_].x^1){
                v[qu[_].py].pb({qu[_].px,_});
            }else{
                v[qu[_].px].pb({qu[_].py,_});
            }
        }
    }
    for(int i=1;i<=n;i++){
        if(a[i]&&!vis[i]){
            dfs(i);
        }
    }
    for(int i=1;i<=n;i++){
        v[i].resize(0);
    }
    for(int i=1;i<=Q;i++){
        if(!Vis[i]){
            if(qu[i].x^1){
                v[qu[i].py].pb({qu[i].px,i}),in[qu[i].px]++;
            }else{
                v[qu[i].px].pb({qu[i].py,i}),in[qu[i].py]++;
            }
        }
    }
    scc=id=tp=0;
    for(int i=1;i<=n;i++){
        if((v[i].empty()&&!in[i])||df[i])continue;
        taj(i);
    }
    for(int i=1;i<=n;i++){
        in[i]=vis[i]=0;
    }
    for(int i=1;i<=n;i++){
        for(pii j:v[i]){
            if(sc[i]^sc[j.fi]){
                in[sc[j.fi]]++;
            }
        }
    }
    for(int i=1;i<=scc;i++){
        if(!in[i]){
            q.push(ci[i]),vis[ci[i]]=1;
        }
    }
    while(!q.empty()){
        int fq=q.front();q.pop();
        for(pii i:v[fq]){
            a1.push(i.se);
            if(vis[i.fi])continue;
            vis[i.fi]=1,q.push(i.fi);
        }
    }
    for(;!a2.empty();a2.pop()){
        int t=a2.front();ans.push(t),b[qu[t].px]=qu[t].x,b[qu[t].py]=qu[t].y;
    }
    for(;!a1.empty();a1.pop()){
        int t=a1.top();ans.push(t),b[qu[t].px]=qu[t].x,b[qu[t].py]=qu[t].y;
    }
    int sm=0;
    for(int i=1;i<=n;i++){
        sm+=b[i];
    }
    cout<<sm<<'\n';
    for(;!ans.empty();ans.pop()){
        cout<<ans.front()<<' ';
    }
    cout<<'\n';
    return;
}

// bool P2;

signed main(){
    //记得看数组开没开够
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    // cout<<abs((&P1)-(&P2))/1024/1024;return 0;
    cin>>T;
    while(T--){
        yuanshenqidong();
    }
    return 0;
}

```
