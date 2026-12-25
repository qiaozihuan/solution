场上不会的喵喵提。以下称 博 为 A，奕 为 B。

有关博弈的转化是，对于一个区间 $[l,r]$ 内所有 B 点 $i$ 的 $a_i$，都可以被 $[i+1,r]$ 内 A 点的 $a_i$ 异或表示出来。

此时已经可以对每个区间暴力线性基做了，时间复杂度 $O(n^2w+qn)$。

考虑优化，首先对于所有 $b_r=1$ 的区间 $[l,r]$，一定可以对答案造成贡献。

分析性质我们发现，当右端点固定时，关于左端点一定是前一段不合法后一段合法，分界点在从右向左第一个不能被表示的 B 点，不妨设右端点 $x$ 向左第一个不合法点为 $p_x$；同理对于每一个 B 点，向后也一定是先有一段不合法，再有一段合法。

所以如果我们能快速找到每一个 B 点 $i$ 向后最后一个不能将其表示出的位置 $j$，那么对于 $x\in [i+1,j]$，$p_x=\max(p_x,i)$；而只要能求出所有 $p_i$，我们就可以在询问的时候从左向右扫询问右端点 $r$，移动后将 $[l,p_i] +1$，再查询询问即可。

前者可以考虑，从右向左维护线性基，并对于线性基内的每个位置维护一个时间戳，插入时保持在序列中较靠前的元素保留在时间戳内，B 点在线性基内查的时候将查到的每个线性基元素的时间戳取 max，向前一个位置即为最后一个不能将其表示的位置。求出这个之后从前向后对每个 B 点对应区间作线段覆盖即可。

最终时间复杂度 $O(nw+(n+q)\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
using ul=unsigned long long;
using ui=unsigned int;
const int N=5e5+5;
const int V=60;
const int Q=1500005;
int n,q;
ul tp;
ul a[N];
ui ans[Q];
char b[N];
struct Query{
    int l,id;
    Query (int l=0,int id=0)
        :l(l),id(id){}
};
vector<Query> qu[N];
struct XXJ{
    ul c[V];
    int ti[V];
    void add(ul x,int id){
        for (int i=V-1;i>=0;i--){
            if (!((x>>i)&1)) continue;
            if (!c[i]){
                c[i]=x,ti[i]=id;
                return;
            }else if (ti[i]>id) swap(c[i],x),swap(ti[i],id);
            x^=c[i];
        }
    } 
    int query(ul x){
        int maxn=0;
        for (int i=V-1;i>=0;i--){
            if (!((x>>i)&1)) continue;
            if (!c[i]) return -1;
            x^=c[i],maxn=max(maxn,ti[i]);
        }
        return maxn;
    }
}X;
struct SegTree{
    int maxn[N<<2],lz[N<<2];
    void pushdown(int i){
        if (lz[i]){
            maxn[i<<1]=max(maxn[i<<1],lz[i]),lz[i<<1]=max(lz[i<<1],lz[i]);
            maxn[i<<1|1]=max(maxn[i<<1|1],lz[i]),lz[i<<1|1]=max(lz[i<<1|1],lz[i]);
            lz[i]=0;
        }
    }
    void pushup(int i){
        maxn[i]=max(maxn[i<<1],maxn[i<<1|1]);
    }
    void modify(int i,int l,int r,int ql,int qr,int k){
        if (ql<=l&&r<=qr){
            maxn[i]=max(k,maxn[i]),lz[i]=max(k,lz[i]);
            return;
        }
        pushdown(i);
        int mid=l+r>>1;
        if (ql<=mid) modify(i<<1,l,mid,ql,qr,k);
        if (mid<qr) modify(i<<1|1,mid+1,r,ql,qr,k);
        pushup(i);
    }
    int query(int i,int l,int r,int pos){
        if (l==r) return maxn[i];
        int mid=l+r>>1;
        pushdown(i);
        if (pos<=mid) return query(i<<1,l,mid,pos);
        return query(i<<1|1,mid+1,r,pos);
    }
}T1;
struct SegTree2{
    ui sum[N<<2],lz[N<<2];
    int len[N<<2];
    void build(int i,int l,int r){
        len[i]=r-l+1;
        if (l==r) return;
        int mid=l+r>>1;
        build(i<<1,l,mid);
        build(i<<1|1,mid+1,r);
    }
    void pushdown(int i){
        if (lz[i]){
            lz[i<<1]+=lz[i],lz[i<<1|1]+=lz[i];
            sum[i<<1]+=lz[i]*len[i<<1],sum[i<<1|1]+=lz[i]*len[i<<1|1];
            lz[i]=0;
        }
    }
    void pushup(int i){
        sum[i]=sum[i<<1]+sum[i<<1|1];
    }
    void add(int i,int l,int r,int ql,int qr,ui k){
        if (ql<=l&&r<=qr){
            sum[i]+=k*len[i],lz[i]+=k;
            return;
        }
        pushdown(i);
        int mid=l+r>>1;
        if (ql<=mid) add(i<<1,l,mid,ql,qr,k);
        if (mid<qr) add(i<<1|1,mid+1,r,ql,qr,k);
        pushup(i);
    }
    ui query(int i,int l,int r,int ql,int qr){
        if (ql<=l&&r<=qr) return sum[i];
        pushdown(i);
        int mid=l+r>>1;
        if (qr<=mid) return query(i<<1,l,mid,ql,qr);
        if (mid<ql) return query(i<<1|1,mid+1,r,ql,qr);
        return query(i<<1,l,mid,ql,qr)+query(i<<1|1,mid+1,r,ql,qr);
    }
}T2;
ll read(){
    ll w=0,f=1;
    char ch=getchar();
    while (ch>'9'||ch<'0') {
        if (ch=='-') f=-1;
        ch=getchar();
    }
    while (ch>='0'&&ch<='9') {
        w=(w<<3)+(w<<1)+(ch^48);
        ch=getchar();
    }
    return w*f;
}

ul Sd,Cnt;
ul Rd(){Sd^=Sd<<19,Sd^=Sd>>12,Sd^=Sd<<29;return Sd^=++Cnt;}
void GetA(ul &a){a=Rd()%((1ull<<60)-2)+1;}
void GetLR(int &l,int &r){
    l=Rd()%n+1,r=Rd()%n+1;
    if (l>r) swap(l,r);
}
void init(){
    n=read(),q=read(),tp=read();
    scanf("%s",b+1);
    if (tp==0){
        for (int i=1;i<=n;i++) a[i]=read();
        for (int i=1;i<=q;i++){
            int l=read(),r=read();
            qu[r].push_back(Query(l,i));
        }
    }else{
        Sd=tp,Cnt=0;
        for (int i=1;i<=n;i++) GetA(a[i]);//,cout<<a[i]<<" ";puts("");
        for (int i=1;i<=q;i++){
            int l,r;
            GetLR(l,r);
            // cout<<l<<" "<<r<<"\n";
            qu[r].push_back(Query(l,i));
        }
    }
}

int main(){
#ifndef ONLINE_JUDGE
    freopen("in.in","r",stdin);
    freopen("out.out","w",stdout);
#endif
	init();
    for (int i=n;i>=1;i--){
        if (b[i]=='0') X.add(a[i],i);
        else{
            int now=X.query(a[i]);
            if (now==-1) T1.modify(1,1,n,i+1,n,i);
            else if (now>i+1) T1.modify(1,1,n,i+1,now-1,i);
        }
    }
    T2.build(1,1,n);
    for (int i=1;i<=n;i++){
        // cout<<"\\-=-------------"<<i<<"------------\n";
        if (b[i]=='1') T2.add(1,1,n,1,i,1);//,cout<<1<<" "<<i<<"\n";
        else{
            int now=T1.query(1,1,n,i);
            if (now) T2.add(1,1,n,1,now,1);//,cout<<1<<" "<<now<<"\n";
        }
        int len=qu[i].size();
        for (int j=0;j<len;j++)
            ans[qu[i][j].id]=T2.query(1,1,n,qu[i][j].l,i);
    }
    if (!tp) for (int i=1;i<=q;i++) cout<<ans[i]<<'\n';
    else{
        ui anss=0;
        for (int i=1;i<=q;i++) anss^=ans[i]*i;
        cout<<anss<<"\n";
    }
    return 0;
}
```
