首先会一个 $O(n^2)$ 做法，枚举 $l$，然后枚举 $x$，计算后缀 $x$ 和后缀 $x+l$ 的 LCP 长度 $len$，用 $\lfloor\frac{len+l}{l}\rfloor$ 更新答案。

换一个思路，我们考虑枚举 LCP，然后枚举这个串所有相邻两个出现位置 $x,x+l$，显然只需要最小化这个 $l$ 即可。考虑 SAM，一个等价类中显然只需要取最长串作为 LCP，我们考虑快速维护相邻两项的最小间距。

考虑主席树合并，我们维护区间内部最小间距、区间最左侧点和区间最右侧点即可。输出方案的话再维护一个区间最小间距产生位置即可。

```cpp
namespace SAM{
    const int N=5e4+5,A=2;
    int n,rt[N<<1];
    struct PST{
        int cnt,ls[N*40],rs[N*40];
        struct node{
            pii dat={inf,0};int ld=0,rd=0;
        }dat[N*40];
        node Merge(node a,node b){
            node c;
            c.dat=min(a.dat,b.dat);
            c.ld=a.ld?a.ld:b.ld;
            c.rd=b.rd?b.rd:a.rd;
            if(a.rd&&b.ld)chmin(c.dat,pii({b.ld-a.rd,b.ld}));
            return c;
        }
        void modify(int k,int &x,int l=1,int r=n){
            x=++cnt;
            if(l==r)return dat[x]={{inf,l},l,l},void();
            int m=l+r>>1;
            if(k<=m)modify(k,ls[x],l,m);
            else modify(k,rs[x],m+1,r);
            dat[x]=Merge(dat[ls[x]],dat[rs[x]]);
        }
        int merge(int x1,int x2){
            if(!x1||!x2)return x1+x2;
            int x=++cnt;
            ls[x]=merge(ls[x1],ls[x2]);
            rs[x]=merge(rs[x1],rs[x2]);
            dat[x]=Merge(dat[ls[x]],dat[rs[x]]);
            return x;
        }
        node query(int lq,int rq,int x,int l=1,int r=n){
            if(!x)return node();
            if(lq<=l&&r<=rq)return dat[x];
            int m=l+r>>1;
            if(rq<=m)return query(lq,rq,ls[x],l,m);
            if(m<lq)return query(lq,rq,rs[x],m+1,r);
            return Merge(query(lq,rq,ls[x],l,m),query(lq,rq,rs[x],m+1,r));
        }
    }pst;
    int cnt=1,lst=1,nxt[N<<1][A],link[N<<1],len[N<<1],plc[N];
    void extend(int c,int id){
        int p=lst,np=lst=++cnt;pst.modify(id,rt[np]);plc[id]=np;
        len[np]=len[p]+1;
        for(;p&&!nxt[p][c];p=link[p])nxt[p][c]=np;
        if(!p){link[np]=1;return;}
        int q=nxt[p][c];
        if(len[q]==len[p]+1){link[np]=q;return;}
        int nq=++cnt;
        memcpy(nxt[nq],nxt[q],sizeof nxt[q]),link[nq]=link[q];
        len[nq]=len[p]+1,link[np]=link[q]=nq;
        for(;p&&nxt[p][c]==q;p=link[p])nxt[p][c]=nq;
    }
    vec<int> G[N<<1];
    void dfs(int x){
        for(auto y:G[x])dfs(y),rt[x]=pst.merge(rt[x],rt[y]);
    }
    void build(string s){
        n=s.size();
        rep(i,1,cnt)memset(nxt[i],0,sizeof nxt[i]);cnt=lst=1;
        int it=0;for(auto c:s)extend(c-'a',++it);
        rep(i,2,cnt)G[link[i]].pub(i);
        dfs(1);
    }
}using namespace SAM;

void INIT(){}
void MAIN(){
    int n;string s;char ch;
    cin>>n;rep(i,1,n)cin>>ch,s+=ch;build(s);
    int ansk=0,ansl=0,ansp;
    rep(i,2,cnt){
        auto [l,p]=pst.dat[rt[i]].dat;
        int k=(len[i]+l)/l;
        if(k>ansk)ansk=k,ansl=l,ansp=p-l*k+1;
    }
    put(ansk),put(ansl),put(ansp);
}
```
