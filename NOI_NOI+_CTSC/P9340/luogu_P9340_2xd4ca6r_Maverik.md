### statement

给出一颗 $n$ 个节点的树，和一个长度为 $m$ 的序列 $a$，$q$ 次询问包含 $a_{l\cdots r}$ 中所有节点的最小联通块大小。 $n,m,q\le 10^5$

### solution

经过一些转化，加入一个点的贡献仅与以 dfs 序为关键字的前驱后继有关，考虑莫队，和秃子酋长一样拿链表回滚一下就好了，有点细节，代码只有不几行。

时间复杂度 $O(n\sqrt n)$。

### code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=2e5+10;
int n,m,Q,a[maxn],ans[maxn],st[maxn][20],dep[maxn],dfn[maxn],mp[maxn],POS,key[maxn],Pos,unk[maxn];
vector<int>e[maxn];
inline void dfs(int x,int fa)
{
    dep[x]=dep[fa]+1,dfn[++POS]=x,mp[x]=POS,key[x]=++Pos,unk[Pos]=x;
    for(auto y:e[x]) if(y!=fa) dfs(y,x),dfn[++POS]=x;
}
inline int lca(int l,int r)
{
    l=mp[l],r=mp[r]; if(l>r) swap(l,r); int t=__lg(r-l+1);
    return (dep[st[l][t]]<dep[st[r-(1<<t)+1][t]])?st[l][t]:st[r-(1<<t)+1][t];
}
inline int dis(int x,int y){return dep[x]+dep[y]-2*dep[lca(x,y)];}
int buc[maxn],Cur,recbuc[maxn],bl[maxn],L[maxn],R[maxn],blen,bnum;
struct Ques{int l,r,id;}q[maxn];
struct List
{
    int nxt[maxn],pre[maxn],head,tail;
    inline void init()
    {
        for(int i=1,prev=0;i<=n;i++) if(buc[i])
        { 
            if(!head) {head=tail=i,prev=i;continue;}
            pre[i]=prev,nxt[prev]=i,tail=i,Cur+=dis(unk[prev],unk[i]),prev=i;
        }
        Cur+=dis(unk[head],unk[tail]);
    }
    inline void del(int x)
    {
        int Pre=pre[x],Nxt=nxt[x]; if(!Pre && !Nxt) head=tail=0,Cur=0;
        if(Pre && Nxt) Cur+=dis(unk[Pre],unk[Nxt])-dis(unk[Nxt],unk[x])-dis(unk[Pre],unk[x]);
        if(!Pre&& Nxt) Cur+=dis(unk[Nxt],unk[tail])-dis(unk[x],unk[Nxt])-dis(unk[x],unk[tail]),head=Nxt;
        if(Pre &&!Nxt) Cur+=dis(unk[Pre],unk[head])-dis(unk[x],unk[Pre])-dis(unk[x],unk[head]),tail=Pre;
        nxt[Pre]=Nxt,pre[Nxt]=Pre;
    }
    inline void add(int x)
    {if(!head)head=tail=x;if(pre[x]==tail)tail=x;if(nxt[x]==head)head=x;nxt[pre[x]]=pre[nxt[x]]=x;}
}lst,tmp;
inline void solve()
{
    cin>>n>>m>>Q;
    for(int i=1,x,y;i<n;i++) cin>>x>>y,e[x].push_back(y),e[y].push_back(x);
    for(int i=1;i<=m;i++) cin>>a[i];
    for(int i=1,l,r;i<=Q;i++) cin>>l>>r,q[i]={l,r,i};
    dfs(1,0);for(int i=1;i<=POS;i++) st[i][0]=dfn[i];
    for(int j=1;j<=__lg(POS);j++) for(int i=1;i+(1<<j)-1<=POS;i++)
        st[i][j]=(dep[st[i][j-1]]<dep[st[i+(1<<(j-1))][j-1]])?st[i][j-1]:st[i+(1<<(j-1))][j-1];
    blen=sqrt(m),bnum=ceil(1.0*m/blen);
    for(int i=1;i<=bnum;i++) L[i]=R[i-1]+1,R[i]=min(L[i]+blen-1,m);
    for(int i=1;i<=bnum;i++) for(int j=L[i];j<=R[i];j++) bl[j]=i;
    sort(q+1,q+Q+1,[](const Ques&A,const Ques&B){return bl[A.l]==bl[B.l]?A.r>B.r:A.l<B.l;});
    for(int i=1;i<=m;i++) buc[key[a[i]]]++; lst.init();
    for(int i=1,l=1,r=m,pos=1,rec,old;i<=bnum && pos<=Q;i++)
    {
        while(l<L[i]){buc[key[a[l]]]--;if(!buc[key[a[l]]])lst.del(key[a[l]]);l++;}
        rec=Cur,tmp=lst; for(int i=1;i<=n;i++) recbuc[i]=buc[i];
        while(bl[q[pos].l]==i)
        {
            while(r>q[pos].r){buc[key[a[r]]]--;if(!buc[key[a[r]]])lst.del(key[a[r]]);r--;} old=Cur;
            while(l<q[pos].l){buc[key[a[l]]]--;if(!buc[key[a[l]]])lst.del(key[a[l]]);l++;} ans[q[pos].id]=Cur;
            while(L[i]<l){l--;if(!buc[key[a[l]]]) lst.add(key[a[l]]);buc[key[a[l]]]++;} Cur=old,pos++;
        } Cur=rec,lst=tmp,r=m; for(int i=1;i<=n;i++) buc[i]=recbuc[i];
    }
    for(int i=1;i<=Q;i++) cout<<ans[i]/2+1<<'\n';
}
signed main(){ios::sync_with_stdio(false);cin.tie(NULL);solve();}
```
