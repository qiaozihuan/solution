感觉比较套路的一题。

## 切入

发现整张图只有 $n$ 条边，所以是一个基环树。

考虑每个节点可以走到哪里。

首先，可以在自己所在的以环上一点为根且只包含根一个环上节点的树内走到一个节点。

其次，可以先到达自己所在的树内的根节点后，再到达其它子树中。

我们分别处理。

## 预处理

当然是先找环。其中 $in_i$ 代表当前节点的度数，$ran_i$ 代表是否在环上。依次剥叶子，最后剩下的就是环。

```c++
void topo(){
    for(int i=1;i<=n;i++){
        if(in[i]==1){
            q.push(i);
            ran[i]=0;
        }
    }
    while(q.size()){
        int u=q.front();
        q.pop();
        for(auto now:g[u]){
            int v=now.first;
            in[v]--;
            if(in[v]==1){
                ran[v]=0;
                q.push(v);
            }
        }
    }
}
```

## 情况 1

即走到自己所在的树内，这个可以使用换根 dp 解决。

计 $f_i$ 代表 $i$ 可以在自己子树中到达的最远点，其中还可以随便记录 $an_i$ 代表 $i$ 的祖先，$ans_i$ 代表 $i$ 到树内根的距离，后面会用到。

可以 dfs 求解：

```c++
void dfs(int u,int anc,int fa){
    for(auto now:g[u]){
        int v=now.first;
        if(v==fa||ran[v])continue;
        an[v]=anc;
        ans[v]=ans[u]+now.second;
        dfs(v,anc,u);
        f[u]=max(f[v]+now.second,f[u]);
    }
}
```

计 $fg_i$ 代表 $i$ 在树中到达不在自己子树中节点的最远距离，为了防止出现类似把答案算成走到叶子再走回来的问题。

这就是一个经典换根 dp 了。更新 $fg$ 时可以用父节点原来的答案更新或用父节点其它的儿子更新，注意不要重复。

```c++
void dfs2(int u,int fa){
    ll mx1=0,w1=0,mx2=0;
    for(auto now:g[u]){
        int v=now.first;
        ll w=now.second;
        if(ran[v]||v==fa)continue;
        if(f[v]+w>=mx1){
            mx2=mx1;
            w1=v;
            mx1=f[v]+w;
        }
        else if(f[v]+w>mx2){
            mx2=f[v]+w;
        }
    }
    for(auto now:g[u]){
        int v=now.first;
        ll w=now.second;
        if(ran[v]||v==fa)continue;
        if(v==w1){
            fg[v]=max(fg[u]+w,mx2+w);
        }
        else{
            fg[v]=max(fg[u]+w,mx1+w);
        }
        dfs2(v,u);
    }
}

void huan_dp(){
    for(int i=1;i<=n;i++){
        if(ran[i]){
            dfs2(i,0);
        }
    }
}
```

## 情况 2

我们可以先处理环上节点的答案，其它节点的答案可以通过根结点的答案加自己到根节点的距离计算。

先写初始化，方便计算环上两个节点的距离，使用前缀和即可，以及环上的节点。分别计做 $s_i$ 与 $b_i$。

我实现是先破环成链，再把剩下的边算上。

```c++
void dfs1(int u,int fa){
    if(vis[u])return;
    vis[u]=1;
    for(auto now:g[u]){
        int v=now.first;
        if(!ran[v]||v==fa||vis[v])continue;
        b[++m]=v;
        s[m-1]+=now.second;
        s[m]=s[m-1];
        dfs1(v,u);
    }
}



void huan(){
    for(int i=1;i<=n;i++){
        if(ran[i]){
            dfs(i,i,0);
            if(!vis[i]){
                b[++m]=i;
                s[m]=0;
                dfs1(i,i);
                for(auto now:g[i]){
                    int v=now.first;
                    if(ran[v]&&b[2]!=v){
                        s[m]=s[m-1]+now.second;
                        break;
                    }
                }
            }
        }
    }
}
```

然后在环上做一个 dp。注意是要走最近距离，即要求从一个点到另外一个节点的距离不超过环的一半。

实现比较复杂，我使用了 4 个 multiset，分别记录当前节点左边走过来的两种情况（一种是直接走过来，另一种是反方向）和右边的两种情况。可以通过拆贡献算出。

由于左边节点可以直接走过来的最远点只会单调右移，所以可以记录这个点，每次考虑往右移，右边同理。

其中计 $fin_i$ 代表 $i$ 节点的答案。

```c++
void dp(){
    multiset<ll> s1,s2,s3,s4;
    int l=1,r=0;
    for(int i=1;i<=m;i++){
        ad[i]=f[b[i]];//方便计算
    }
    for(;r<m;r++){
        if(s[r]>=s[m]-s[r])break;//往右移。
    }
    for(int i=2;i<=r;i++){
        s2.insert(ad[i]+s[i-1]);
    }
    for(int i=max(2,r+1);i<=m;i++){
        s4.insert(ad[i]-s[i-1]);
    }
    r=max(3,r+1);//注意这里要把右端点往右移一位，后面更新用。
    for(int i=1;i<=m;i++){
        if(i!=1){
            s3.insert(ad[i-1]-s[i-2]);
            while(s3.size()&&l<i&&s[i-1]-s[l-1]>=s[m]+s[l-1]-s[i-1]){
                s3.erase(s3.find(ad[l]-s[l-1]));
                s1.insert(ad[l]+s[l-1]);
                l++;
            }
            if(i>=2&&s2.size()&&s[i-1]-s[i-2]<s[m]+s[i-2]-s[i-1]){
                s2.erase(s2.find(ad[i]+s[i-1]));
            }
            else if(i>=2&&s4.size()){
                s4.erase(s4.find(ad[i]-s[i-1]));
            }
            while(s4.size()&&r<=m&&s[r-1]-s[i-1]<s[m]+s[i-1]-s[r-1]){
                s4.erase(s4.find(ad[r]-s[r-1]));
                s2.insert(ad[r]+s[r-1]);
                r++;    
            }
        }
        ll t1,t2,t3,t4;
        t1=t2=t3=t4=0;
        if(s1.size())t1=*prev(s1.end())+s[m]-s[i-1];
        if(s2.size())t2=*prev(s2.end())-s[i-1];
        if(s3.size())t3=*prev(s3.end())+s[i-1];
        if(s4.size())t4=*prev(s4.end())+s[m]+s[i-1];
        
        fin[b[i]]=max({t1,t2,t3,t4});
    }    
}
```

## 答案

答案把每种情况取最大值即可。

## 代码

```c++
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=6e5+10;
const ll inf=1e18;
int in[N],n,an[N];
ll vis[N],b[N],m,s[N];
bool ran[N];
vector<pair<int,ll>> g[N];
queue<int> q;
ll ans[N],f[N],ad[N],fin[N],fg[N];
void dfs2(int u,int fa){
    ll mx1=0,w1=0,mx2=0;
    for(auto now:g[u]){
        int v=now.first;
        ll w=now.second;
        if(ran[v]||v==fa)continue;
        if(f[v]+w>=mx1){
            mx2=mx1;
            w1=v;
            mx1=f[v]+w;
        }
        else if(f[v]+w>mx2){
            mx2=f[v]+w;
        }
    }
    for(auto now:g[u]){
        int v=now.first;
        ll w=now.second;
        if(ran[v]||v==fa)continue;
        if(v==w1){
            fg[v]=max(fg[u]+w,mx2+w);
        }
        else{
            fg[v]=max(fg[u]+w,mx1+w);
        }
        dfs2(v,u);
    }
}

void huan_dp(){
    for(int i=1;i<=n;i++){
        if(ran[i]){
            dfs2(i,0);
            // fg[i]=f[i];
        }
    }
}

//-------------------------

void dfs(int u,int anc,int fa){
    for(auto now:g[u]){
        int v=now.first;
        if(v==fa||ran[v])continue;
        an[v]=anc;
        ans[v]=ans[u]+now.second;
        dfs(v,anc,u);
        f[u]=max(f[v]+now.second,f[u]);
    }
}

//-------------------------

void topo(){
    for(int i=1;i<=n;i++){
        if(in[i]==1){
            q.push(i);
            ran[i]=0;
        }
    }
    while(q.size()){
        int u=q.front();
        q.pop();
        for(auto now:g[u]){
            int v=now.first;
            in[v]--;
            if(in[v]==1){
                ran[v]=0;
                q.push(v);
            }
        }
    }
}

//-------------------------

void dp(){
    multiset<ll> s1,s2,s3,s4;
    int l=1,r=0;
    for(int i=1;i<=m;i++){
        ad[i]=f[b[i]];
        // cerr<<s[i]<<' '<<ad[i]<<"\n";
    }
    // cout<<"\n";
    for(;r<m;r++){
        if(s[r]>=s[m]-s[r])break;
    }
    for(int i=2;i<=r;i++){
        s2.insert(ad[i]+s[i-1]);
    }
    for(int i=max(2,r+1);i<=m;i++){
        s4.insert(ad[i]-s[i-1]);
    }
    r=max(3,r+1);
    for(int i=1;i<=m;i++){
        if(i!=1){
            s3.insert(ad[i-1]-s[i-2]);
            while(s3.size()&&l<i&&s[i-1]-s[l-1]>=s[m]+s[l-1]-s[i-1]){
                s3.erase(s3.find(ad[l]-s[l-1]));
                s1.insert(ad[l]+s[l-1]);
                l++;
            }
            if(i>=2&&s2.size()&&s[i-1]-s[i-2]<s[m]+s[i-2]-s[i-1]){
                s2.erase(s2.find(ad[i]+s[i-1]));
            }
            else if(i>=2&&s4.size()){
                s4.erase(s4.find(ad[i]-s[i-1]));
            }
            while(s4.size()&&r<=m&&s[r-1]-s[i-1]<s[m]+s[i-1]-s[r-1]){
                s4.erase(s4.find(ad[r]-s[r-1]));
                s2.insert(ad[r]+s[r-1]);
                r++;    
            }
        }
        ll t1,t2,t3,t4;
        t1=t2=t3=t4=0;
        if(s1.size())t1=*prev(s1.end())+s[m]-s[i-1];
        if(s2.size())t2=*prev(s2.end())-s[i-1];
        if(s3.size())t3=*prev(s3.end())+s[i-1];
        if(s4.size())t4=*prev(s4.end())+s[m]+s[i-1];
        
        fin[b[i]]=max({t1,t2,t3,t4});
        // cerr<<fin[b[i]]<<' ';
    }    
}

//-------------------------

void dfs1(int u,int fa){
    if(vis[u])return;
    vis[u]=1;
    for(auto now:g[u]){
        int v=now.first;
        if(!ran[v]||v==fa||vis[v])continue;
        b[++m]=v;
        s[m-1]+=now.second;
        s[m]=s[m-1];
        dfs1(v,u);
    }
}



void huan(){
    for(int i=1;i<=n;i++){
        if(ran[i]){
            dfs(i,i,0);
            // fin[i]=f[i];
            if(!vis[i]){
                b[++m]=i;
                s[m]=0;
                dfs1(i,i);
                for(auto now:g[i]){
                    int v=now.first;
                    if(ran[v]&&b[2]!=v){
                        s[m]=s[m-1]+now.second;
                        break;
                    }
                }
            }
        }
    }
}


//-------------------------

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        int u,v;
        ll w;
        cin>>u>>v>>w;
        g[u].push_back({v,w});
        g[v].push_back({u,w});
        ran[i]=1;
        in[u]++;
        in[v]++;
    }
    topo();
    huan();
    dp();
    huan_dp();
    // return 0;
    for(int i=1;i<=n;i++){
        if(ran[i]){
            cout<<max(f[i],fin[i])<<" ";
        }
        else{
            cout<<max({fg[i],fin[an[i]]+ans[i],f[i]})<<" ";
        }
    }
}
```
