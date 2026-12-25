这道题一眼看上去就不是很可做，怎么办？突然看到集合的数据范围 $c\le 4$。有了一点想法，又看到标签，想到了线段树分治。

因为这个集合的大小很小，也就是我们删除的边很少，我们很自然地想到不进行删边而是进行加边，而且也便于我们想到用并查集维护。那么我们对集合个数开一个线段树，发现这些操作可以区间执行，我们把每条边加入集合的线段树中，如果有集合删除了它我们就给它在这个集合的位置断开，然后就转换成了线段树分治模板题。

每个集合的每次删除操作相当于给线段树上多加一个操作区间，所以加的操作区间数量为 $m+ck$，而在线段树中挂着的总操作区间为 $(m+ck)\log k$，只进行按秩合并的并查集复杂度为 $O(\log n)$，所以总复杂度为 $O((m+ck)\log k\log n)$，可过。

具体细节看代码吧。我这里没有用标准的按秩合并，应该是一个更好理解版的？主要是这么写判联通也很方便。
### Code
```cpp
#define mid (l+r>>1)
const int N=1e5+5;
int n,m,k,fa[N],siz[N];
pair<int,int> e[N<<1];
vector<int>lim[N<<1],f[N<<2];
stack<int>S;
int find(int x){
    while(x^fa[x])x=fa[x];
    return x;
}
void add(int root,int l,int r,int x,int y,int id){
    if(x>y)return;
    if(x<=l&&r<=y)return f[root].push_back(id),void();
    if(mid>=x)add(root<<1,l,mid,x,y,id);
    if(mid<y)add(root<<1|1,mid+1,r,x,y,id);
}
inline void merge(int x,int y){
    if((x=find(x))==(y=find(y)))return;
    if(siz[x]>siz[y])swap(x,y);
    S.push(x),siz[y]+=siz[x],fa[x]=y;
}
void solve(int root,int l,int r){
    int las=S.size();
    for(int i:f[root])
        merge(e[i].first,e[i].second);
    if(siz[find(1)]==n)//如果并查集的大小为n说明联通了，不需要继续递归了
        for(int i=l;i<=r;i++)puts("Connected");
    else if(l==r)puts("Disconnected");
    else solve(root<<1,l,mid),solve(root<<1|1,mid+1,r);
    while(las^S.size())//回退，不管什么情况都要回退
        siz[fa[S.top()]]-=siz[S.top()],fa[S.top()]=S.top(),S.pop();
}
int main(){
    n=read(),m=read();
    for(int i=1;i<=n;i++)fa[i]=i,siz[i]=1;
    for(int i=1;i<=m;i++)
        e[i]={read(),read()},lim[i].push_back(0);//先给左边加上边界
    k=read();
    for(int i=1;i<=k;i++)
        for(int j=read(),x;j;--j)
            lim[x=read()].push_back(i);
    for(int i=1;i<=m;i++){
        lim[i].push_back(k+1);//最后给右边加上边界，减少特判
        for(int j=1;j<lim[i].size();j++)
            add(1,1,k,lim[i][j-1]+1,lim[i][j]-1,i);
    }
    solve(1,1,k);
    return 0;
}
```
