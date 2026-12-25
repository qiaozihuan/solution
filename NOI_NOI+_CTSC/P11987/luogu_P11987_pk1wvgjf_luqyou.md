## 思路

假设我们固定了起点 $s$，然后我们在 $s$ 处断环，记某种颜色 $c$ 第一、二次出现的位置为 $p_{c,0}$ 和 $p_{c,1}$。

那么对于颜色 $a,b$，不能同时收集到集邮卡 $(a,b)$ 和 $(b,a)$ 当且仅当 $p_{a,0} < p_{a,1} < p_{b,0} < p_{b,1}$ 或 $p_{b,0} < p_{b,1} < p_{a,0} < p_{a,1}$。

那么我们就可以转化贡献，在每种颜色第一次出现的位置去统计其后缀有多少个颜色已经出现两次（即有多少个第二次出现的位置）。此时若把第一次出现看做 $0$，第二次出现看做 $1$，发现答案即为子序列 $01$ 的数量。而交换相邻两个最多能够使得该数量 $+1$（同理逆序对）。

所以我们就有了一个 $O(nq)$ 的做法：考虑枚举起点 $i$，记以 $i$ 为起点断环成链的 $01$ 子序列数为 $s_i$。则在 $i$ 处出发，交换 $k$ 次的答案就是 $\min(n^2,s_i+k)$，所以询问 $K$ 的答案即为 $\min c_i + \max(0,X \times (K - s_i))$。

接下来我们分别来降低询问和预处理的复杂度。

对于询问，我们可以离线排序并将所有位置按照 $s_i$ 排序，然后分段处理贡献中的 $\max$。

我们可以双指针找到第一个 $K \ge s_i$ 的位置，然后对于前半段预处理 $s_i$ 的前缀 $\min$，后半段维护 $c_i - X \times s_i$ 的后缀 $\min$，然后对于后半段加上 $X \times K$ 的贡献即可。

对于预处理，发现我们需要维护以下操作：

- 在一个序列末尾加上一个 $0$ 或 $1$；

- 删除一个序列的开头；

- 修改序列的某一个位置；

- 查询 $01$ 子序列数量。

容易使用树状数组维护。

时间复杂度 $O(n \log n + q \log q)$。

## code

```
int n,X,q,a[maxn],mp[maxn],res[maxn],minn[maxn],t[maxn];
pii p[maxn];
vector<pii> vec;
int lb(int x){
    return x&(-x);
}
struct BIT{
    int c[maxn],N;
    void init(int n){
        N=n;
        for(int i=1;i<=n;i++) c[i]=0;
    }
    void upd(int x,int k){
        for(;x<=N;x+=lb(x)) c[x]+=k;
    }
    int query(int x){
        int sum=0;
        for(;x;x-=lb(x)) sum+=c[x];
        return sum;
    }
};
struct DataStructure{
    BIT tr;
    int sum,a[maxn],l,r;
    void init(int n){
        tr.init(n*2),l=1,r=0;
    }
    void pop(){
        if(a[l]==0) sum-=tr.query(r)-tr.query(l);
        l++;
    }
    void push(int k){
        a[++r]=k,tr.upd(r,k);
        if(k==1) sum+=(r-l)-tr.query(r-1)+tr.query(l-1);
    }
    void upd(int x,int k){
        if(a[x]==0) sum-=tr.query(r)-tr.query(x);
        if(a[x]==1) sum-=(x-l)-tr.query(x-1)+tr.query(l-1);
        tr.upd(x,k-a[x]),a[x]=k;
        if(a[x]==0) sum+=tr.query(r)-tr.query(x);
        if(a[x]==1) sum+=(x-l)-tr.query(x-1)+tr.query(l-1);
    }
}ds;
void solve(){
    cin>>n>>X,n*=2,ds.init(n);
    for(int i=1;i<=n;i++) cin>>a[i],a[i+n]=a[i];
    for(int i=1;i<=n;i++) cin>>p[i].sc;
    for(int i=1;i<=n;i++){
        if(!mp[a[i]]) ds.push(0);
        else ds.push(1);
        mp[a[i]]=i;
    }
    for(int i=1;i<=n;i++){
        p[i].fi=ds.sum;
        ds.pop(),ds.upd(mp[a[i]],0);
        mp[a[i]]=i+n,ds.push(1);
    }
    cin>>q,minn[n+1]=2e18;
    for(int i=1,x;i<=q;i++) cin>>x,vec.pb({x,i});
    sort(vec.begin(),vec.end(),greater<pii>()),sort(p+1,p+n+1,greater<pii>());
    for(int i=n;i;i--) minn[i]=min(minn[i+1],p[i].sc-X*p[i].fi);
    int z=1,now=2e18;
    for(pii pi:vec){
        int k=pi.fi,id=pi.sc;
        while(z<=n&&p[z].fi>=k) now=min(now,p[z++].sc);
        res[id]=min(minn[z]+X*k,now);
    }
    for(int i=1;i<=q;i++) cout<<res[i]<<endl;
}
```
