某机构 CSP-S 摸你赛 T2，赛时没有场切。

这里提供一个 BIT + 倍增做法。

首先，由原题 BST 的限制我们可以想到~~平衡树~~中序遍历。

这里记节点 $u$ 的中序遍历编号为 $d_u$，以 $u$ 为根的子树对应的 $d$ 值构成区间 $[l_u,r_u]$，$v_u$ 表示 $d$ 值为 $u$ 的结点的权值。

这时，以 $u$ 为根的子树是 BST 当且仅当区间 $[l_u,r_u]$ 的 $v$ 值不降。

这部分可以用 BIT 维护，维护 $v_i$ 是否大于 $v_{i+1}$，限制被转化为在 BIT 上区间 $[l_u,r_u)$ 的和为 $0$。

此时，单点修改只会在 BIT 上影响位置 $i-1$，$i$，直接暴力改即可。

接下来就只需要统计答案了。

发现如果以 $u$ 为根的子树是 BST，则以 $u$ 的子节点为根的子树也是 BST，同时修改 $u$ 的点权相当于更新 $u$ 到根的路径上的点是否是 BST。

依此，我们可以通过倍增找到 $u$ 到根的路径上离根最近，且满足以该节点为根的子树是 BST 的节点 $v$。

这样就可以维护 ans，初始的 ans 可以 $O(n)$ 预处理，每次修改时先清空从 $x$ 到根的路径上的贡献（上文 $u$，$v$ 距离），然后更新 BIT，最后加上从 $x$ 到根的路径上的贡献即可。

复杂度 $O(n+q\log^2n)$。

NOIP 2024 RP++

代码：


```cpp
#include<bits/stdc++.h>
#define gc getchar
using namespace std;
const int N=2e5+10;
int mx[N],mn[N];bool isb[N];
struct tree{
    int ls,rs,fa,vl;
}T[N];
int n,q;
void pu(int x){
    mx[x]=T[x].vl;mn[x]=T[x].vl;
    mx[x]=max(mx[x],max(mx[T[x].ls],mx[T[x].rs]));
    mn[x]=min(mn[x],min(mn[T[x].ls],mn[T[x].rs]));
}int cnt=0,tot=0;
void dete(int x){
    if(isb[x]) cnt--;isb[x]=0;
    if(mx[T[x].ls]<=T[x].vl&&T[x].vl<=mn[T[x].rs]&&isb[T[x].ls]&&isb[T[x].rs]) cnt++,isb[x]=1;
}int dfn[N],val[N],lp[N],rp[N],fa[N][22];
void dfs(int x){
    if(!x) return ;
    fa[x][0]=T[x].fa;
    for(int i=1;i<=18;i++){
        fa[x][i]=fa[fa[x][i-1]][i-1];
        //cout<<x<<' '<<i<<' '<<fa[x][i]<<endl;
    }
    lp[x]=tot+1;
    dfs(T[x].ls);
    dfn[x]=++tot;
    dfs(T[x].rs);
    rp[x]=tot;
    pu(x);dete(x);
}struct BIT{
    int T[N];
    #define lb(x) (x&(-x))
    void upd(int x,int v){
        for(int i=x;i<=n;i+=lb(i)) T[i]+=v;
    }int qry(int x){
        int res=0;
        for(int i=x;i>0;i-=lb(i)) res+=T[i];
        return res;
    }
    #undef lb
}bit;
bool chk(int x){
    if(x==0) return 0;
    if(bit.qry(rp[x]-1)-bit.qry(lp[x]-1)>0) return 0;
    else return 1;
}void upd(int x,int op){
    int res=0;
    if(!chk(x)) return ;
    res++;
    for(int i=18;i>=0;i--){
        if(chk(fa[x][i])){
            x=fa[x][i];res+=1<<i;
        }
    }if(op==0) cnt-=res;else cnt+=res;
}inline int read(){
    int t=0,f=1;char ch=gc();
    while(!(ch>='0'&&ch<='9')){
        if(ch=='-') f=-1;ch=gc();
    }while(ch>='0'&&ch<='9') t=t*10+ch-'0',ch=gc();
    return t*f;
}
int main(){
    n=read(),q=read();
    for(int i=1;i<=n;i++){
        int l=read(),r=read();
        T[i].ls=l;T[i].rs=r;
        if(l!=0) T[l].fa=i;
        if(r!=0) T[r].fa=i;
    }for(int i=1;i<=n;i++) T[i].vl=read();
    mn[0]=0x3f3f3f3f,mx[0]=0;isb[0]=1;
    dfs(1);
    for(int i=1;i<=n;i++) val[dfn[i]]=T[i].vl;
    for(int i=1;i<n;i++) if(val[i]>val[i+1]) bit.upd(i,1);
    while(q--){
        int x=read(),v=read();
        T[x].vl=v;upd(x,0);
        //for(int i=1;i<=n;i++) cout<<val[i]<<' ';cout<<endl;
        //for(int i=1;i<n;i++) cout<<(bit.qry(i)-bit.qry(i-1))<<' ';cout<<endl;
        //cout<<cnt<<endl;
        val[dfn[x]]=v;
        if(dfn[x]>1){
            if(bit.qry(dfn[x]-1)-bit.qry(dfn[x]-2)>0){
                bit.upd(dfn[x]-1,-1);
            }if(val[dfn[x]-1]>val[dfn[x]]) bit.upd(dfn[x]-1,1);
        }if(dfn[x]+1<=n){
            if(bit.qry(dfn[x])-bit.qry(dfn[x]-1)>0){
                bit.upd(dfn[x],-1);
            }if(val[dfn[x]]>val[dfn[x]+1]) bit.upd(dfn[x],1);
        }
        int now=x;upd(x,1);
        //for(int i=1;i<=n;i++) cout<<isb[i]<<' ';
        printf("%d\n",cnt);
    }
    return 0;
}
```
