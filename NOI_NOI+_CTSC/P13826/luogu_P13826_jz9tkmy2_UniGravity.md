哇袄！

遇到这类矩形覆盖的问题可以优先考虑扫描线。发现 $n$ 个矩形覆盖转化成扫到 $i$ 时对区间 $[l,r]$ 加上或减去一，问恰好被覆盖 $x$ 次相当于扫到所有 $i$ 时整个序列中值为 $x$ 的数量之和。

对于区间加统计数量可以考虑分块。直接做则单次查询和修改均为 $O(\sqrt n)$。但对于每个 $i$ 我们都要查询 $\frac nm$ 次，显然会爆炸。

考虑每个 $i$ 都要 $O(1)$ 查询多次有点困难，考虑整块维护在上面查询的序列，当扫描结束或散块修改时再统计这些查询的答案。序列中维护一个值 $x$ 表示需要对每个 $i$ 统计 $x+m\cdot i$ 的出现次数。

如何统计答案？对于当前块内每个出现过的元素 $v$ 和 $i$，计算 $v-m\cdot i$ 出现在查询序列内多少次。但这样单次重构复杂度为 $O(n)$（将 $m$ 看作 $\sqrt n$），还是不行。

发现一件事情：大部分的 $v-m\cdot i$ 都完全不在范围内。考虑维护查询序列中最大和最小的值（记其差为 $len$），则我们只需要对每个 $v$ 考虑能使得 $v-m\cdot i$ 落在最大最小值内的 $i$，这样的 $i$ 只有 $\frac{len}m$ 个。那么单次重构的复杂度为 $O(\frac{len\sqrt n}{m})=O(len)$。

由于每次修改只会使得区间内值变化一，因此对于一个特定的块 $len$ 的总和为 $O(n)$。那么时间复杂度就变为了 $O(n\sqrt n)$。

接下来是一些卡常小技巧。我们对于每个块直接维护查询序列中某个值的出现次数。这样空间是 $O(n\sqrt n)$ 的，需要 600MB，略微爆炸。但是发现我们其实无需使用 int 存储（这样要占 4 字节），可以拆成一个 short 和一个 char（总共 3 字节），这样仍然在范围内。时间上也需要进行一些微小的卡常。代码：

```cpp
const int N=300005,B=550,INF=0x3f3f3f3f;
int n,m;
struct Upd{int l,r,v;};
vector<Upd>u[N];
int id[N],bg[N],ed[N],a[N],tag[N];
const int T=32000;
short val1[B+2][N];char val2[B+2][N];
il void init(int i,int j){
    val1[i][j]=val2[i][j]=0;
}
il void add1(int i,int j){
    val1[i][j]++;
    if(val1[i][j]==T)val1[i][j]=0,val2[i][j]++;
}
il int val(int i,int j){
    return (int)val1[i][j]+(int)val2[i][j]*T;
}

int bl[B+2],br[B+2];
ll ans[N];
il void pdown(int x){
    if(bl[x]<=br[x]){
        forto(i,bg[x],ed[x]){
            int v=a[i];//tag=v-m*t m*t<=v-bl m*t>=v-br
            forto(t,max((v-br[x]-1)/m+1,1),min((v-bl[x])/m,n/m)){
                ans[t]+=val(x,v-m*t+N);
            }
        }
        forto(i,bl[x],br[x])init(x,i+N);
        bl[x]=INF,br[x]=-INF;
    }
    // forto(i,bg[x],ed[x])a[i]+=tag[x];tag[x]=0;
}
il void add(int l,int r,int v){
    if(id[l]==id[r]){
        pdown(id[l]);
        forto(i,l,r)a[i]+=v;
    }else{
        pdown(id[l]),pdown(id[r]);
        forto(i,l,ed[id[l]])a[i]+=v;
        forto(i,bg[id[r]],r)a[i]+=v;
        forto(i,id[l]+1,id[r]-1)tag[i]+=v;
    }
}

signed main(){
    n=read(),m=read();
    forto(i,1,n){
        int ax=read(),bx=read(),ay=read(),by=read();
        u[ax].eb((Upd){ay,by-1,1}),u[bx].eb((Upd){ay,by-1,-1});
    }
    forto(i,1,n){
        id[i]=(i-1)/B+1;
        if(!bg[id[i]])bg[id[i]]=i;ed[id[i]]=i;
    }
    forto(i,1,n){
        for(Upd t:u[i])add(t.l,t.r,t.v);
        forto(x,1,id[n])add1(x,N-tag[x]),bl[x]=min(bl[x],-tag[x]),br[x]=max(br[x],-tag[x]);
    }
    forto(i,1,id[n])pdown(i);
    forto(i,1,n/m)printf("%lld\n",ans[i]);
    return 0;
}
```
