## P11513 [ROIR 2017] 培训 (Day 2) 题解

我们可以先求出树的 bfn 序，这样可以保证对于某个节点的某一层的全部节点的 bfn 序都是连续的方便我们操作。对于如何找到某个节点某一层的节点的 bfn 序的范围，我们可以再求出树的 dfn 序，再把树的每一层的所有节点的 dfn 序全部存起来。我们记录下来每个节点子树中的 dfn 序的起始和结尾，然后拿这个在目标层的 dfn 序中二分找到目标部分。求出我们查询的所有区间后，我们要去掉包含别人的区间以保证我们的时间复杂度，具体方法是把所有区间按左端点从大到小右端点从小到大排序，倒着做就好。

接着我们二分答案区间长度，按照类似滑动窗口的办法从头扫到尾去判断是否可以满足所有区间，一满足直接返回即可。

```
#include<bits/stdc++.h>
#define N 200005
using namespace std;
int n,head[N],tot,bfn[N],cntbfn,dfn[N],cntdfn,m,st[N],ed[N],rnk[N],dept[N],pos[N],cnt[N];
struct edge{int nxt,to;}e[N<<1];
struct node{int l,r;};
vector<node>b,a[N];
vector<int>dep[N]; 
void add(int u,int v){
    e[++tot].nxt=head[u];
    e[tot].to=v;
    head[u]=tot;
}
queue<int>q;
void bfs(){
    q.push(1);
    while(!q.empty()){
        int x=q.front();
        q.pop();
        bfn[x]=++cntbfn;
        for(int i=head[x];i;i=e[i].nxt)
            q.push(e[i].to);
    }
}
void dfs(int x,int fa,int depth){
    dfn[x]=++cntdfn;
    st[x]=dfn[x];
    ed[x]=dfn[x];
    dept[x]=depth;
    rnk[dfn[x]]=x;
    dep[depth].push_back(dfn[x]);
    for(int i=head[x];i;i=e[i].nxt)
        if(e[i].to!=fa){
            dfs(e[i].to,x,depth+1);
            ed[x]=max(ed[x],ed[e[i].to]);
        }
}
bool cmp(node a,node b){
    if(a.l!=b.l)return a.l<b.l;
    else return a.r>b.r;
}
node check(int mid){
    for(int i=1;i<=b.size();i++)
        cnt[i]=0;
    int res=0;
    for(int i=1;i<=n;i++){
        if(i<=mid){
            if(pos[bfn[i]]&&!cnt[pos[bfn[i]]])res++;
            cnt[pos[bfn[i]]]++;
        }else{
            if(pos[bfn[i]]&&!cnt[pos[bfn[i]]])res++;
            cnt[pos[bfn[i]]]++;
            if(pos[bfn[i-mid]]&&cnt[pos[bfn[i-mid]]]==1)res--;
            cnt[pos[bfn[i-mid]]]--;
        }
        if(i>=mid&&res==b.size()){
            return {i-mid+1,i};
        }
    }
    return {-1,-1};
}//
int main(){
    scanf("%d",&n);
    for(int i=2;i<=n;i++){
        int x;scanf("%d",&x);
        add(x,i);
    }
    bfs();
    dfs(1,0,1);
    scanf("%d",&m);
    for(int i=1;i<=n;i++)
        if(dep[i].size())
            sort(dep[i].begin(),dep[i].end());
    for(int i=1;i<=m;i++){
        int x,y;scanf("%d%d",&x,&y);
        y+=dept[x];
        int L=lower_bound(dep[y].begin(),dep[y].end(),st[x])-dep[y].begin();
        int R=upper_bound(dep[y].begin(),dep[y].end(),ed[x])-dep[y].begin();
        R--;
        a[y].push_back(node{bfn[rnk[dep[y][L]]],bfn[rnk[dep[y][R]]]});
    }
    int mn=1e9;
    for(int i=1;i<=n;i++)
        if(a[i].size()){
            sort(a[i].begin(),a[i].end(),cmp);
            int mn=1e9;
            for(int j=a[i].size()-1;j>=0;j--)
                if(a[i][j].r<mn){
                    b.push_back(node{a[i][j].l,a[i][j].r});
                    mn=a[i][j].r;
                }
        }
    sort(b.begin(),b.end(),cmp);
    for(int i=0;i<b.size();i++) 
        for(int j=b[i].l;j<=b[i].r;j++)
            pos[j]=i+1;
    int l=1,r=n;
    node ans;
    while(l<r){
        int mid=l+r>>1;
        node tmp=check(mid);
        if(tmp.l!=-1)r=mid,ans=tmp;
        else l=mid+1;
    }
    printf("%d %d\n",ans.l,ans.r);
}
```
