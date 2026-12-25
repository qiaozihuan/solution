Upd：重写文字说明。

---

注意到是否存在方案可以直接上扩展域并查集，开五倍域分别代表五种属性，然后按照图来连边，如果出现自己连向自己的冲突情况就倒闭。

支持回退历史版本，果断的不考虑可持久化，既然可以离线那我们建操作树做。

在操作树上 dfs 的时候需要支持加边删边，果断的不考虑大数据结构，既然还是可以离线那我们跑线段树分治。

于是离线两遍就做完了。

时间复杂度 $O(n\log^2n)$。

```cpp
#include<bits/stdc++.h>
#define N 100005
using namespace std;
struct udsu{
    int fa[(N*5)+5];
    int siz[(N*5)+5];
    struct fish{
        int x,fa;
    };
    stack<fish>st;
    void init(){
        for(int i=1;i<=N*5;i++)
        fa[i]=i,siz[i]=1;
        st=stack<fish>();
    }
    udsu(){init();}
    int find(int x){
        while(x!=fa[x])x=fa[x];
        return x;
    }
    void merge(int x,int y){
        x=find(x),y=find(y);
        if(x==y){
            st.push({-1,-1});
            return;
        }
        if(siz[x]<siz[y])swap(x,y);
        st.push({y,x});
        siz[x]+=siz[y];
        fa[y]=x;
    }
    bool undo(){
        if(st.empty())return 0;
        if(st.top().x==-1){
            st.pop();
            return 1;
        }
        fish flc=st.top();
        siz[flc.fa]-=siz[flc.x];
        fa[flc.x]=flc.x;
        st.pop();
        return 1;
    }
    bool undo(int t){
        t*=5;
        while(t--)
        if(!undo()){
            return 0;
        }
        return 1;
    }
    bool is(int x,int y){
        return find(x)==find(y);
    }
    void clear(){
        if(st.size()<N)while(undo());
        else init();
    }
    void merge(int op,int u,int v){
        for(int i=0;i<=4;i++)
        merge(u+N*i,v+N*((i+op)%5));
        return;
    }
}dsu;
struct fish{
    int op,u,v;
};
struct que{
    int op,u,v,id;
    bool use;
}q[N],rtq[N<<1];
vector<int>optr[N];
struct in{
    int op;
    int u,v,l,r;
};
vector<in>QWQ;
int tim;
map<pair<int,pair<int,int>>,int>L;
map<pair<int,pair<int,int>>,int>cnt;
void dfs(int x){
    tim++;
    rtq[tim]=q[x];
    pair<int,pair<int,int>>flc={q[x].op-(q[x].op>2?2:0),{q[x].u,q[x].v}};
    if(q[x].op<=2){
        cnt[flc]++;
        if(cnt[flc]==1)L[flc]=tim;
    }else{
        if(cnt[flc]==1)
        QWQ.push_back({q[x].op-2,q[x].u,q[x].v,L[flc],tim-1});
        cnt[flc]--;
    }
    for(int i:optr[x])dfs(i);
    tim++;
    if(q[x].op>2){
        cnt[flc]++;
        if(cnt[flc]==1)L[flc]=tim;
    }else{
        if(cnt[flc]==1)
        QWQ.push_back({q[x].op,q[x].u,q[x].v,L[flc],tim-1});
        cnt[flc]--;
    }
}
vector<fish>tr[N<<3];
void add(int x,int l,int r,int L,int R,fish v){
    if(L<=l&&r<=R){
        tr[x].push_back(v);
        return;
    }
    int mid=(l+r)>>1;
    if(L<=mid)add(x<<1,l,mid,L,R,v);
    if(mid<R)add(x<<1|1,mid+1,r,L,R,v);
}
bool ans[N];
bool ok(int x){
    map<int,int>pwp;
    for(int i=0;i<=4;i++)
    pwp[dsu.find(x+i*N)]=1;
    return pwp.size()==5;
}
void qry(int x,int l,int r,bool qwq=1){
    for(fish i:tr[x]){
        dsu.merge(i.op,i.u,i.v);
        qwq&=ok(i.u);
    }
    if(l==r){
        if(rtq[l].use)
        ans[rtq[l].id]=qwq;
    }else{
        int mid=(l+r)>>1;
        qry(x<<1,l,mid,qwq);
        qry(x<<1|1,mid+1,r,qwq);
    }
    dsu.undo(tr[x].size());
}
int main(){
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        int k;
        cin>>k;
        optr[k].push_back(i);
        cin>>q[i].op;
        if(q[i].op==1||q[i].op==2){
            cin>>q[i].u>>q[i].v;
        }else{
            int x;
            cin>>x;
            q[i]=q[x];
            q[i].op+=2;
        }
        q[i].id=i;
        q[i].use=1;
    }
    for(int i:optr[0])
    dfs(i);
    for(in i:QWQ)
    add(1,1,tim,i.l,i.r,{i.op,i.u,i.v});
    qry(1,1,tim);
    for(int i=1;i<=m;i++)
    if(ans[i])puts("excited");
    else puts("naive");
    return 0;
}
// 捡来的棒子在地上画来画去。
// 直线和曲线，点和面，那些纹路藉由各种部件复杂地缠绕在一块。
// 如果当一幅画来评价并命名，画名应该是「用螺丝钉与齿轮构成的大量面条」吧。
```
