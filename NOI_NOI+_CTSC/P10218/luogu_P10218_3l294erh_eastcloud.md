我们先考虑只有异或该怎么做，这类问题的一个传统套路是从高位到低位贪心检验前面确定的为加上这位为 1 是否有解，有解就将答案这位设成 1，否则不变并向下继续考虑，因此我们只用关心怎样解决如何判定答案的问题。

由于这个问题有良好的贪心性质，我们也从上往下依次进行判定，类似数位 dp 的操作，我们只考虑到当前位都贴紧答案上界的数，这样如果有些数已经在比较高的某些位置（我们已经考虑过的位置）大于答案，那我们就不用再在下面处理。这样说可能有些抽象，更具体地，若是关注判定过程中的其中一层，我们可以将其分为以下几种情况：

* 若答案这位为 0，那么如果我们不在这位进行异或操作，这位为 1 的数字就可以不用考虑，直接递归处理这位为 0 的数字，进行操作的情况同理。

* 若答案这位为 1，如果这位既有 0 又有 1 那肯定无解，因为我们没办法只通过异或让所有数这位都是 1，否则操作唯一，递归处理即可。

这样我们就解决了全是异或操作的情况，但是由于这个判定过程是在 trie 上贪心，加上枚举复杂度将会达到 $O(nk^2)$，不过我们其实可以直接考虑：若当前层颜色唯一，则这位答案可以为 1，否则按照对不对这位进行操作各递归两边进行计算，这样就能做到 $O(nk)$

接下来要引入加法，由于加法操作也有能够贪心的良好性质，我们尝试能不能不做大的改动，只在原本求解的框架上进行小的修改。

继续考察判定过程，上述第一种情况不变，第二种则由于加法操作的引进，不一定无解，此时无解条件就变成了为 0 的子树最小值加上操作已经确定的位和操作未确定的位都设成 1 之后的数（考虑最小的数必须要满足条件）必须要大于钦定答案这位为 1 后的值，且花费能够接受，如果合法则这位可以为 1。

但是这样会有一个问题：改成加法操作的子树也会对答案产生影响，我们必须对其进行递归，但这样两个子树的操作就不独立，必须一起考虑，但是我们的复杂度建立在拆分的基础上，这样会导致复杂度退化。

怎么解决呢？我们刚才提过，加法有良好的贪心性质，我们只需要考虑加法子树中最小的数，只有它会对答案产生影响，在递归过程中顺便记录现在已经钦定加法的子树最小值，判定的时候还要考虑这个值在最好情况下能不能满足条件，即可解决问题，剩下的按照异或的方法分类讨论即可。

```
#include<bits/stdc++.h>
#define ll __int128
#define inf 4e36
#define N 150005
using namespace std;
ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0' || ch>'9')f=(ch=='-'?-1:f),ch=getchar();
    while(ch>='0' && ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
    return x*f;
}
void write(ll x){
    if(x<0)x=-x,putchar('-');
    if(x/10)write(x/10);
    putchar(x%10+'0');
}
ll n,m;
ll a[N],tot=1,minn[N*121];
ll ans;
int ch[N*121][2];
long long cost[N*121],b[N];
ll maxc(ll x,ll y){
    return (x>y?x:y);
}
void solve(int p,ll k,ll minplus,ll res,long long rescos,ll opr){
    if(!p && minplus<inf)return ans=maxc(ans,minplus+(((__int128)1)<<(k+1))-1+opr),void();
    else if(!p)return;
    if(k==-1)return ans=maxc(ans,res),void();
    int ls=ch[p][0],rs=ch[p][1],flag=0;
    if(cost[ls]<=rescos && opr+min(minplus,minn[ls])+((__int128)1<<k)-1>=((__int128)1<<k)+res){
        solve(rs,k-1,min(minplus,minn[ls]),res|((__int128)1<<k),rescos-cost[ls],opr);
        flag=1;
    }
    if(cost[rs]<=rescos && opr+min(minplus,minn[rs])+((__int128)1<<k)-1>=res){
        solve(ls,k-1,min(minplus,minn[rs]),res|((__int128)1<<k),rescos-cost[rs],opr|((__int128)1<<k));
        flag=1;
    }
    if(flag)return;
    solve(ls,k-1,minplus,res,rescos,opr);
    solve(rs,k-1,minplus,res,rescos,opr|((__int128)1<<k));
}
void solve(){
    n=read(),m=read();ll k=read();ans=0;minn[0]=inf;
    for(ll i=1;i<=tot;i++)minn[i]=inf,cost[i]=ch[i][0]=ch[i][1]=0;tot=1;
    for(ll i=1;i<=n;i++)a[i]=read();
    for(ll i=1;i<=n;i++)b[i]=read();
    for(ll i=1;i<=n;i++){
        ll p=1;
        minn[p]=min(minn[p],a[i]);
        cost[p]+=b[i];
        for(ll j=k-1;j>=0;j--){
            ll it=((a[i]&((__int128)1<<j))?1:0);
            if(!ch[p][it])ch[p][it]=++tot;
            p=ch[p][it];minn[p]=min(minn[p],a[i]);
            cost[p]+=b[i];
        }
    }
    if(cost[1]<=m){write(minn[1]+((__int128)1<<k)-1);putchar('\n');return;}
    solve(1,k-1,inf,0,m,0);write(ans);putchar('\n');
}
int main(){
    memset(minn,0x3f,sizeof(minn));
    ll c=read(),T=read();while(T--)solve();
    return 0;
}
```
