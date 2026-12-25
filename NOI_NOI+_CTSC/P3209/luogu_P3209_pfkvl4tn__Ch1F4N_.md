先说结论，可以 $O(T n \log n)$。

前面的转换比较简单所以略去，问题转换为两个区间如果严格相交则连边，判定图是否为二分图，考虑使用线段树优化建图。

考虑对所有线段做扫描线，你需要支持往一个位置插入一个颜色，删除一个颜色以及将一个区间内的颜色合并到一个新颜色上。

考虑势能线段树一下，对于每个区间按照没有颜色，只有一种颜色，有多种颜色分类，然后对于将区间内的颜色合并的操作，线段上递归到所有只有一种颜色或者没有颜色的节点，只有一种颜色的节点就把这种颜色与指定的颜色合并再对节点的子树打上一个将有颜色的节点替换为指定的颜色标记，没有颜色的节点递归到了就直接返回。对于叶子处的加删颜色，考虑用两个 multiset 维护已经被合并到其他颜色的颜色（显然只会合并到一种其他的颜色上，相当于保留最后一次颜色替换标记）和未被合并到其他颜色的颜色即可。由于一次插入或者删除只会导致 $O(\log n)$ 个点后面有可能需要暴力处理，所以复杂度是 $O(T n \log n)$ 的。

具体实现可以见代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e5+114;
int tag[maxn<<2];//区间覆盖标记
//tag 标记不会对于没有颜色的区间生效
int e[maxn<<2];//区间内是否只有一种颜色 e[i]=-1 存在势能需要暴力合并 e[i]=0 没有颜色
multiset<int> cover[maxn<<2],S[maxn<<2];//叶子上已经被覆盖的颜色集合和没有被覆盖的颜色集合
void pushup(int cur){
    if(e[cur<<1]==-1||e[cur<<1|1]==-1) e[cur]=-1;
    else if(e[cur<<1]==0) e[cur]=e[cur<<1|1];
    else if(e[cur<<1|1]==0) e[cur]=e[cur<<1];
    else if(e[cur<<1]==e[cur<<1|1]) e[cur]=e[cur<<1];
    else e[cur]=-1;
}
int fa[maxn<<1];
int found(int u){
    return fa[u]=(fa[u]==u?u:found(fa[u]));
}
void pushdown(int cur){
    if(tag[cur]!=0){
        if(e[cur<<1]!=0){
            tag[cur<<1]=tag[cur];
            e[cur<<1]=tag[cur];            
        }
        if(e[cur<<1|1]!=0){
            tag[cur<<1|1]=tag[cur];
            e[cur<<1|1]=tag[cur];            
        }
        tag[cur]=0;
    }
}//下传过程中不会有颜色合并的问题，因为颜色在打标记的时候已经合并了
void ins(int cur,int lt,int rt,int pos,int c){
    if(lt==rt){
        S[cur].insert(c);
        e[cur]=-1;//直接加势能
        return ;
    }
    int mid=(lt+rt)>>1;
    pushdown(cur);
    if(pos<=mid) ins(cur<<1,lt,mid,pos,c);
    else ins(cur<<1|1,mid+1,rt,pos,c);
    pushup(cur);
}
void del(int cur,int lt,int rt,int pos,int c){
    if(lt==rt){
        e[cur]=-1;//直接加势能
        if(cover[cur].find(c)!=cover[cur].end()){
            cover[cur].erase(cover[cur].find(c));
        }else{
            S[cur].erase(S[cur].find(c));
        }
        if(S[cur].size()+cover[cur].size()==0) e[cur]=0;
        return ;
    }
    int mid=(lt+rt)>>1;
    pushdown(cur);
    if(pos<=mid) del(cur<<1,lt,mid,pos,c);
    else del(cur<<1|1,mid+1,rt,pos,c);
    pushup(cur);
}
void merge(int cur,int lt,int rt,int l,int r,int c){
    if(rt<l||r<lt) return ;
    if(e[cur]==0) return ;//没有颜色直接返回
    if(lt==rt){
        //叶子处暴力
        e[cur]=tag[cur]=c;
        //cover[cur] 中已经被合并为一个，随便取一个合并即可
        if(cover[cur].size()>0){
            fa[found(*cover[cur].begin())]=found(c);
        }        
        for(int x:S[cur]){
            fa[found(x)]=found(c);
            cover[cur].insert(x);
        }
        S[cur].clear();
        return ;
    }
    if(l<=lt&&rt<=r&&e[cur]!=-1){
        fa[found(e[cur])]=found(c);
        e[cur]=c;//覆盖颜色，保证可以将暴力处理过的点的势能清空
        tag[cur]=c;//tag[cur] 已经与 e[cur] 合并过
        return ;
    }
    int mid=(lt+rt)>>1;
    pushdown(cur);
    merge(cur<<1,lt,mid,l,r,c);
    merge(cur<<1|1,mid+1,rt,l,r,c);
    pushup(cur);
}
void build(int cur,int lt,int rt){
    tag[cur]=e[cur]=0;
    cover[cur].clear(),S[cur].clear();
    if(lt==rt) return ;
    int mid=(lt+rt)>>1;
    build(cur<<1,lt,mid);
    build(cur<<1|1,mid+1,rt);
}
int rk[maxn];
int U[maxn],V[maxn];
int n,m;
vector< pair<int,int> > Ins[maxn],Del[maxn];//(pos,c)
void work(){
    cin>>n>>m;
    for(int i=1;i<=m;i++) cin>>U[i]>>V[i];
    for(int i=1;i<=n;i++){
        int x;
        cin>>x;
        rk[x]=i;
    }
    for(int i=1;i<=m;i++){
        fa[i]=i,fa[i+m]=i+m;
        U[i]=rk[U[i]],V[i]=rk[V[i]];
        if(U[i]!=V[i]){
            if(U[i]>V[i]) swap(U[i],V[i]);
            Ins[U[i]].push_back({V[i],i});
            Del[V[i]].push_back({V[i],i});
        }
    }
    //merge 是 [m+1,2m] ins 是 [1,m]
    build(1,1,n);
    for(int i=1;i<=n;i++){
        for(pair<int,int> now:Del[i]){
            del(1,1,n,now.first,now.second);
        }
        for(pair<int,int> now:Ins[i]){
            merge(1,1,n,1,now.first-1,now.second+m);
        }
        for(pair<int,int> now:Ins[i]){
            ins(1,1,n,now.first,now.second);
        }
    }
    //merge 是 [1,m] ins 是 [m+1,2m]
    build(1,1,n);
    for(int i=1;i<=n;i++){
        for(pair<int,int> now:Del[i]){
            del(1,1,n,now.first,now.second+m);
        }
        for(pair<int,int> now:Ins[i]){
            merge(1,1,n,1,now.first-1,now.second);
        }
        for(pair<int,int> now:Ins[i]){
            ins(1,1,n,now.first,now.second+m);
        }
    }
    for(int i=1;i<=n;i++) Ins[i].clear(),Del[i].clear();
    for(int i=1;i<=m;i++){
        if(found(i)==found(i+m)){
            cout<<"NO\n";
            return ;
        }
    }
    cout<<"YES\n";
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int t;
    cin>>t;
    while(t--) work();
    return 0;
}
```
