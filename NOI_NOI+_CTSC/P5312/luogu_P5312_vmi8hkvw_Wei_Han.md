考虑没有四操作，那么我们可以简单的前缀和拆位求和，记录全局异或值即可。

那么现在的难点肯定在于排序操作，由于排序后新加点肯定会使得新序列无序，我们可以将新序列分为两部分，后半部分未排序，仍然前缀和处理即可。

对于前半部分，全局异或可以自然联想到 trie 树，假设我们已经维护出了 trie 树，那么加点时只需要暴力一个个插入，注意需要提前异或一下当前全局异或和，然后查询时带着一个全局 tag 上 trie 树进行询问。

然后我们考虑如何在 trie 树上维护二操作，发现二操作在排序后其实是求排名在 $[l,r]$ 之内的数的和，和的话可以差分，我们只需要在 trie 树上找到前 $k$ 大数的和即可，这个可以维护子树 $\text{size}$ 做到简单查询。

然后基本就做完了，但是查询时还有一点细节，比方说因为维护的是和，然后需要对于某些点数子树内的和，所以 trie 树上每个点还需要拆位，其实就是维护子树内不同深度的 $1$ 个数，然后在全局 tag 下放的时候维护每个深度的和就好了。

因此需要 $O(n\log^2 V)$ 的空间和时间，复杂度 $O(n \log^2 V)$，稍微注意一下空间就好了。

```cpp
const ll N=2e5+5,M=2e4+5;
int n,a[N],m,cnt=1,beg=1,_xor,_tag,siz[N*32],s[N*32][2],tr[N*32][35],pre[N][35];
struct Qry{ll l,r,x,op;}Q[N];
inline ll ask_sum(ll l,ll r)
{
    ll sum=0;if(l>r) return 0;
    fo(0,j,30) 
        if(!gb(_xor,j)) sum+=1ll*(pre[r][j]-pre[l-1][j])*(1ll<<j);
        else sum+=1ll*(r-l+1-pre[r][j]+pre[l-1][j])*(1ll<<j);
    return sum;
}
inline ll ask_trie(ll x)
{
    if(!x) return 0;ll ans=0;
    for(ll u=beg,j=30,now=0;j>=-1;--j)
    {
        ll ls=s[u][0],rs=s[u][1];
        if(gb(_tag,j)) swap(ls,rs);
        if(j==-1) ans+=(now^_tag^_xor)*x;
        else if(x<=siz[ls]) u=ls;
        else
        {
            fo(0,i,30)
                if(gb(_xor,i)) ans+=1ll*(1ll<<i)*(siz[ls]-tr[ls][i]);
                else ans+=1ll*(1ll<<i)*tr[ls][i];
            u=rs;x-=siz[ls];now|=(1ll<<j);
        }
    }
    return ans;
}
inline void ins(ll x)
{
    for(ll u=beg,j=30;j>=-1;--j)
    {
        siz[u]++;fo(0,i,30) tr[u][i]+=gb(x,i);
        u=(s[u][gb(x,j)]?s[u][gb(x,j)]:s[u][gb(x,j)]=++cnt);
    }
}
inline ll ask_trie(ll l,ll r){if(l>r) return 0;return ask_trie(r)-ask_trie(l-1);}
signed main(){
    read(n);fo(1,i,n) read(a[i]);read(m);ll l,r,x,op;
    fo(1,i,m)
    {
        read(op);l=r=x=0;
        if(op==1) read(x);
        if(op==2) read(l,r);
        if(op==3) read(x);
        Q[i]={l,r,x,op};
    }
    fo(1,i,n) fo(0,j,30) pre[i][j]=gb(a[i],j)+pre[i-1][j];
    ll _r=n,_l=0;
    fo(1,i,m)
    {
        ll l=Q[i].l,r=Q[i].r,op=Q[i].op,x=Q[i].x;
        if(op==1){a[++_r]=(x^_xor);fo(0,j,30) pre[_r][j]=gb(a[_r],j)+pre[_r-1][j];}
        if(op==2) wr(ask_trie(l,min(_l,r))+ask_sum(max(_l+1,l),r)),pr;
        if(op==3) _xor^=x;
        if(op==4){fo(_l+1,i,_r) ins(a[i]);_l=_r;_tag=_xor;}
    }
    return 0;
}
```
