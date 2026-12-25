定义 pair 之间进行异或得到的是两个元素分别异或后形成的 pair，则该问题等价于任选一些 pair 进行异或，最大化结果 pair 中较小的那一个值。

任意异或不难想到线性基。我们将 pair 的两个部分拼成一个大数 $a_i\times 2^{31}+b_i$ 并插入线性基，即可得到可以异或出所有可能 pair 的线性基。

考虑二分一个答案 $mid$，在保证 $a$ 的部分不小于该答案的前提下，最大化 $b$ 部分的值。由于线性基第 $i$ 位上的数的最高位是 $i$，于是对于 $a$ 的部分，可以考虑从大往小决策。具体地，我们使用一个类似 Trie 上二分的方式，枚举从高往低的首个位 $i$，使得 $a$ 在第 $i$ 位的值大于 $mid$ 在第 $i$ 位的值。此后 $a$ 的值不再受到 $mid$ 的限制，我们只需要考虑最大化 $b$ 的部分即可。因此我们对于每一个 $j\in[1,i-1]$ 的 $j$，都把线性基上第 $j$ 位的数与上 $2^{31}-1$ 后插入另一个线性基（只保留 $b$ 的部分），在另一个线性基中求异或最大值即可求出在该条件下，$b$ 的最大值。最终我们把每种情况下 $b$ 的最大值求 $\max$ 并与 $mid$ 判断大小，即可得知 $mid$ 是否合法。最后注意 $mid$ 恰好等于 $a$ 的情况也需要求一次 $b$。

这样做，单次询问的复杂度为 $O(n\log n+\log^4V)$，原因是每次二分，在每个位上，都要将一个前缀上的 $O(\log V)$ 个数插入另一个线性基，在带上 $T$ 的情况下无法通过。

考虑使用一个经典的贪心进行优化，发现第二个线性基中插入的元素始终只有在第一个基中的那 $O(\log V)$ 个，每次的要求形如只能使用标号在 $[1,x]$ 中的值构建异或最大值。于是我们在插入时，贪心地让标号更小的优先插入。具体地，若当前考虑到线性基的第 $i$ 位，维护当前值位 $v$，当前标号为 $nid$，若 $p_i=0$ 则直接插入；否则比较已有的值的标号 $id_i$ 和 $nid$ 的大小，若 $nid<id_i$，则交换当前插入的值与已有值，让 $p_i$ 这个标号更大的值继续去尝试插入。

此时，我们可以在 $O(\log ^2V)$ 的复杂度下预先构建出第二个线性基，每一位求 $b$ 的瓶颈变为 $O(\log V)$ 的查询。于是总复杂度来到 $O(Tn\log n+T\log^3 V)$，显然跑不满，可以通过。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define pii pair<int,int>
#define mp make_pair
#define fir first
#define sec second
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define lowbit(i) (i&-i)
#define int long long
#define qingbai 666
using namespace std;
typedef long long ll;
const int N=2e5+5,M=1e5+5,mo=1e9+7,inf=(ll)1e18+7;
const double PI=acos(-1);
void read(int &a){
    int x=0,w=1;
    char ch=getchar();
    while(!isdigit(ch)){
        if(ch=='-')w=-1;
        ch=getchar();
    }
    while(isdigit(ch)){
        x=(x<<3)+(x<<1)+ch-'0';
        ch=getchar();
    }
    a=x*w;
}
int n,a[N],b[N],tot;
struct Base1{
    pii p[32];
    void clear(){
        rep(i,0,30)
            p[i]=mp(0,inf);
    }
    void insert(int x,int id){
        repp(i,30,0){
            if(!((x>>i)&1))continue;
            if(p[i].sec==inf){
                p[i]=mp(x,id);
                return;
            }
            else if(p[i].sec>id){
                pii nwp=mp(x,id);
                swap(nwp,p[i]),tie(x,id)=nwp;
            }
            x^=p[i].fir;
        }
    }
    int query(int res,int targ){
        repp(i,30,0){
            if(!p[i].fir||p[i].sec>targ)continue;
            res=max(res,res^p[i].fir);
        }
        return res;
    }
}B1;
struct Base2{
    void clear(){
        rep(i,0,61)
            p[i]=0;
    }
    int p[64];
    void insert(int x){
        repp(i,61,0){
            if(!((x>>i)&1))continue;
            if(!p[i]){
                p[i]=x;
                return;
            }
            x^=p[i];
        }
    }
    void build1(){
        rep(i,0,61)
            if(p[i])B1.insert(p[i]&tot,i);
    }
    int solve(int v){
        v<<=31;
        int nwv=0,res=0;
        repp(i,61,0){
            int nv=(v>>i)&1;
            if(!p[i]){
                if(!nv&&((nwv>>i)&1)==1){
                    res=max(res,B1.query(nwv&tot,i-1));
                }
                else if(nv&&((nwv>>i)&1)==0)break;
                continue;
            }
            if(nv)nwv=max(nwv,nwv^p[i]);
            else{
                int gtv=max(nwv,nwv^p[i]);
                nwv=min(nwv,nwv^p[i]);
                res=max(res,B1.query(gtv&tot,i-1));
            }
        }
        if(nwv>=v)res=max(res,nwv&tot);
        return res;
    }
}B2;
bool check(int x){
    return B2.solve(x)>=x;
}
void solve(){
    B1.clear(),B2.clear();
    read(n);
    int le=0,ri=0,ans=0;
    int upp=0;
    rep(i,1,n)
        read(a[i]),upp=max(upp,(int)floor(log2(a[i]))+1);
    rep(i,1,n){
        read(b[i]);
        upp=max(upp,(int)floor(log2(b[i]))+1);
        le=max(min(a[i],b[i]),le);
        int v=(a[i]<<31)|b[i];
        B2.insert(v);
    }
    B2.build1();
    ri=(1<<upp)-1;
    while(le<=ri){
        int mid=(le+ri)>>1;
        if(check(mid))ans=mid,le=mid+1;
        else ri=mid-1;
    }
    printf("%lld\n",ans);
}
int T;
signed main(){
    tot=(1ll<<31)-1,read(T);
    while(T--)
        solve();
    return 0;
}
```
