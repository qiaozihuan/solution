给一个常数巨大的做法。

我们先预处理如果要选取第 $i$ 个数，他至少左端点/右端点要取到多少，分别用 $l_i,r_i$ 表示。这个东西是好维护的，我们下面说明 $l_i$ 怎么求，$r_i$ 同理。首先 $l_i$ 至少要取到当前数从 $1$ 到 $i$ 第一次出现的位置，设其为 $L_{c_i}$，同时还要有 $l_i \le l_j$，$L_{c_i}\le j<i$。这个东西我们转换成单点修改，区间查询最值，显然可以用线段树维护。

接下来我们枚举区间的左端点，由于我们要求价值最小，仅枚举尽可能小的区间，我们不难注意到一个点 $i$ 可以作为左端点当且仅当 $l_i = i \: \land \: l_{r_i}=i$，我们找到所有左端点。同时注意到 $f_i\le f_{i+1}$，这说明如果一个区间覆盖了另一个区间，那么这个区间的价值必然大于被覆盖的区间，所以我们最后计算的时候再判断一下当前合法区间是否覆盖了其他合法区间，是的话跳过，不计算，否则暴力计算。由于区间不会相交，故每个点至多被计算一次，计算部分的复杂度是 $O(n)$ 的。

由于我已经把线段树写好了，判断一个区间是否覆盖了其他合法区间我也是用线段树写的，一共三遍线段树，常数巨大。当然，上述过程可以优化。总复杂度是 $O(n \log n)$。

```cpp
namespace Segment_tree{
    int tree[N<<2];
    void modify(int l,int r,int now,int x,int v){
        if(l==r){tree[now]=v;return ;}
        int mid=l+r>>1;
        if(x<=mid)modify(l,mid,now<<1,x,v);
        else modify(mid+1,r,now<<1|1,x,v);
        tree[now]=std::max(tree[now<<1],tree[now<<1|1]);
        return ;
    }
    int query(int l,int r,int now,int x,int y){
        if(l>=x&&r<=y)return tree[now];
        int mid=l+r>>1,re=0;
        if(x<=mid)re=query(l,mid,now<<1,x,y);
        if(y>mid)re=std::max(re,query(mid+1,r,now<<1|1,x,y));
        return re;
    }
    void modify2(int l,int r,int now,int x,int v){
        if(l==r){tree[now]=v;return ;}
        int mid=l+r>>1;
        if(x<=mid)modify2(l,mid,now<<1,x,v);
        else modify2(mid+1,r,now<<1|1,x,v);
        tree[now]=std::min(tree[now<<1],tree[now<<1|1]);
        return ;
    }
    int query2(int l,int r,int now,int x,int y){
        if(l>=x&&r<=y)return tree[now];
        int mid=l+r>>1,re=998244353;
        if(x<=mid)re=query2(l,mid,now<<1,x,y);
        if(y>mid)re=std::min(re,query2(mid+1,r,now<<1|1,x,y));
        return re;
    }
    void clear(int l,int r,int now){
        tree[now]=0;
        if(l==r)return ;
        int mid=l+r>>1;
        clear(l,mid,now<<1);
        clear(mid+1,r,now<<1|1);
    }
}
inline int read(){
    int x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9')x=x*10+ch-'0',ch=getchar();
    return x*f;
}
int n;
int c[N],R[N],r[N],L[N],l[N];
int v[N],f[N];
int main(){
//	freopen("interval.in","r",stdin);
//	freopen("interval.out","w",stdout);
    n=read();
    for(int i=1;i<=n;i++)
        c[i]=read();
    for(int i=1;i<=n;i++)
        v[i]=read();
    for(int i=1;i<=n;i++)
        f[i]=read();    


    for(int i=n;i>=1;i--){
        if(!R[c[i]])
            R[c[i]]=i,r[i]=i;
        else 
            r[i]=Segment_tree::query(1,n,1,i+1,R[c[i]]);
        Segment_tree::modify(1,n,1,i,r[i]);
    }
    Segment_tree::clear(1,n,1);
    for(int i=1;i<=n;i++){
        if(!L[c[i]])
            L[c[i]]=i,l[i]=i;
        else 
            l[i]=Segment_tree::query2(1,n,1,L[c[i]],i-1);
        Segment_tree::modify2(1,n,1,i,l[i]);
    }
    Segment_tree::clear(1,n,1);

    for(int i=1;i<=n;i++){
        if(l[i]!=i||l[r[i]]<i)continue;
        Segment_tree::modify(1,n,1,i,1);
    }


    int64 ans=58452113145555ll;
    for(int i=1;i<=n;i++){
        if(l[i]!=i||l[r[i]]<i)continue;
        if(r[i]==i){ans=std::min(ans,1ll*v[i]*f[1]);continue;}
        if(Segment_tree::query(1,n,1,i+1,r[i]))continue;
        int64 cnt=0;
        for(int j=i;j<=r[i];j++)
            cnt+=v[j]*f[j-i+1];
        ans=std::min(ans,cnt);
    }
    std::cout<<ans<<std::endl;
    return 0;
}
```
