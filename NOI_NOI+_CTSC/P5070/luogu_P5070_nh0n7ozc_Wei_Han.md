咦，怎么是值域段。

发现 $n \le 10^6$ 没法分块，在线询问不好做，考虑离线扫描线。

考虑每次新增一个点，$p_x$ 是 $x$ 上一次出现的位置，$[1,p_x]$ 这段区间是已经统计过 $x$ 的贡献了，我只们只需要考虑 $(p_x,i]$ 这段区间，对于每个数都同理，只需要考虑其最后一次出现的位置后面的贡献，所以对 $x$ 有用的数只有 $[x-10,x+10]$ 这 $20$ 个数最后一次出现的位置，那么这段区间内有用的点只有 $20$ 个。

将这些位置排序，形成若干段，我们可以直接枚举得出每一段的连续段长度，对左端点这这些区间内的询问区间加法即可。

还有一点细节，我们新增这个点时，会吃掉原本的段，于是需要将原本左右边界的段减掉，再加上当前段。


```cpp
const ll N=1e6+5,M=1e5+5,V=1e6;
ll n,m,a[N],pre[N],vis[N],ans[N][11];
struct BIT
{
    ll bit[N];
    inline void upd(ll i,ll k){for(;i<=n;i+=lowbit(i)) bit[i]+=k;}
    inline ll ask(ll i){ll ans=0;for(;i;i-=lowbit(i)) ans+=bit[i];return ans;}
    inline void upd(ll l,ll r,ll k){if(l>r)return;ckmx(l,1);upd(l,k),upd(r+1,-k);}
}bit[11];
vector<pii> Q[N];
signed main(){
    read(n,m);fo(1,i,n) read(a[i]);ll l,r;fo(1,i,m) read(l,r),Q[r].pb({i,l});
    fo(1,i,n)
    {
        vector<pii> A;A.pb({pre[a[i]],a[i]});fo(max(1,a[i]-11),j,min(V,a[i]+11)) if(pre[j]>pre[a[i]]) A.pb(mk(pre[j],j));
        sort(all(A),[&](pii i,pii j){return i.fi>j.fi;});ll l=i,nl=a[i]-1,nr=a[i]+1;for(auto [pos,num]:A)
        {
            while(nl>=1&&vis[nl]) nl--;while(nr<=V&&vis[nr]) nr++;
            if(a[i]-nl-1<=10) bit[a[i]-nl-1].upd(pos+1,l,-1);
            if(nr-a[i]-1<=10) bit[nr-a[i]-1].upd(pos+1,l,-1);
            if(nr-nl-1<=10) bit[nr-nl-1].upd(pos+1,l,1);l=pos;vis[num]=1;
        }fo(max(1,a[i]-11),j,min(V,a[i]+11)) vis[j]=0;
        for(auto [id,k]:Q[i]) fo(1,j,10) ans[id][j]+=bit[j].ask(k);pre[a[i]]=i;
    }fo(1,i,m){fo(1,j,10) wr(ans[i][j]%10);pr;}
    return 0;
}
``````
