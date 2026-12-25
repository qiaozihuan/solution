这是一道练习代码能力的好题。虽是数据结构题，但是码量与细节都跟大模拟相近了。

审题发现，假如要存下这么多点，空间肯定毫无悬念的爆掉。所以要考虑怎样正确计算。

可以发现每一次操作就是复制原树上以 $u$ 为根的子树再放到大树的一个节点下面，那我们就可以考虑维护这一整颗子树。具体来讲，就是将整颗子树作为一个节点来维护。那么我们就可以根据这个大树的构建过程，重新建出一棵树，这颗树上每个结点都是原树的一颗子树。这颗树的边权就是两个结点的子树的树根之间的距离。

假设操作完后，大树长这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/fho9bkn8.png)

那么这几个用圆圈出来的点就是我们构建的新树的结点。

令 $rt_i$ 表示第 $i$ 号大点的根是原树上的哪一个结点，那么树建出来就应该长这样:

![](https://cdn.luogu.com.cn/upload/image_hosting/zte1vkkq.png)

那么每次求 $\operatorname{LCA}$ 时，就只需要先跳跳到当前节点的根，再跳大点，最后再跳 $\operatorname{LCA}$ 上的大结点，就可以求出答案了。

还需注意一些细节，就是当一个大点为另一个大点的祖先时，在祖先的那个询问点不能先跳到所在结点的根，因为最终两点的 $\operatorname{LCA}$ 并不一定落在上面。

详见代码。

```
#include<bits/stdc++.h>
#define in inline
#define re register
#define int long long
using namespace std;
int read(){
	int x=0,f=1;
	char c;
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
	return x*f;
}
const int N=1e5+10,inf=2e18;
int n,m,q;
struct President_Tree{              //这个主席树是用来求当前结点在原树中的编号。 
    struct tree{
        int ls,rs,sum;
    }t[N*20];
    int top,rt[N];;
    int clone(int k){t[++top]=t[k];t[top].sum++;return top;}
    #define mid (l+r>>1)
    int upd(int k,int l,int r,int x){
        k=clone(k);
        if(l==r)return k;
        if(mid>=x)t[k].ls=upd(t[k].ls,l,mid,x);
        else t[k].rs=upd(t[k].rs,mid+1,r,x);
        return k;
    }
    int qry(int L,int R,int l,int r,int z){
        if(l==r)return l;
        int sum=t[t[R].ls].sum-t[t[L].ls].sum;
        if(sum>=z)return qry(t[L].ls,t[R].ls,l,mid,z);
        else return qry(t[L].rs,t[R].rs,mid+1,r,z-sum);
    }
    #undef mid
}PT;
struct Template_Tree{           //模板树的建立。 
    int siz[N],dep[N],dfn[N],num;
    int h[N],nex[N<<1],to[N<<1],tot;
    int f[N][19];
    void add(int x,int y){to[++tot]=y,nex[tot]=h[x],h[x]=tot;}
    void dfs(int u,int fa){
        dfn[u]=++num;
        PT.rt[num]=PT.upd(PT.rt[num-1],1,n,u);
        siz[u]=1;dep[u]=dep[fa]+1;f[u][0]=fa;
        for(int i=1;i<=18;i++)f[u][i]=f[f[u][i-1]][i-1];
        for(int i=h[u];i;i=nex[i]){
            int v=to[i];
            if(v==fa)continue;
            dfs(v,u);
            siz[u]+=siz[v];
        }
    }
    void build(){
        n=read(),m=read(),q=read();
        for(int i=1;i<n;i++){
            int x=read(),y=read();
            add(x,y),add(y,x);
        }
        dfs(1,0);
    }
    int lca(int x,int y){
        if(dep[x]<dep[y])swap(x,y);
        for(int i=18;i>=0;i--){
            if(dep[f[x][i]]>=dep[y])x=f[x][i];
            if(x==y)return x;
        }
        for(int i=18;i>=0;i--){
            if(f[x][i]!=f[y][i])x=f[x][i],y=f[y][i];
        }
        return f[x][0];
    }
    int get_path(int x,int y){
        int l=lca(x,y);
        return dep[x]+dep[y]-2*dep[l];
    }
    int qry(int x,int k){
        int l=dfn[x]-1,r=dfn[x]+siz[x]-1;
        return PT.qry(PT.rt[l],PT.rt[r],1,n,k);
    }
}TT;
struct big_tree{
    int siz[N],rt[N],TTfa[N];       // TTF 是被复制的点在大树中的父亲在原树中的编号。 
    int f[N][19],dep[N],sum[N];
    int h[N],nex[N<<1],to[N<<1],e[N<<1],tot;
    void add(int x,int y,int z){to[++tot]=y,nex[tot]=h[x],e[tot]=z,h[x]=tot;}
    int find_fa(int x,int r){return lower_bound(siz+1,siz+r+1,x)-siz;}          //找当前结点的所在的大点的编号。 
    int qry(int x,int y,int p){ 
        int fa=find_fa(y,p);y-=siz[fa-1];
        return TT.qry(x,y);
    }
    int get_id(int x){
        return qry(rt[find_fa(x,m)],x,m);       //找当前结点对应会原树中的结点的编号。 
    }
    void dfs(int u,int fa,int w){
        dep[u]=dep[fa]+1;f[u][0]=fa;sum[u]=sum[fa]+w;
        for(int i=1;i<=18;i++)f[u][i]=f[f[u][i-1]][i-1];
        for(int i=h[u];i;i=nex[i])dfs(to[i],u,e[i]);
    }
    void build(){
        m++;
        siz[1]=TT.siz[1];
        rt[1]=1;
        for(int i=2;i<=m;i++){
            int x=read(),y=read();
            rt[i]=x;
            siz[i]=siz[i-1]+TT.siz[rt[i]];
            int fa=find_fa(y,i);
            TTfa[i]=qry(rt[fa],y,i);
            add(fa,i,TT.get_path(TTfa[i],rt[fa])+1);
        }
        dfs(1,0,0);
    }
    int lca(int x,int y){
        if(find_fa(x,m)==find_fa(y,m))return TT.get_path(get_id(x),get_id(y));
        int ans=0;
        if(dep[find_fa(x,m)]<dep[find_fa(y,m)])swap(x,y);
        ans+=TT.get_path(get_id(x),rt[find_fa(x,m)]);x=find_fa(x,m);        //不能两个一下全跳到根。 
        int xx=x,yy;
        for(int i=18;i>=0;i--){
            if((dep[f[x][i]]>=dep[find_fa(y,m)]&&f[x][i]!=find_fa(y,m))||(dep[f[x][i]]>dep[find_fa(y,m)]))x=f[x][i];
        }
        if(f[x][0]==find_fa(y,m)){
            ans+=sum[xx]-sum[x]+1;
            ans+=TT.get_path(TTfa[x],get_id(y));
            return ans;
        }
        ans+=TT.get_path(get_id(y),rt[find_fa(y,m)]);y=find_fa(y,m);
        yy=y;
        for(int i=18;i>=0;i--){
            if(f[x][i]!=f[y][i])x=f[x][i],y=f[y][i];
        }
        ans+=sum[xx]-sum[x]+sum[yy]-sum[y]+2;
        ans+=TT.get_path(TTfa[x],TTfa[y]);
        return ans;
    }
}BT;
signed main(){
    TT.build();BT.build();
    while(q--){
        int x=read(),y=read();
        printf("%lld\n",BT.lca(x,y));
    }
    return 0;
}
```
