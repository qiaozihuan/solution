显然存在方案为，用 $a$ 最大的猫猫 $st$ 把能打的都打了。存在更优方案当且仅当可以把这 $st$ 也打掉。

如果存在一只打不掉的猫猫能打掉 $st$ 显然是最好的。否则，考虑找到一只原先会被打掉的猫猫，满足可以打掉 $st$ 并且存在打不掉的猫猫可以打掉他。否则，继续同理找更多的保留猫猫。

记打不掉的猫猫中最大的 $a$ 为 $a_0$，那么接下来尝试找到若干只原先会被打掉的猫猫拉链，满足 $a_i\ge b_{i+1}$，最后一只猫猫即为 $st$。

注意力惊人到能拿来拉链的猫猫必然满足 $a_i>b_i$，否则没有贡献。因此我们可以将其视作区间 $(b_i,a_i]$，存在方案仅当完全覆盖 $(a_0,b_{st}]$。

```cpp
const int N=4e5+5,V=1.6e6+5;

int n,q;
int a[N],b[N];
grheap<tuple<int,int,int>> pq;
struct{int j,c,d;}qs[N];
int xv[V],xc;

namespace s0{
    multiset<pii> st[V];
    pii dat[V<<2];int cnt[V<<2];
    void add(int k,int v,int x=1,int l=1,int r=xc){
        if(l==r)return st[k].insert({a[v],v}),dat[x]=*st[k].rbegin(),++cnt[x],void();
        int m=l+r>>1;k<=m?add(k,v,x<<1,l,m):add(k,v,x<<1|1,m+1,r);
        dat[x]=max(dat[x<<1],dat[x<<1|1]);cnt[x]=cnt[x<<1]+cnt[x<<1|1];
    }
    void del(int k,int v,int x=1,int l=1,int r=xc){
        if(l==r)return st[k].erase(st[k].lower_bound({a[v],v})),dat[x]=st[k].size()?*st[k].rbegin():pii{0,0},--cnt[x],void();
        int m=l+r>>1;k<=m?del(k,v,x<<1,l,m):del(k,v,x<<1|1,m+1,r);
        dat[x]=max(dat[x<<1],dat[x<<1|1]);cnt[x]=cnt[x<<1]+cnt[x<<1|1];
    }
    pii query(int lq,int rq,int x=1,int l=1,int r=xc){
        if(lq>rq)return {0,0};
        if(lq<=l&&r<=rq)return dat[x];
        int m=l+r>>1;pii res={0,0};
        if(lq<=m)chmax(res,query(lq,rq,x<<1,l,m));
        if(m<rq)chmax(res,query(lq,rq,x<<1|1,m+1,r));
        return res;
    }
    int qcnt(int lq,int rq,int x=1,int l=1,int r=xc){
        if(lq<=l&&r<=rq)return cnt[x];
        int m=l+r>>1,res=0;
        if(lq<=m)res+=qcnt(lq,rq,x<<1,l,m);
        if(m<rq)res+=qcnt(lq,rq,x<<1|1,m+1,r);
        return res;
    }
}
namespace s1{
    int dat[V<<2],laz[V<<2];
    il void push(int x){
        dat[x<<1]+=laz[x],dat[x<<1|1]+=laz[x];
        laz[x<<1]+=laz[x],laz[x<<1|1]+=laz[x];
        laz[x]=0;
    }
    void modify(int lq,int rq,int v,int x=1,int l=1,int r=xc){
        if(lq<=l&&r<=rq)return dat[x]+=v,laz[x]+=v,void();
        int m=l+r>>1;push(x);
        if(lq<=m)modify(lq,rq,v,x<<1,l,m);
        if(m<rq)modify(lq,rq,v,x<<1|1,m+1,r);
        dat[x]=min(dat[x<<1],dat[x<<1|1]);
    }
    int query(int lq,int rq,int x=1,int l=1,int r=xc){
        if(lq<=l&&r<=rq)return dat[x];
        int m=l+r>>1,res=inf;push(x);
        if(lq<=m)chmin(res,query(lq,rq,x<<1,l,m));
        if(m<rq)chmin(res,query(lq,rq,x<<1|1,m+1,r));
        return res;
    }
}

void INIT(){}
void MAIN(){
	read(n,q);
    rep(i,1,n)read(a[i],b[i]),xv[++xc]=a[i],xv[++xc]=b[i];
    rep(i,1,q)read(qs[i].j,qs[i].c,qs[i].d),xv[++xc]=qs[i].c,xv[++xc]=qs[i].d;
    sort(xv+1,xv+1+xc),xc=unique(xv+1,xv+1+xc)-xv-1;
    rep(i,1,n)a[i]=lower_bound(xv+1,xv+1+xc,a[i])-xv,b[i]=lower_bound(xv+1,xv+1+xc,b[i])-xv;
    rep(i,1,q)qs[i].c=lower_bound(xv+1,xv+1+xc,qs[i].c)-xv,qs[i].d=lower_bound(xv+1,xv+1+xc,qs[i].d)-xv;
    rep(i,1,n)s0::add(b[i],i),pq.push(a[i],-b[i],i);
    rep(i,1,n)if(a[i]>b[i])s1::modify(b[i]+1,a[i],1);
    auto [av,bv,st]=pq.top();s0::del(b[st],st);
    int ct=s0::qcnt(1,a[st]),be=s0::query(a[st]+1,xc).sec;
    put(n-ct-[&](){
        if(!be)return 0;if(a[be]>=b[st])return 1;
        if(a[be]>b[be])s1::modify(b[be]+1,a[be],-1);
        if(a[st]>b[st])s1::modify(b[st]+1,a[st],-1);
        int res=!!s1::query(a[be]+1,b[st]);
        if(a[be]>b[be])s1::modify(b[be]+1,a[be],1);
        if(a[st]>b[st])s1::modify(b[st]+1,a[st],1);
        return res;
    }());s0::add(b[st],st);
    rep(i,1,q){
        auto [j,c,d]=qs[i];
        s0::del(b[j],j);if(a[j]>b[j])s1::modify(b[j]+1,a[j],-1);
        a[j]=c,b[j]=d;pq.push(a[j],-b[j],j);
        s0::add(b[j],j);if(a[j]>b[j])s1::modify(b[j]+1,a[j],1);
        while(1){auto [av,bv,st]=pq.top();if(av!=a[st]||bv!=-b[st])pq.pop();else break;}
        auto [av,bv,st]=pq.top();s0::del(b[st],st);
        int ct=s0::qcnt(1,a[st]),be=s0::query(a[st]+1,xc).sec;
        put(n-ct-[&](){
            if(!be)return 0;if(a[be]>=b[st])return 1;
            if(a[be]>b[be])s1::modify(b[be]+1,a[be],-1);
            if(a[st]>b[st])s1::modify(b[st]+1,a[st],-1);
            int res=!!s1::query(a[be]+1,b[st]);
            if(a[be]>b[be])s1::modify(b[be]+1,a[be],1);
            if(a[st]>b[st])s1::modify(b[st]+1,a[st],1);
            return res;
        }());s0::add(b[st],st);
    }
}
```
