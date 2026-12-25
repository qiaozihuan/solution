暴力是显然的，我们只需要对于 $m$ 个数，每个数维护 $nxt$ 从当前位置开始往后第一个这个数的位置，那么枚举左端点 $i$，这里给答案的贡献就是 $\max(nxt_j)-i+1$。

我们考虑优化这个暴力，也就是想办法维护这个 $\max(nxt_i)$。

把每个位置看做一个集合，你修改一个数可以看做删除原来的数再插入新的数，容易发现插入一个数对答案肯定没坏处，删除一个数对答案肯定没好处，但是我们要求的是 $\max(nxt_j)$，如果我们操作过后有一个 $nxt_j$ 变小，我们不好统计他的贡献，删除的话直接找到我的影响范围，把他们和下一个点取 $\max$ 就好了，这是好维护的。

所以我们想到把这个东西写成线段树分治，把插入拍掉，来考虑删除操作，用主席树随便维护一下就行了。

然后你空间爆了。

一个比较常用的优化方法是记录你下去的时候有多少个节点，回溯上来的时候直接把下面新加的节点全割掉，然后空间就够了。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,q;
int a[100005];
int lst[100005];
struct node{
    int lt,rt,id,val;
};
vector<node> usr;

int ans[100005];
bool Tag[100005];
multiset<int> T[100005];

class tzkTree{
    public:
    int R[100005<<5];
    int Min[100005<<5];
    int Tag[100005<<5];
    int ans[100005<<5];
    int lson[100005<<5];
    int rson[100005<<5];
    int rt[100005<<3];
    int tot;
    void pushup(int cur,int lt,int rt){
        ans[cur]=min(ans[lson[cur]],ans[rson[cur]]);
        R[cur]=max(R[lson[cur]],R[rson[cur]]);
        Min[cur]=min(Min[lson[cur]],Min[rson[cur]]);
        return;
    }
    void build(int &cur,int lt,int rt,int nxt[]){
        if(!cur)cur=++tot;
        if(lt==rt){
            R[cur]=nxt[lt];
            Min[cur]=nxt[lt];
            ans[cur]=nxt[lt]-lt+1;
            return;
        }
        int mid=lt+rt>>1;
        build(lson[cur],lt,mid,nxt);
        build(rson[cur],mid+1,rt,nxt);
        pushup(cur,lt,rt);
        return;
    }
    void addtag(int &cur,int lt,int rt,int val){
        Tag[cur]=val;
        ans[cur]=val-rt+1;
        Min[cur]=val;
        R[cur]=val;
        return;
    }
    void pushdown(int cur,int lt,int rt){
        if(!Tag[cur])return;
        int mid=lt+rt>>1;
        addtag(lson[cur],lt,mid,Tag[cur]),addtag(rson[cur],mid+1,rt,Tag[cur]);
        Tag[cur]=0;
    }
    void update(int pre,int &cur,int lt,int rt,int qx,int qy,int val){
        if(tot>(100000<<9))assert(0);
        if(!lson[cur]){
            lson[cur]=lson[pre];
            
        }
        if(!rson[cur])rson[cur]=rson[pre];
        if(lt>qy||rt<qx)return;
        if(Min[cur]>=val)return;
        if(lt>=qx&&rt<=qy){
            if(R[cur]<=val)return addtag(cur,lt,rt,val);
        }
        tot++;
        R[tot]=R[lson[cur]];
        Min[tot]=Min[lson[cur]];
        ans[tot]=ans[lson[cur]];
        Tag[tot]=Tag[lson[cur]];
        lson[tot]=lson[lson[cur]];
        rson[tot]=rson[lson[cur]];
        lson[cur]=tot;
        tot++;
        R[tot]=R[rson[cur]];
        Min[tot]=Min[rson[cur]];
        ans[tot]=ans[rson[cur]];
        Tag[tot]=Tag[rson[cur]];
        lson[tot]=lson[rson[cur]];
        rson[tot]=rson[rson[cur]];
        rson[cur]=tot;
        //
        pushdown(cur,lt,rt);
        int mid=lt+rt>>1;
        update(lson[pre],lson[cur],lt,mid,qx,qy,val);
        update(rson[pre],rson[cur],mid+1,rt,qx,qy,val);
        pushup(cur,lt,rt);
    }
}Q;

class SegTree{
    public:
    vector<pair<int,int> > del[100005<<2];
    void insert(int cur,int lt,int rt,int qx,int qy,pair<int,int> val){
        if(lt>qy||rt<qx)return;
        if(lt>=qx&&rt<=qy)return del[cur].push_back(val),void();
        int mid=lt+rt>>1;
        insert(cur<<1,lt,mid,qx,qy,val),insert(cur<<1|1,mid+1,rt,qx,qy,val);
        return;
    }
    int done=1;
    void query(int cur,int lt,int rt,int p){
        done++;
        Q.rt[done]=++Q.tot;
        Q.Tag[Q.rt[done]]=Q.Tag[Q.rt[p]];
        Q.ans[Q.rt[done]]=Q.ans[Q.rt[p]];
        Q.Min[Q.rt[done]]=Q.Min[Q.rt[p]];
        Q.R[Q.rt[done]]=Q.R[Q.rt[p]];
        Q.lson[Q.rt[done]]=Q.lson[Q.rt[p]];
        Q.rson[Q.rt[done]]=Q.rson[Q.rt[p]];
        for(int i=0;i<del[cur].size();i++){
            int now=del[cur][i].first;
            int val=del[cur][i].second;
            T[val].erase(T[val].find(now));
            int nxt;
            if(T[val].lower_bound(now)==T[val].end()){
                nxt=-1;
            }
            else{
                nxt=*T[val].lower_bound(now);
            }
            int pre;
            if((T[val].lower_bound(now))==T[val].begin()){
                pre=-1;
            }
            else{
                pre=*--T[val].lower_bound(now);
            }
            if(now==1)pre=0;
            if(pre==-1)pre=0;
            if(nxt==-1)nxt=1e9;
            Q.update(Q.rt[p],Q.rt[done],1,n,pre+1,now,nxt);
        }
        if(lt==rt){
            ans[lt]=Q.ans[Q.rt[done]];
            for(int i=0;i<del[cur].size();i++){
                int now=del[cur][i].first;
                T[del[cur][i].second].insert(now);
            }
            return;
        }
        int nd=done;
        int mid=lt+rt>>1;
        int Dt=Q.tot;
        query(cur<<1,lt,mid,nd);
        Q.tot=Dt;
        query(cur<<1|1,mid+1,rt,nd);
        Q.tot=Dt;
        for(int i=0;i<del[cur].size();i++){
            int now=del[cur][i].first;
            T[del[cur][i].second].insert(now);
        }
        return;
    }
}P;
int nxt[100005];
int swp[100005];
vector<int> need[100005];
int main(){
    Q.ans[0]=1e9;
    scanf("%d%d%d",&n,&m,&q);
    for(int i=1;i<=n;i++){
        scanf("%d",&a[i]);
        T[a[i]].insert(i);
        lst[i]=0;
        need[i].push_back(a[i]);
    }
    for(int i=1;i<=q;i++){
        int opt;
        int x,y;
        scanf("%d",&opt);
        if(opt==1){
            scanf("%d%d",&x,&y);
            usr.push_back(node{lst[x],i-1,x,a[x]});
            lst[x]=i;
            a[x]=y;
            T[y].insert(x);
            need[x].push_back(y);
        }
        else{
            Tag[i]=true;
        }
    }
    for(int i=1;i<=n;i++){
        usr.push_back(node{lst[i],q,i,a[i]});
    }
    for(int i=0;i<usr.size();i++){
        if(usr[i].lt>0){
            P.insert(1,0,q,0,usr[i].lt-1,make_pair(usr[i].id,usr[i].val));
        }
        if(usr[i].rt<q){
            P.insert(1,0,q,usr[i].rt+1,q,make_pair(usr[i].id,usr[i].val));
        }
    }
    for(int i=1;i<=m;i++)nxt[i]=1e9;
    for(int i=n;i>=1;i--){
        for(int j=0;j<need[i].size();j++){
            swp[i]=max(nxt[need[i][j]],swp[i]);
            nxt[need[i][j]]=i;
        }
        nxt[a[i]]=i;
    }
    int N=0;
    for(int i=1;i<=m;i++){
        N=max(N,nxt[i]);
    }
    for(int i=1;i<=n;i++){
        nxt[i]=N;
        N=max(N,swp[i]);
    }
    Q.build(Q.rt[1],1,n,nxt);
    P.query(1,0,q,1);
    for(int i=1;i<=q;i++){
        if(Tag[i]){
            if(ans[i]>n){
                puts("-1");
            }
            else{
                printf("%d\n",ans[i]);
            }
        }
    }
    return 0;
}
/*

*/
```
