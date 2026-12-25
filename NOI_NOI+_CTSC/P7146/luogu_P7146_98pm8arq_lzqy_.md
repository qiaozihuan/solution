广义串并联图草飞一切。

观察到边很少的随机联通块基本为广义串并联图，考虑缩完一度点和二度点之后 $O(2^{|G|})$ 暴力算答案。

具体地，对于一个点，有权值 $a,b$ 表示选/不选的代价；对于每一条边有权值 $w1,w2$ 表示两边都选/两边都不选的代价。分类讨论一下即可。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define mp make_pair
using namespace std;
const ll inf=1ll<<60;
const int maxn=100010;
const int P=1e9+7;
const int base=137;
const int Q=101;
struct edge{
    int u,v;
    ll w1,w2;
    edge(int a=0,int b=0,ll c=0,ll d=0){
        u=a,v=b,w1=c,w2=d;
    }
};
vector<int>v[maxn];
vector<edge>w[maxn];
int n,m,id[maxn];
int dex[maxn],f[maxn];
ll a[maxn],b[maxn];
int sz[maxn];
map<pair<int,int>,bool>VIS;
int Find(int x){
    return f[x]==x?x:f[x]=Find(f[x]);
}
queue<int>q;
set<pair<int,pair<ll,ll> > >s[maxn];
bool vis[maxn],ch[maxn];
ll ans;
ll calc(int col,ll sum=0){
    for(int i=0;i<v[col].size();i++)
        sum+=(ch[v[col][i]]?a[v[col][i]]:b[v[col][i]]);
    for(int i=0;i<w[col].size();i++)
        if(ch[w[col][i].u]&&ch[w[col][i].v])
            sum+=w[col][i].w1;
        else if(!ch[w[col][i].u]&&!ch[w[col][i].v])
            sum+=w[col][i].w2;
    return sum;
}
int main(){
    scanf("%d%d",&n,&m);
    int x0,y0,z0;
    scanf("%d%d%d%d",&x0,&y0,&a[0],&z0);
    for(int i=1;i<=n;i++)
        a[i]=(Q*a[i-1]+base)%P;
    // for(int i=1;i<=n;i++)
    //     printf("%lld ",a[i]);
    // printf("\n");
    for(int i=1,x=x0,y=y0,z=z0;i<=m;i++){
        x=(1ll*Q*x+base)%P;
        y=(1ll*Q*y+base)%P;
        z=(1ll*Q*z+base)%P;
        if(x%n+1==y%n+1) continue;
        if(VIS[mp(x%n+1,y%n+1)]) continue;
        VIS[mp(x%n+1,y%n+1)]=VIS[mp(y%n+1,x%n+1)]=1;
        s[x%n+1].insert(mp(y%n+1,mp(-z,0)));
        s[y%n+1].insert(mp(x%n+1,mp(-z,0)));
        // printf("%d---%d(%d)\n",x%n+1,y%n+1,z);
    }
    for(int i=1;i<=n;i++)
        if(s[i].size()<=2) q.push(i);
    while(!q.empty()){
        int t=q.front(); q.pop();
        if(vis[t]) continue;
        if(s[t].size()==0) ans+=max(a[t],b[t]);
        else if(s[t].size()==1){
            int x=s[t].begin()->first;
            ll w1=s[t].begin()->second.first;
            ll w2=s[t].begin()->second.second;
            a[x]+=max(a[t]+w1,b[t]);
            b[x]+=max(a[t],b[t]+w2);
            s[x].erase(mp(t,mp(w1,w2)));
            s[t].clear();
            if(s[x].size()<=2) q.push(x);
        }
        else if(s[t].size()==2){
            // printf("dex = 2 : %d\n",t);
            ll w1,w2;
            int x=s[t].begin()->first;
            ll wx1=s[t].begin()->second.first;
            ll wx2=s[t].begin()->second.second;
            int y=(++s[t].begin())->first;
            ll wy1=(++s[t].begin())->second.first;
            ll wy2=(++s[t].begin())->second.second;
            a[x]+=max(a[t]+wx1,b[t]+wy2);
            a[y]+=max(a[t]+wy1,b[t]+wx2);
            w1=-max(a[t]+wx1,b[t]+wy2)-max(a[t]+wy1,b[t]+wx2)+max(wx1+wy1+a[t],b[t]);
            w2=max(a[t],b[t]+wx2+wy2);
            set<pair<int,pair<ll,ll> > >::iterator it=s[x].upper_bound(mp(y,mp(-inf,-inf)));
            if(it!=s[x].end()&&it->first==y){
                ll W1=it->second.first;
                ll W2=it->second.second;
                s[x].erase(mp(y,mp(W1,W2)));
                s[y].erase(mp(x,mp(W1,W2)));
                w1+=W1,w2+=W2;
            }
            s[x].erase(mp(t,mp(wx1,wx2)));
            s[y].erase(mp(t,mp(wy1,wy2)));
            s[x].insert(mp(y,mp(w1,w2)));
            s[y].insert(mp(x,mp(w1,w2)));
            s[t].clear();
            if(s[x].size()<=2) q.push(x);
            if(s[y].size()<=2) q.push(y);
        }
        vis[t]=1;
    }
    for(int i=1;i<=n;i++) f[i]=i;
    for(int i=1;i<=n;i++){
        if(vis[i]) continue;
        for(set<pair<int,pair<ll,ll> > >::iterator it=s[i].begin();it!=s[i].end();it++)
            f[Find(it->first)]=Find(i);
    }   
    for(int i=1;i<=n;i++){
        if(vis[i]) continue;
        int col=Find(i);
        v[col].push_back(i);
        for(set<pair<int,pair<ll,ll> > >::iterator it=s[i].begin();it!=s[i].end();it++)
            if(i<it->first) w[col].push_back(edge(i,it->first,it->second.first,it->second.second));
    }
    for(int i=1;i<=n;i++){
        if(!v[i].size()) continue;
        int state=1<<v[i].size();
        ll Mx=0;
        for(int s=0;s<state;s++){
            for(int j=0;j<v[i].size();j++)
                if(s&(1<<j)) ch[v[i][j]]=1;
                else ch[v[i][j]]=0;
            Mx=max(Mx,calc(i));
        }ans+=Mx;
    }
    printf("%lld\n",ans);
    return 0;
}
```
