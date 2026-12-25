事实上可以通过优化状态设计减少细节。

我们以鲶鱼为主要结构，对着鲶鱼设计 dp，感受一下发现选的鲶鱼行如若干段上升序列和若干段下降序列，形式化的：定义一个基本上升结构为鲶鱼序列 $x_1,y_1,\dots,x_i,y_i$ 满足 $x_i \not = n-1$，对于任意 $1 \leq z \leq w \leq i$ 满足 $x_z \leq x_w,y_z < y_w$，定义一个基本下降结构为鲶鱼序列 $x_1,y_1,\dots,x_i,y_i$ 满足 $x_1 \not = 0$，对于任意 $1 \leq z \leq w \leq i$ 满足 $x_z \leq x_w,y_z > y_w$。

选择的鲶鱼一定行如若干基本上升结构和若干基本下降结构拼起来，并且需要满足基本上升结构结束后要空一列才能拼下一个结构，基本下降结构结束后可以紧挨着拼一个基本上升结构但是必须要空一个才能拼基本下降结构。考虑设计 $f_i,g_i$ 表示鲶鱼 $i$ 作为基本上升结构的结尾或者是基本基本下降结构的结尾能获得的最大代价，并且设计 $dp_i,z_i$ 表示从第 $i$ 列开始拼一个结构或者是基本上升结构，第 $[0,i)$ 列能产生的最大贡献，转移形如单点修改与查询区间 $\max$，线段树维护即可，时间复杂度 $O((n+m) \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int maxn = 1e5+114;
ll tr[maxn<<2][2];
void pushup(ll cur,int t){
    tr[cur][t]=max(tr[cur<<1][t],tr[cur<<1|1][t]);
}
void upd(ll cur,int lt,int rt,int pos,ll c,int t){
    if(lt==rt){
        tr[cur][t]=max(tr[cur][t],c);
        return ;
    }
    int mid=(lt+rt)>>1;
    if(pos<=mid) upd(cur<<1,lt,mid,pos,c,t);
    else upd(cur<<1|1,mid+1,rt,pos,c,t);
    pushup(cur,t);
}
ll ask(int cur,int lt,int rt,int l,int r,int t){
    if(rt<l||r<lt||r<l) return 0;
    if(l<=lt&&rt<=r) return tr[cur][t];
    int mid=(lt+rt)>>1;
    return max(ask(cur<<1,lt,mid,l,r,t),ask(cur<<1|1,mid+1,rt,l,r,t));
}
ll dp[maxn];//可以作为两种段的开始
ll z[maxn];//只能作为上升段的开始
vector< pair<int,int> > key[maxn];//(y,id)
ll f[maxn<<2],g[maxn<<2];
ll max_weights(int N, int M, vector<int> X, vector<int> Y, vector<int> W){
    for(int i=0;i<M;i++) key[X[i]].push_back({Y[i],i});
    for(int i=0;i<N;i++) sort(key[i].begin(),key[i].end());
    for(int i=0;i<N;i++){
        if(i>0){
            dp[i]=max(dp[i],dp[i-1]);
            z[i]=max(z[i],z[i-1]);
            dp[i]=max(dp[i],z[i-1]);
        }
        if(key[i].size()==0) continue;
        if(i+1!=N){
            //开一个上升段
            ll mx=max(dp[i],z[i]);
            for(int j=0;j<key[i].size();j++){
                int id=key[i][j].second;
                f[id]=max(f[id],mx+W[id]);
                f[id]=max(f[id],ask(1,0,N-1,0,Y[id],0)+W[id]);
                mx=max(mx,f[id]);
            }
            for(int j=0;j<key[i].size();j++){
                int id=key[i][j].second;
                if(Y[id]+1<N) upd(1,0,N-1,Y[id]+1,f[id],0);
            }
            dp[i+2]=max(dp[i+2],mx);
        }
        if(i!=0){
            //开一个下降段
            ll mx=dp[i];
            for(int j=(int)key[i].size()-1;j>=0;j--){
                int id=key[i][j].second;
                g[id]=max(g[id],mx+W[id]);
                g[id]=max(g[id],ask(1,0,N-1,Y[id],N-1,1)+W[id]);
                mx=max(mx,g[id]);
            }
            for(int j=(int)key[i].size()-1;j>=0;j--){
                int id=key[i][j].second;
                if(Y[id]-1>=0) upd(1,0,N-1,Y[id]-1,g[id],1);
            }
            z[i+1]=max(z[i+1],mx);
        }
    }
    ll ans=0;
    for(int i=0;i<M;i++) ans=max(ans,max(f[i],g[i]));
    return ans;
}
```
