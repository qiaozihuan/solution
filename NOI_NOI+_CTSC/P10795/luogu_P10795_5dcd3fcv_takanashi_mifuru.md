看这个形式容易发现和 $t$ 很相关，我们按 $t$ 从大到小排序，容易发现我们只需要统计我们当前所属联通块的路径的贡献。

那我们把 $v$ 插进权值线段树里面然后做一个线段树合并就可以了，注意这个东西有方向，别乱去重，还有记得用并查集存储联通块节点存储位置。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n;
struct node{
    int t,v,id;
    bool friend operator < (const node &a,const node &b){
        return a.t<b.t;
    }
}A[100005];
vector<int> ljb[100005];
int rnk[100005];
class SegTree{
    public:
    int rt[100005];
    int lson[100005<<5];
    int rson[100005<<5];
    int Tree[100005<<5];
    int tot;
    void pushup(int cur){
        return Tree[cur]=Tree[lson[cur]]+Tree[rson[cur]],void();
    }
    void insert(int &cur,int lt,int rt,int Q,int x){
        if(lt>Q||rt<Q)return;
        if(!cur)cur=++tot;
        if(lt==rt)return Tree[cur]=x,void();
        int mid=lt+rt>>1;
        insert(lson[cur],lt,mid,Q,x),insert(rson[cur],mid+1,rt,Q,x);
        pushup(cur);
        return;
    }
    int merge(int x,int y,int lt,int rt){
        if(!x||!y)return x|y;
        if(lt==rt){
            Tree[x]+=Tree[y];
            return x;
        }
        int mid=lt+rt>>1;
        lson[x]=merge(lson[x],lson[y],lt,mid);
        rson[x]=merge(rson[x],rson[y],mid+1,rt);
        pushup(x);
        return x;
    }
    int query(int cur,int lt,int rt,int qx,int qy){
        if(lt>qy||rt<qx)return 0;
        if(!cur)return 0;
        if(lt>=qx&&rt<=qy)return Tree[cur];
        int mid=lt+rt>>1;
        return query(lson[cur],lt,mid,qx,qy)+query(rson[cur],mid+1,rt,qx,qy);
    }
}P;
int father[100005];
int find(int x){
    return father[x]==x?x:father[x]=find(father[x]);
}
signed main(){
    scanf("%lld",&n);
    for(int i=1;i<=n;i++){
        scanf("%lld",&A[i].t);
        rnk[i]=A[i].t;
        A[i].id=i;
    }
    for(int i=1;i<=n;i++){
        scanf("%lld",&A[i].v);
    }
    for(int i=1;i<=n;i++){
        P.insert(P.rt[i],1,1e9,A[i].v,1);
        father[i]=i;
    }
    for(int i=1;i<n;i++){
        int u,v;
        scanf("%lld%lld",&u,&v);
        ljb[u].push_back(v);
        ljb[v].push_back(u);
    }
    sort(A+1,A+1+n);
    int ans=0;
    for(int i=n;i>=1;i--){
        int sum=1;
        int now=find(A[i].id);
        for(int j=0;j<ljb[A[i].id].size();j++){
            int v=ljb[A[i].id][j];
            if(rnk[v]<A[i].t)continue;
            v=find(v);
            sum+=(P.query(P.rt[now],1,1e9,A[i].v,1e9)*P.query(P.rt[v],1,1e9,1,A[i].v)+
            P.query(P.rt[now],1,1e9,1,A[i].v)*P.query(P.rt[v],1,1e9,A[i].v,1e9));
            P.rt[now]=P.merge(P.rt[now],P.rt[v],1,1e9);
            father[v]=now;
        }
        ans+=(sum)*A[i].id;
    }
    printf("%lld\n",ans);
    return 0;
}
```
