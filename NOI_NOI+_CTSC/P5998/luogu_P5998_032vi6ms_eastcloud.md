矩形并类似的问题先考虑转扫描线，我们扫描其中一维，再单独处理另外一维，且尝试在扫描线的过程中合并矩形。

如何快速找到和当前矩形可能合并在一起的矩形呢？一个想法是扫描到 $l$ 的时候加入，扫到 $r+1$ 的时候删除，但是这样我们没法简单地维护另外一维，你会发现若使用常见的数据结构我们就没办法处理删除操作。

既然如此我们就不考虑删除，直接加入并在另一维拉出来所有可能的矩形并尝试合并，我们对于另一维建立线段树，并将每个矩形的投影加入线段树，不难发现两个矩形相交的充要条件是插入其中一个矩形时存在一个经过的节点是插入另一个矩形时一个停止节点的父亲。

上面的条件只要在每个节点处维护它是那些矩形的经过节点和终止节点即可，现在的问题是有可能的矩形会很多，我们得简化一点状态。考虑把矩形按照第一维右端点从大到小的顺序插入，这样每个节点可能合并的就是节点存储的序列上的一个后缀，合并均摊是 $O(n)$ 的，不能合并直接 break 然后懒惰删除即可。

```cpp
#include<bits/stdc++.h>

#define ll long long
#define pi pair<int,int>
#define fi first
#define se second
#define cpy(x,y,s) memcpy(x,y,sizeof(x[0])*(s))
#define mem(x,v,s) memset(x,v,sizeof(x[0])*(s))
#define all(x) begin(x),end(x)
#define vi vector<int> 
#define arr array
#define pb push_back
#define mp make_pair

#define N 200005

using namespace std;

int read(){
    int x=0,f=1;char ch=getchar();
    while(ch<'0' || ch>'9')f=(ch=='-'?-1:f),ch=getchar();
    while(ch>='0' && ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
    return x*f;
}
void write(int x){
    if(x<0)x=-x,putchar('-');
    if(x/10)write(x/10);
    putchar(x%10+'0');
}

struct Node{
    int a,b,x,y;
    Node(int a=0,int b=0,int x=0,int y=0):a(a),b(b),x(x),y(y){}
    Node operator +(Node d){
        return Node(min(a,d.a),max(b,d.b),min(x,d.x),max(y,d.y));
    }
}c[N],f[N];

int X[N],Y[N],cntx,cnty;
int vis[N],cnt,flag=0;

bool inter(int x,int y){
    if(c[x].b>=c[y].a)return true;
    return false;
}

struct seg{
    int tot,ls[N<<1],rs[N<<1];
    vi vec[N<<1],vec2[N<<1];
    void build(int &x,int l=1,int r=200005){
        x=++tot;if(l==r)return;int mid=(l+r)>>1;
        build(ls[x],l,mid);build(rs[x],mid+1,r);
    }
    void update(int x,int L,int R,int v,int l=1,int r=200005){
        for(int i=vec[x].size()-1;i>=0;i--){
            int p=vec[x][i];
            if(vis[p]){vec[x].pop_back();continue;}
            if(!inter(p,v))break;
            vis[p]++;vec[x].pop_back();c[v]=c[v]+c[p];flag=1;
        }
        if(l>=L && r<=R){
            for(int i=vec2[x].size()-1;i>=0;i--){
                int p=vec2[x][i];
                if(vis[p]){vec2[x].pop_back();continue;}
                if(!inter(p,v))break;
                
                vis[p]++;vec2[x].pop_back();c[v]=c[v]+c[p];flag=1;
            }
            return;
        }
        int mid=(l+r)>>1;
        if(L<=mid)update(ls[x],L,R,v,l,mid);
        if(R>mid)update(rs[x],L,R,v,mid+1,r);
    }
    void insert(int x,int L,int R,int v,int l=1,int r=200005){
        if(l>=L && r<=R)return vec[x].push_back(v);
        int mid=(l+r)>>1;vec2[x].push_back(v);
        if(L<=mid)insert(ls[x],L,R,v,l,mid);
        if(R>mid)insert(rs[x],L,R,v,mid+1,r);
    }
}T;

bool cmp(Node x,Node y){
    if(x.a!=y.a)return x.a<y.a;
    if(x.b!=y.b)return x.b<y.b;
    if(x.x!=y.x)return x.x<y.x;
    return x.y<y.y;
}

int main(){
    #ifdef EAST_CLOUD
    freopen("a.in","r",stdin);
    freopen("a.out","w",stdout);
    #endif
    int n=read();

    for(int i=1;i<=n;i++){
        c[i].a=read()+1;c[i].b=read();c[i].x=read()+1;c[i].y=read();
        X[++cntx]=c[i].a;X[++cntx]=c[i].b;Y[++cnty]=c[i].x;Y[++cnty]=c[i].y;
    }
    sort(X+1,X+cntx+1);sort(Y+1,Y+cnty+1);
    cntx=unique(X+1,X+cntx+1)-X-1;cnty=unique(Y+1,Y+cnty+1)-Y-1;
    for(int i=1;i<=n;i++){
        c[i].a=lower_bound(X+1,X+cntx+1,c[i].a)-X;
        c[i].b=lower_bound(X+1,X+cntx+1,c[i].b)-X;
        c[i].x=lower_bound(Y+1,Y+cnty+1,c[i].x)-Y;
        c[i].y=lower_bound(Y+1,Y+cnty+1,c[i].y)-Y;
    }
    
    sort(c+1,c+n+1,[](Node x,Node y){return x.b<y.b;});
    int rt;T.build(rt);

    for(int i=1;i<=n;i++){
        do{
            flag=0;
            T.update(rt,c[i].x,c[i].y,i);
        }while(flag);
        T.insert(rt,c[i].x,c[i].y,i);
    }

    int res=0;
    for(int i=1;i<=n;i++){
        if(!vis[i])res++,f[++cnt]=c[i];
    }

    sort(f+1,f+cnt+1,cmp);
    write(res);putchar('\n');
    for(int i=1;i<=cnt;i++){
        write(X[f[i].a]-1);putchar(' ');
        write(X[f[i].b]);putchar(' ');
        write(Y[f[i].x]-1);putchar(' ');
        write(Y[f[i].y]);putchar('\n');
    }
}
```
