简单题。

---

考虑我们本质上是花费 $cost_i$ 来获取一个左下方矩形的所有贡献。

不妨把所有矩形按照右边界排序，从右往左做 dp。$f_{i,j}$ 表示 $x$ 坐标为 $i$ 时我们能覆盖 $y$ 坐标 $\le j$ 的那部分点，加入矩形的时候改变状态中的第二维并计算代价，贡献根据状态计算就好了。

考虑压缩状态数。注意到我们的选法一定类似一个阶梯的形状，换句话说，如果我们选了一个 $(a_i,b_i)$，我们不会如果要选 $a_j<a_i$，那么必须满足 $b_j>b_i$，否则肯定是没用的。据此我们可以把第二维状态删掉，因为每次的 $j$ 其实就是上一个选中矩形的 $y$ 坐标。

设 $f_i$ 表示上一个使用的矩形是 $i$，可以写出转移：

$$
f_i\gets \max(\max\limits_{a_j\ge a_i\land b_j\le b_i}\{f_j+\sum\limits_{c_k\in(a_i,a_j]\land d_k\le b_j}profit_k\},0)-cost_i
$$

最后的答案就是 $\max(\max \{f_i+\sum\limits_{c_k\le a_i\land d_k\le b_i}profit_k\},0)$。

直接做复杂度是 $\mathcal O(n^2m)$，可以获得 $0$ 分。

注意到 $\sum\limits_{c_k\le a_i\land d_k\le b_i}profit_k$ 是一个简单的二维偏序，我们可以记作 $s_i$。

不妨套路地把它带回转移当中做补集转化（下面忽略外面的常数）：

$$
f_i\gets \max\limits_{a_j\ge a_i\land b_j\le b_i}\{f_j+s_j-\sum\limits_{c_k\le a_i\land d_k\le b_j}profit_k\}
$$

注意到 $b_j\le b_i$ 是不必要的限制，因为我们如果选了一个比上一个矩形更矮的矩形，只会让 dp 以为现在的高度受到新矩形更严格的限制，而这是不优的。于是不合法不优，我们可以直接删去这个限制。

不妨按照 $a$ 从大到小排序，那么我们的转移是：

$$
f_i\gets \max\limits_{j<i}\{f_j+s_j-\sum\limits_{c_k\le a_i\land d_k\le b_j}profit_k\}
$$

考虑套路地把 $f_j+s_j$ 放到对应 $b_j$ 的位置，并取 $\max$ 记作 $F_{b_j}$，维护一个 $G_j$ 表示当前的 $\sum\limits_{c_k\le a_i\land d_k\le j}profit_k$，那么转移实际上是：

$$
f_i\gets \max\{F_j+G_j\}
$$

这就很明确了。dp 过程中，每次 $i$ 向后移动，会导致某个 $k$ 不满足 $c_k\le a_i$，在 $G$ 上产生一个后缀加法。而 $F$ 上始终只有单点取 $\max$。故用线段树就可以简单维护了。

时间复杂度 $\mathcal O(n\log n)$。

```cpp
int n,m;
struct knife{
    int a,b,cst;
    bool operator<(const knife &p) const{
        return a>p.a;
    }
} k[N];
ll dp[N];
int c[N],d[N],pro[N];
ll sum[N];
vector <int> ofl[N];
vector <int> lsh;
#define mid (l+r>>1)
struct sgt{
    ll maxn[N<<4];
    ll lzy[N<<4];
    ll a[N<<4],b[N<<4];
    void pushup(int p){
        maxn[p]=max(maxn[p<<1],maxn[p<<1|1]);
    }
    void pushdown(int p){
        if(lzy[p]){
            maxn[p<<1]+=lzy[p];
            a[p<<1]+=lzy[p];
            maxn[p<<1|1]+=lzy[p];
            a[p<<1|1]+=lzy[p];
            lzy[p<<1]+=lzy[p],lzy[p<<1|1]+=lzy[p];
            lzy[p]=0;
        }
    }
    void build(int p,int l,int r){
        lzy[p]=a[p]=0;
        if(l==r) return b[p]=-1e18,maxn[p]=-1e18,void();
        build(p<<1,l,mid);
        build(p<<1|1,mid+1,r);
        pushup(p);
    }
    void modify(int p,int l,int r,int ml,int mr,int x){
        if(ml<=l&&r<=mr){
            lzy[p]+=x;
            a[p]+=x;
            maxn[p]+=x;
            return;
        }
        pushdown(p);
        if(ml<=mid) modify(p<<1,l,mid,ml,mr,x);
        if(mid<mr) modify(p<<1|1,mid+1,r,ml,mr,x);
        pushup(p);
    }
    void insert(int p,int l,int r,int d,ll x){
        if(l==r){
            maxn[p]=a[p]+max(b[p],x);
            b[p]=max(b[p],x);
            return;
        }
        pushdown(p);
        if(d<=mid) insert(p<<1,l,mid,d,x);
        else insert(p<<1|1,mid+1,r,d,x);
        pushup(p);
    }
} T;
struct BIT{
    ll k[N<<1];
    void add(int p,ll x){
        while(p<=n+m){
            k[p]+=x;
            p+=lowbit(p);
        }
    }
    ll ask(int p){
        ll ans=0;
        while(p){
            ans+=k[p];
            p-=lowbit(p);
        }
        return ans;
    }
} T2;
#undef mid
int main(){
#ifdef Ltp
    freopen("hack.txt","r",stdin);
    freopen("out.txt","w",stdout);
#endif
    ios::sync_with_stdio(false);
    cin>>n>>m;
    fr1(i,1,n) cin>>k[i].a>>k[i].b>>k[i].cst,lsh.pb(k[i].b);
    fr1(i,1,m){
        cin>>c[i]>>d[i]>>pro[i];
        lsh.pb(d[i]);
    }
    sort(lsh.begin(),lsh.end());
    lsh.resize(unique(lsh.begin(),lsh.end())-lsh.begin());
    fr1(i,1,n) k[i].b=lower_bound(lsh.begin(),lsh.end(),k[i].b)-lsh.begin()+1;
    fr1(i,1,m) d[i]=lower_bound(lsh.begin(),lsh.end(),d[i])-lsh.begin()+1;
    sort(k+1,k+n+1);
    T.build(1,1,n+m);
    fr1(i,1,m){
        int it=upper_bound(k+1,k+n+1,(knife){c[i],0,0})-k;
        it--;
        if(it){
            ofl[it].pb(i);
            T.modify(1,1,n+m,d[i],n+m,-pro[i]);
            T2.add(d[i],pro[i]);
        }
    }
    fr1(i,1,n){
        sum[i]=T2.ask(k[i].b);
        for(auto j:ofl[i]) T2.add(d[j],-pro[j]);
    }
    memset(dp,-0x3f,sizeof dp);
    fr1(i,1,n){
        // dp[i]=0;
        // fr1(j,1,i-1){
        //     ll pr=0;
        //     fr1(l,1,m) pr+=(c[l]<=k[i].a&&d[l]<=k[j].b?pro[l]:0);
        //     dp[i]=max(dp[i],dp[j]+sum[j]-pr);
        // }
        // dp[i]-=k[i].cst;
        dp[i]=max(T.maxn[1],0ll)-k[i].cst;
        for(auto j:ofl[i]){
            T.modify(1,1,n+m,d[j],n+m,pro[j]);
            //delete j
        }
        T.insert(1,1,n+m,k[i].b,dp[i]+sum[i]);
    }
    ll ans=0;
    fr1(i,1,n) ans=max(ans,dp[i]+sum[i]);
    cout<<ans<<'\n';
    ET;
}
//ALL FOR Zhang Junhao.
```
